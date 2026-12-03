---
layout: post
title:  "512KB 里的安全感：STM32F1 的 Bootloader / IAP / 双分区 OTA 全实录"
subtitle: "把断电、变砖、回退都想在前面"
date:   "2026-12-03"
author: "cj"
mermaid: true
tags:
    stm32
    bootloader
    iap
    ota
    flash
---

# 512KB 里的安全感：STM32F1 的 Bootloader / IAP / 双分区 OTA 全实录

## 0. 起因

去年接手一个报警主机项目：STM32F103RET6（512KB Flash / 64KB RAM），带 4G 联网、LCD、无线探测器接入，主控外挂一片 W25Q32（4MB NorFlash）。设备装到用户家里之后，固件 bug 的修复方式只剩一种——OTA。总不能让用户拆机用 SWD 刷板子，也不可能挨家挨户上门。

于是我需要在 F1 这颗 512KB 的片上 Flash 里，把一整套 Bootloader / IAP / OTA 体系塞进去。这是一颗 2010 年代初的芯片，Flash 写入要按页擦、按字编、先解锁，没有 F4/F7 那种双 bank 热切换，没有任何硬件帮你兜底。所有安全感都得靠软件设计自己挣。

开工前我在纸上画了一棵决策树，每一层都是灵魂拷问：

* **谁来下载固件？** BL 下载 vs APP 下载。BL 里下载就得把 TCP / 4G 拨号 / 协议栈全塞进 BL——BL 是最不敢动的代码，改一次网络协议就要重刷所有出厂设备的 BL，而 BL 恰恰是用户升级不到的地方。**判决：APP 负责下载，BL 只负责搬运。** APP 里网络栈是现成的，而且 APP 挂了可以 OTA 修，BL 挂了只能上门。
* **下载到哪里？** 直接写片内运行区 vs 先落外部 Flash。往正在运行的分区里写，写到一半断电，设备变砖，而且没有任何分区可以回退。**判决：固件先完整落到外部 NorFlash 的空闲分区，片内运行区在重启后由 BL 搬运。**
* **怎么防变砖？** 单分区 vs 双分区。外部 Flash 4MB，摆三个 512KB 的 App 分区绰绰有余（Factory + App1 + App2）。下载永远写"非当前运行"的那个分区，写完只改一个标志，重启生效。新固件有 bug？另一个分区里还躺着上一个好版本。
* **元数据断电怎么办？** 记录"哪个分区有效"的那条信息本身也会遭遇断电。**判决：主备双份 + 序列号，永远翻写旧的那份。**

这棵树的每个分支长出来的代码，加起来大概两千行，本文全部铺开。文中代码来自这个量产项目，做了等价脱敏（改名、去掉签名环节），结构与线上跑的一致，阅读不需要参考任何外部源码——用到的几个驱动函数在 0.1 节一句话交代清楚。

环境：

* STM32F103RET6 @ 72MHz，片内 512KB Flash（2KB/页），64KB RAM
* 外挂 Winbond W25Q32JV，4MB NorFlash（4KB sector / 64KB block / 256B 页编程）
* 4G 模块（AT 指令），固件经由 TCP 从服务器分块下载
* 工具链 arm-none-eabi-gcc + make（CubeMX 生成骨架，HAL 库）

### 0.1 代码约定

文中代码反复用到几个外部函数，语义如下，后文不再解释：

```c
/* NorFlash 驱动（SPI），nf 是全局句柄。跨页安全，长度不要求对齐 */
void     norflash_read(void *nf, uint32_t addr, uint8_t *buf, uint32_t len);
void     norflash_write(void *nf, uint32_t addr, uint8_t *buf, uint32_t len);
void     norflash_erase_sector(void *nf, uint32_t addr);   /* 擦 4KB */
void     norflash_erase_block(void *nf, uint32_t addr);    /* 擦 64KB，更快 */

void     feed_dog(void);        /* 喂独立看门狗 IWDG */
void     reboot(const char *who);  /* NVIC_SystemReset 封装，打一条日志 */

/* 标准查表 CRC32（zlib 同款多项式），三段式用法 + 单发版 */
uint32_t crc32_init(void);
uint32_t crc32_update(uint32_t crc, const uint8_t *buf, uint32_t len);
uint32_t crc32_finalize(uint32_t crc);
uint32_t crc32(const uint8_t *buf, uint32_t len);   /* = finalize(update(init(),buf,len)) */

void     debugf(const char *tag, const char *fmt, ...);   /* 调试串口 printf */

/* 4G TCP 连接上的 OTA 命令通道（收发结构体 req/res 字段即代码中所见） */
void     cli_send_ota_check(void *cli, app_info_t *cur);
void     cli_send_ota_get_full_app_data(void *cli, ota_full_app_data_req_t *req);
#define OTA_CLI_CTX &cli_ctx
```

实际产品里固件落盘前还有一道 Ed25519 验签（防固件被替换），它和 CRC 校验在同一链路上，属于"完整性"之外再加"真实性"。签名与密钥管理本文不展开，只保留 CRC 这条链，不影响理解主线。

## 一、整体架构：三份固件与两张地图

先看两张存储地图。第一张是 MCU 片内 512KB：

| 区域     | 起始地址     | 大小  | 说明                                       |
| -------- | ------------ | ----- | ------------------------------------------ |
| BL       | `0x08000000` | 56KB  | 引导程序，上电从这里跑                     |
| 出厂元数据 | `0x0800E000` | 2KB   | 出厂固件的 size/CRC，仅在首次上电时被消费 |
| APP      | `0x0800E800` | 454KB | 实际运行的应用固件，**唯一**的运行分区     |

第二张是外部 W25Q32 的 4MB：

| 区域          | 起始地址    | 大小   | 说明                          |
| ------------- | ----------- | ------ | ----------------------------- |
| OTA Master    | `0x000000`  | 4KB    | OTA 元数据正本                |
| OTA Backup    | `0x001000`  | 4KB    | OTA 元数据备份                |
| Factory App   | `0x002000`  | 512KB  | 出厂固件，生产的信任根        |
| App1          | `0x082000`  | 512KB  | OTA 应用分区 1                |
| App2          | `0x102000`  | 512KB  | OTA 应用分区 2                |
| User Data     | `0x182000`  | ~2.5MB | 用户配置/历史记录             |

注意一个关键不对称：**片内只有一个运行分区，外部有三个候选分区。** 下载、校验都在外部完成，片内 454KB 只是"当前当选者"的舞台。BL 每次上电做的事，本质是一场带落选机制的选举。

分区宏就一行不差地长这样（BL 与 APP 两侧共用同一份头文件，这是两侧不漂移的第一道防线）：

```c
#define ST_RAM_SIZE 0x10000  /* 64KB */
#define ST_ROM_SIZE 0x80000  /* 512KB */
#define ST_ROM_OFFSET 0x8000000

#define BOOT_SIZE 0xE000                                  /* 56KB */
#define META_OFFSET BOOT_SIZE                              /* 0xE000 */
#define META_SIZE 0x800                                    /* 2KB */
#define APP_OFFSET (BOOT_SIZE + META_SIZE)                 /* 0xE800 */
#define APP_MAX_SIZE (ST_ROM_SIZE - BOOT_SIZE - META_SIZE) /* 454KB */

#define APP_BASE_ADDR (ST_ROM_OFFSET + APP_OFFSET)         /* 0x0800E800 */

#define FLASH_APP_ID_FACTORY 0
#define FLASH_APP_ID_APP1    1
#define FLASH_APP_ID_APP2    2
#define FLASH_APP_ID_MAX     2

/* 外部 NorFlash 分区 */
#define NORFLASH_SIZE 0x400000
#define NORFLASH_SECTOR_SIZE 0x1000                          /* 4KB */
#define NORFLASH_BLOCK_SIZE 0x10000                           /* 64KB */
#define NORFLASH_OTA_INFO_SIZE 0x1000
#define NORFLASH_OTA_MASTER_ADDR 0x0000
#define NORFLASH_OTA_BACKUP_ADDR (NORFLASH_OTA_MASTER_ADDR + NORFLASH_OTA_INFO_SIZE)
#define NORFLASH_APP_SIZE ST_ROM_SIZE                                            /* 512KB */
#define NORFLASH_FACTORY_APP_ADDR (NORFLASH_OTA_BACKUP_ADDR + NORFLASH_OTA_INFO_SIZE)
#define NORFLASH_APP1_ADDR (NORFLASH_FACTORY_APP_ADDR + NORFLASH_APP_SIZE)
#define NORFLASH_APP2_ADDR (NORFLASH_APP1_ADDR + NORFLASH_APP_SIZE)
#define NORFLASH_USER_DATA_ADDR (NORFLASH_APP2_ADDR + NORFLASH_APP_SIZE)

#define FLASH_PAGE_SIZE 0x800                                 /* F1 片内一页 2KB */

/* 分区 ID → 外部 flash 绝对地址 */
#define get_norflash_app_addr(appid)                             \
    ((appid) == FLASH_APP_ID_FACTORY ? NORFLASH_FACTORY_APP_ADDR \
     : (appid) == FLASH_APP_ID_APP1  ? NORFLASH_APP1_ADDR        \
                                     : NORFLASH_APP2_ADDR)
```

BL 上电之后的完整决策流程：

```mermaid
flowchart TD
    A[上电/复位] --> B[BL 初始化<br/>sysctx + NorFlash]
    B --> C{片上有出厂元数据?}
    C -->|有| D[出厂固件首启搬移<br/>复制到外部三区后擦除元数据]
    D --> E
    C -->|无| E{sysctx.dfu 置位?}
    E -->|"是（APP 请求进 DFU）"| F[留在 BL 等待主机命令]
    E -->|否| G[check_ota<br/>按 current_app 定启动顺序]
    G --> H[try_load_flash_app<br/>CRC 校验 + 差异搬运到片内]
    H --> I[jump_to_app 跳转运行]
```

后面每一章，就是把这张图里的一个框拆开讲透。

## 二、BL 与 APP 的分界线

BL 和 APP 是两个独立工程、两份链接产物，共享同一颗 MCU。分界线画在哪里，决定了"交接"要付出什么代价。

### 2.1 两份链接脚本：`_estack` 让位的 12 个字节

BL 的链接脚本，节选关键部分：

```ld
/* bootloader: STM32F103XX_FLASH.ld */
MEMORY
{
RAM (xrw)   : ORIGIN = 0x20000000, LENGTH = 64K
FLASH (rx)  : ORIGIN = 0x8000000,  LENGTH = 56K    /* 只占前 56KB */
}

_shared_mem_size = 12;
_shared_mem_addr = ORIGIN(RAM) + LENGTH(RAM) - _shared_mem_size;  /* RAM 尾部 */

SECTIONS
{
    /* ...常规 .isr_vector/.text/.rodata/.data/.bss... */

    /* 共享内存 - 绝对地址，不初始化（NOLOAD） */
    .shared_mem _shared_mem_addr (NOLOAD) : {
        KEEP(*(.shared_mem))
    } > RAM

    /* 堆栈顶下移，给共享内存让位 */
    _estack = _shared_mem_addr - 4;
}
```

APP 的链接脚本，几乎逐行相同，只有两处不同：

```ld
/* app: STM32F103XX_FLASH.ld */
MEMORY
{
RAM (xrw)   : ORIGIN = 0x20000000, LENGTH = 64K
FLASH (rx)  : ORIGIN = 0x800E800,  LENGTH = 454K   /* 从 APP_OFFSET 开始 */
}
/* _shared_mem_size/_shared_mem_addr/.shared_mem/_estack 与 BL 完全一致 */
```

`.shared_mem` 这 12 个字节是两侧的"交接棒"：绝对地址钉死在 RAM 末尾（`0x2000FFF4`），`NOLOAD` 保证 startup 清 `.bss` 时不会把它抹掉，于是软复位（`NVIC_SystemReset`）之后它还在——Cortex-M 的软复位不丢 RAM，这是整套交接能成立的天赋条件。

还有一个不起眼但致命的细节：`_estack = _shared_mem_addr - 4`。堆栈从 RAM 顶部向下长，如果忘了把栈顶下移，BL 里的深度中断嵌套一路怼到 RAM 尾部，就会把共享内存写花——而它上面挂着 CRC，坏一位整个交接协议作废。这种 bug 的症状是"偶尔软复位后设备进错模式"，几乎不可复现。别问我怎么知道的。

### 2.2 向量表：谁设 VTOR，谁就掌握中断

Cortex-M3 上电后 `SCB->VTOR = 0x08000000`，指向 BL 的向量表。BL 跳转 APP 前必须把它改过来：

```c
SCB->VTOR = APP_BASE_ADDR;
```

有意思的是 APP 侧的选择：`SystemInit()` 里 CubeMX 生成的向量表重定位代码**保持注释**，APP 自己不设 VTOR。为什么可以这么干？

> 软复位会让 VTOR 归零回 `0x08000000`。所以 APP 永远是"被 BL 抱进来"的：要么上电经 BL，要么软复位经 BL，两种路径 BL 都会先把 VTOR 设好再跳。APP 自设 VTOR 反而是冗余。

代价是：**APP 镜像不能脱离 BL 单独烧到 `0x08000000` 跑**。调试期如果想把 APP 直接烧到 0 地址全速跑，得临时打开 `USER_VECT_TAB_ADDRESS` 并把 `VECT_TAB_OFFSET` 设成烧录地址。这是设计选择，不是遗漏——本项目 APP 从未脱离 BL 运行。

### 2.3 跳转三件套

BL 跳进 APP，教科书代码三行。但真正定稿的是这个版本：

```c
void jump_to_app(void) {
    typedef void (*app_entry_t)(void);
    app_entry_t app_entry = (app_entry_t)(*(volatile uint32_t*)(APP_BASE_ADDR + 4));

    // 不能禁中断，否则 APP 无法正常启动（HAL 的 SysTick/UART 中断还要靠它活着）
    // __disable_irq();
    // 也不做 HAL_DeInit()：APP 的 HAL_Init 会重新接管一切外设
    // HAL_RCC_DeInit(); HAL_DeInit();

    SCB->VTOR = APP_BASE_ADDR;                       /* 1. 向量表 */
    __set_MSP(*(volatile uint32_t*)APP_BASE_ADDR);   /* 2. 主堆栈指针 */
    app_entry();                                     /* 3. 跳复位向量 */
}
```

注释掉的两行是踩过的坑。`__disable_irq()` 看起来很稳——跳转前把中断全关了嘛——实际上 `PRIMASK` 置位后，跳进 APP，APP 里任何依赖中断的初始化（HAL 的超时机制全部基于 SysTick 中断）直接卡死。而 `HAL_DeInit()` 会把 USART/DMA 状态机拆到一半，留下既不算初始化也不算干净的状态，不如让 APP 的 `HAL_Init` 从头接管。

跳之前当然要确认 APP 真的像一段固件，而不是空白 Flash（0xFF）或垃圾数据：

```c
bool is_app_valid(void) {
    volatile uint32_t* app_start = (uint32_t*)APP_BASE_ADDR;

    /* 第一个字 = 初始 MSP，必须在 RAM 范围内 */
    if ((app_start[0] < SRAM_BASE) ||
        (app_start[0] > SRAM_BASE + ST_RAM_SIZE - 1))
        return false;

    /* 第二个字 = 复位向量，必须落在 APP 区且为 Thumb（奇数） */
    uint32_t reset_vector = app_start[1];
    if ((reset_vector < APP_BASE_ADDR) ||
        (reset_vector > (APP_BASE_ADDR + ST_ROM_SIZE)) ||
        ((reset_vector & 1) == 0))
        return false;

    return true;
}
```

两个检查各有讲究：MSP 检查防的是"把 RAM 地址烧进了 0x0800E800"这类错位烧录；复位向量的 Thumb 位检查防的是偶数地址——Cortex-M 只执行 Thumb 指令，向量表里所有 handler 地址都是奇数（bit0=1 是 Thumb 标志），一段随机数据恰好满足"落在 APP 区 + 是奇数"的概率不高，这两个检查合起来已经足够便宜又足够挡事。

### 2.4 sysctx：12 字节的交接协议

共享内存里住的结构体：

```c
#define SYSTEM_CONTEXT_MAGIC 0x20502025

typedef struct {
    uint32_t magic;          /* 魔数，标志"这是我们的交接区" */
    union {
        uint32_t u;          /* 整体读写/校验用 */
        struct {
            uint8_t dfu  : 1;               /* 置 1 = 下次重启留在 BL（DFU 模式） */
            uint8_t onchip_app_valid  : 1;  /* 片上 APP 是否有效（is_app_valid 结果缓存） */
            uint8_t onchip_meta_valid : 1;  /* 片上出厂元数据是否有效 */
            uint8_t appid : 2;              /* 当前运行的 App ID：0/1/2 */
            uint8_t otaid : 1;              /* 当前"旧"的 OTA 元数据 ID（下次翻写它） */
            uint8_t resv  : 2;
            uint8_t resv2[3];
        } st;
    } dat;
    uint32_t crc;            /* 对 magic+dat 的 CRC */
} system_context_t;

__attribute__((section(".shared_mem"))) system_context_t sysctx;

/* 布局是协议，双侧链接脚本钉死了 12 字节 */
_Static_assert(sizeof(system_context_t) == 12,
               "shared_mem region is 12 bytes in both linker scripts");
```

配套的四个函数，加起来不到 40 行，却是整套体系里被调用最多的代码：

```c
void init_system_context(void) {
    sysctx.magic = SYSTEM_CONTEXT_MAGIC;
    sysctx.dat.u = 0;
    sysctx.dat.st.appid = FLASH_APP_ID_FACTORY;
    sysctx.dat.st.otaid = FLASH_OTA_ID_MASTER;
    sysctx.crc = crc32((uint8_t*)&sysctx.magic, sizeof(sysctx.magic) + sizeof(sysctx.dat));
}

bool is_system_context_valid(void) {
    if (sysctx.magic != SYSTEM_CONTEXT_MAGIC)
        return false;    /* RAM 被清过（冷启动）或从未初始化 */
    uint32_t crc = crc32((uint8_t*)&sysctx.magic, sizeof(sysctx.magic) + sizeof(sysctx.dat));
    return crc == sysctx.crc;
}

void save_system_context(void) {
    sysctx.magic = SYSTEM_CONTEXT_MAGIC;
    sysctx.crc = crc32((uint8_t*)&sysctx.magic, sizeof(sysctx.magic) + sizeof(sysctx.dat));
}
```

生命周期是三条规则：

1. **冷启动**（上电，RAM 随机）：BL 里 `is_system_context_valid()` 失败 → `init_system_context()`，一切归零。
2. **软复位**（OTA 后 `reboot()`）：12 字节原样幸存，BL 拿到 APP 留下的现场。
3. **任何一次写入**：改完位域立刻 `save_system_context()` 重算 CRC——CRC 是写完才算的，"先改后存"必须原子地出现在同一个函数里。

最有代表性的用法是 **DFU 模式**。APP 侧收到上位机命令"重启进 Bootloader"：

```c
/* app 侧：请求进 DFU */
sysctx.dat.st.dfu = 1;
save_system_context();
reboot("cli");
```

BL 上电看到 `dfu == 1`，就跳过 `check_ota` 和跳转，留在 BL 里跑调试命令循环（此时 BL 里的 USART/DMA/命令处理就是全部的系统）。用完上位机发"退出 DFU"，BL 清掉标志正常启动。注意 BL 跳转前**必清** `dfu`：

```c
sysctx.dat.st.dfu = 0;   /* 清标志再跳，防止下电再上电还停在 DFU */
save_system_context();
jump_to_app();
```

不清的话，掉电再上电（软复位路径消失，但 `.shared_mem` 是 NOLOAD——掉电 RAM 自然丢，其实会走冷启动初始化）……好吧，掉电场景是安全的，真正要防的是"BL 崩溃重启后标志残留导致无限 DFU"。防御性清理，成本一行。

## 三、IAP：把固件写进片内 Flash

IAP（In-Application Programming）在本架构里是 BL 的独门手艺：把外部 Flash 里的固件镜像搬运进片内运行区。F1 的片内 Flash 写入有三个硬件规矩：**先解锁**（`HAL_FLASH_Unlock`）、**按页擦**（高密度型号 2KB/页）、**按字编**（一次 4 字节）。

### 3.1 读片内：一个非对齐的小把戏

HAL 只给了"读 Flash"最朴素的方式——直接指针解引用。但要整片比对时，`len` 不是 4 的倍数会让按字读越界。处理方式是"整字 + 尾巴"：

```c
static void iap_read_bytes(uint32_t addr, uint8_t* buf, uint16_t len) {
    uint16_t full_words = len / 4;
    uint16_t tail = len & 0x03;
    uint32_t offset = 0;

    for (uint16_t i = 0; i < full_words; i++) {
        uint32_t word = *(volatile uint32_t*)(addr + offset);
        memcpy(buf + offset, &word, sizeof(word));
        offset += 4;
    }
    for (uint16_t i = 0; i < tail; i++)
        buf[offset + i] = *(volatile uint8_t*)(addr + offset + i);
}
```

`memcpy` 而不是类型双关，避免对齐告警；先按 4 字节批量、尾巴逐字节，语义就是"安全地读任意长度"。

### 3.2 擦与写：门禁 + 回读 + 重试

BL 能写片内 Flash，意味着 BL 的 bug 可以毁掉一切。所以擦写函数的第一件事不是操作 Flash，而是**门禁**——只允许碰 `[META_OFFSET, ROM_END)` 区间，BL 自己的 56KB 是绝对禁区：

```c
static bool iap_erase_page_check(uint32_t addr) {
    if (addr < ST_ROM_OFFSET + META_OFFSET || addr >= ST_ROM_OFFSET + ST_ROM_SIZE) {
        debugf("bl.iap", "erase addr 0x%08X out of range", addr);
        return false;
    }
    if (HAL_FLASH_Unlock() != HAL_OK)
        return false;

    FLASH_EraseInitTypeDef erase_init;
    uint32_t page_error = 0;
    erase_init.TypeErase = FLASH_TYPEERASE_PAGES;
    erase_init.PageAddress = addr;
    erase_init.NbPages = 1;
    if (HAL_FLASHEx_Erase(&erase_init, &page_error) != HAL_OK || page_error != 0xFFFFFFFFU) {
        HAL_FLASH_Lock();
        return false;      /* page_error 非 0xFFFFFFFF = 该页擦除失败 */
    }
    HAL_FLASH_Lock();
    return true;
}

static bool iap_write_bytes_check(uint32_t addr, uint8_t* buf, uint16_t len) {
    if (addr < ST_ROM_OFFSET + META_OFFSET || addr + len > ST_ROM_OFFSET + ST_ROM_SIZE)
        return false;
    if ((addr % 4) != 0 || (len % 4) != 0)     /* 必须字对齐 */
        return false;
    if (HAL_FLASH_Unlock() != HAL_OK)
        return false;

    for (uint32_t offset = 0; offset < len; offset += 4) {
        uint32_t word = *(uint32_t*)(&buf[offset]);
        if (HAL_FLASH_Program(FLASH_TYPEPROGRAM_WORD, addr + offset, word) != HAL_OK) {
            HAL_FLASH_Lock();
            return false;
        }
        if (*(volatile uint32_t*)(addr + offset) != word) {   /* 写后回读 */
            HAL_FLASH_Lock();
            return false;
        }
    }
    HAL_FLASH_Lock();
    return true;
}
```

三个层次的防御值得点名：

* **写后回读**：F1 的 Flash 编程偶尔会因电压/温度失败，HAL 返回 OK 不代表写进去了，回读是唯一真相。
* **失败重试**：上层 `try_load_flash_app`（见第六章）对擦/写/验证各有 30 次重试配额，间以 `HAL_Delay(100)`——对付偶发性编程失败，重试比报错好用。
* **锁紧**：每个函数自己解锁自己上锁，任何路径退出都带着锁，不留"解锁漂移"窗口。

### 3.3 差异搬运：只写不一样的页

512KB 全量搬运又慢又费寿命。F1 页擦写寿命 10K 次、NorFlash 读无限次，所以正确姿势是**逐页比对，一致跳过**：

```c
/* 外部 flash 某区域与片上 flash 是否完全一致（逐 sector 比对） */
static bool norflash_equals_onchip(uint32_t flash_addr, uint32_t iap_addr, uint32_t len) {
    static uint8_t flash_buf[NORFLASH_SECTOR_SIZE];
    static uint8_t iap_buf[NORFLASH_SECTOR_SIZE];

    for (uint32_t i = 0; i < len; i += NORFLASH_SECTOR_SIZE) {
        uint32_t chunk = len - i;
        if (chunk > NORFLASH_SECTOR_SIZE)
            chunk = NORFLASH_SECTOR_SIZE;
        norflash_read(nf, flash_addr + i, flash_buf, chunk);
        iap_read_bytes(iap_addr + i, iap_buf, chunk);
        if (memcmp(flash_buf, iap_buf, chunk) != 0)
            return false;
    }
    return true;
}

/* 逐 sector 比较外部 flash 与片上 flash，一致的跳过，不一致的擦写 */
static void copy_area_if_needed(uint32_t flash_addr, uint32_t size) {
    uint32_t iap_addr = APP_BASE_ADDR;
    static uint8_t write_buf[NORFLASH_SECTOR_SIZE];
    static uint8_t verify_buf[NORFLASH_SECTOR_SIZE];

    for (uint32_t i = 0; i < size;) {
        uint32_t sector_end = (i + NORFLASH_SECTOR_SIZE) & ~(NORFLASH_SECTOR_SIZE - 1);
        if (sector_end > size)
            sector_end = size;

        if (norflash_equals_onchip(flash_addr + i, iap_addr + i, sector_end - i)) {
            i = sector_end;
            feed_dog();
            continue;   /* 这个 sector 一模一样，跳过 */
        }

        norflash_erase_sector(nf, flash_addr + i);      /* 外部侧 */
        feed_dog();
        iap_read_bytes(iap_addr + i, write_buf, sector_end - i);
        feed_dog();
        norflash_write(nf, flash_addr + i, write_buf, sector_end - i);
        feed_dog();

        norflash_read(nf, flash_addr + i, verify_buf, sector_end - i);   /* 回读 */
        if (memcmp(write_buf, verify_buf, sector_end - i) != 0)
            reboot("bl.iap");    /* 外部 flash 写坏，重启再来 */
        i = sector_end;
    }
}
```

这段是"片内→外部"方向（出厂搬移用）；第六章的 `try_load_flash_app` 是"外部→片内"方向（日常启动用），方向相反，比对思路相同。缓冲区用 `static` 而不是栈上——BL 的栈没有硬边界（链接脚本里 `_Min_Stack_Size = 0x400` 只是链接期"至少留这么多"的检查，实际栈从 RAM 顶向下生长，深浅取决于调用链和中断嵌套），把两块 4KB 大缓冲挂进一个栈深不可控的函数里，等于埋一颗深浅看运气的雷；钉成静态区，占用确定化，栈完整留给调用链。

顺带一提，每个慢操作后面都紧跟 `feed_dog()`。本项目 IWDG 配置为 256 分频、重装 2340（LSI 按 40kHz 计），满门狗期约 15 秒——单看数字很宽裕（一次 64KB 块擦最坏 3 秒远不会咬），但 30 次擦写重试叠上 `HAL_Delay(100)`、加上日后任何人往循环里添慢代码，都可能把单圈耗时拖到不可预期。喂狗点铺得密，是让任何一段慢下来都来得及喂下一条狗。

## 四、ota_info：元数据的主备双份与 seq

到目前为主都是"搬运工"视角。真正的心脏是那份记录"谁当选"的元数据——它要是断了电还出错，前面全白搭。

### 4.1 三个结构体

```c
/* 单个固件的描述，16 字节（实际产品另含 1 字节密钥槽 + 64 字节 Ed25519 签名，共 84 字节，此处略） */
typedef struct {
    uint32_t size;       /* 固件字节数 */
    uint32_t crc;        /* 对整份固件的 CRC32 */
    uint32_t timestamp;  /* UTC 时间戳，用于比较新旧 */
    uint32_t version;    /* 版本号：major(8).minor(8).patch(16) */
} app_info_t;

/* 下载上下文：记录"下载进行到哪了"，也住在外部 flash */
typedef enum {
    DL_STATE_INVALID = 0xFF,
    DL_STATE_IDLE = 0,
    DL_STATE_FULL_UPDATE_ERASING,
    DL_STATE_FULL_UPDATE_DOWNLOADING,
    DL_STATE_FULL_UPDATE_VERIFYING,
    DL_STATE_FULL_UPDATE_APPLYING,
} dl_state_t;

typedef struct {
    uint8_t  state;     /* dl_state_t */
    uint8_t  appid;     /* 正在下载的目标分区，永不为 0（Factory 不参与 OTA） */
    uint8_t  resv[2];
    uint32_t received;  /* 已接收字节数 */
    uint32_t crc;       /* 已接收部分的 CRC32 累加值 */
} dl_ctx_t;             /* 12 字节 */

/* 整份 OTA 元数据，写在 NorFlash 的 Master/Backup 两区 */
typedef struct {
    uint32_t seq;        /* 序列号，每次更新 +1；大者为新，小者可安全覆写 */
    uint8_t  current_app;/* 当前运行的 App ID：0/1/2 */
    uint8_t  resv[3];
    dl_ctx_t dlctx;      /* 下载上下文（APP 用，BL 忽略） */
    app_info_t factory;  /* Factory 分区固件信息 */
    app_info_t app1;     /* App1 分区固件信息 */
    app_info_t app2;     /* App2 分区固件信息 */
} ota_info_t;

/* 元数据内存映像：BL/APP 两侧各编入一份全局变量，改完经 save_ota_info() 落盘 */
extern ota_info_t ota_info;
```

### 4.2 seq 翻写：断电安全的写法

写 Flash 无法原子化——擦除（全变 0xFF）和编程（逐字写入）之间断电，那份数据就是半成品。经典解法就是双份 + 版本号：

> **永远翻写旧的那份。写的过程中断电，旧的半份作废，新的另一份还完整。**

"哪份是旧的"由 `seq` 判定：

```c
/* 读 master/backup 两区的 seq，找出旧的那份，记进 sysctx.dat.st.otaid */
void findout_which_ota_info_is_older(void) {
    uint32_t seq_master, seq_backup;
    norflash_read(nf, NORFLASH_OTA_MASTER_ADDR, (uint8_t*)&seq_master, 4);
    norflash_read(nf, NORFLASH_OTA_BACKUP_ADDR, (uint8_t*)&seq_backup, 4);

    if (seq_master == 0xFFFFFFFF && seq_backup == 0xFFFFFFFF)
        sysctx.dat.st.otaid = FLASH_OTA_ID_MASTER;    /* 全新芯片 */
    else if (seq_master == 0xFFFFFFFF)
        sysctx.dat.st.otaid = FLASH_OTA_ID_MASTER;    /* master 无效即旧 */
    else if (seq_backup == 0xFFFFFFFF)
        sysctx.dat.st.otaid = FLASH_OTA_ID_BACKUP;
    else
        sysctx.dat.st.otaid = (seq_master <= seq_backup) ? FLASH_OTA_ID_MASTER
                                                         : FLASH_OTA_ID_BACKUP;
    save_system_context();
}

/* 把内存里的 ota_info 翻写进"旧"的那份，然后翻转 otaid */
void save_ota_info(void) {
    if (sysctx.dat.st.otaid == FLASH_OTA_ID_MASTER) {
        norflash_erase_sector(nf, NORFLASH_OTA_MASTER_ADDR);
        norflash_write(nf, NORFLASH_OTA_MASTER_ADDR, (uint8_t*)&ota_info, sizeof(ota_info_t));
    } else {
        norflash_erase_sector(nf, NORFLASH_OTA_BACKUP_ADDR);
        norflash_write(nf, NORFLASH_OTA_BACKUP_ADDR, (uint8_t*)&ota_info, sizeof(ota_info_t));
    }
    sysctx.dat.st.otaid = !sysctx.dat.st.otaid;   /* 下次翻写另一份 */
}
```

于是任何时刻读元数据，都读 `otaid` 指向的**另一份**（新的那份）：

```c
findout_which_ota_info_is_older();
if (sysctx.dat.st.otaid == FLASH_OTA_ID_MASTER)
    norflash_read(nf, NORFLASH_OTA_BACKUP_ADDR, (uint8_t*)&ota_info, sizeof(ota_info_t));
else
    norflash_read(nf, NORFLASH_OTA_MASTER_ADDR, (uint8_t*)&ota_info, sizeof(ota_info_t));
```

画成断电时刻表一目了然：

| 断电时刻          | Master    | Backup    | 下次上电                           |
| ----------------- | --------- | --------- | ---------------------------------- |
| 平稳期            | seq=N     | seq=N-1   | 读 N（Backup 旧，翻写 Backup）     |
| 翻写 Backup 擦除后 | N         | 0xFF      | 读 N（Backup 无效即旧）            |
| 翻写 Backup 中途  | N         | 半成品    | 读 N（seq 不对即旧，CRC/字段再兜底）|
| 翻写完成          | N         | N+1       | 读 N+1                             |

没有一个时刻会出现"两份都不可用"。`0xFFFFFFFF` 是全新擦除态天然标志；写一半的 `seq` 要么是 0xFF 要么不大于完整那份的 seq——除非写一半恰好把一个**更大**的 seq 写进去了（NorFlash 只能 1→0，擦除后写 seq 必然完整写完才轮到写别的字段，seq 又是结构体第一个字段，写完它时整份必然已经过半）。真要较真到极端 case，还有最后一道兜底：读出来后逐项校验（`current_app <= 2`、`size` 合法、整份 CRC 校验通过才信），两份都烂就回落出厂流程。

这里的 `seq` 用 `uint32_t` 单调递增，注释里写着一句很诚实的话："i don't believe seq will overflow"——每秒升级一次也要 136 年。

还有一个真实的坑要留名：`sizeof(ota_info_t)` 是 272 字节（含签名时），**超过 NorFlash 单页 256 字节**。驱动里有个只写单页的 `norflash_write_page()`，遇到超长直接静默返回参数错误。排查"元数据为什么偶尔丢"查了一个下午，最后发现是调错了函数——跨页必须用 `norflash_write()`。从此这条成了代码评审必查项。

## 五、APP 侧：下载状态机

固件下载发生在 APP 里，复用现成的 4G TCP 栈。核心是一个慢速状态机：`ota_1s_event()` 每秒醒一次看超时和触发条件，`ota_run()` 在主循环里跑当前状态，网络事件（`ota_on_*` 回调）推进状态。

### 5.1 选目标分区：A/B 乒乓

`ota_init()` 的第一件事是搞清楚"我是谁、我要升级谁"：

```c
static app_info_t* papp;     /* 当前运行分区的 info */
static app_info_t* pappu;    /* 待升级分区的 info */
static uint32_t flash_addr;  /* 待升级分区的外部 flash 地址 */

void ota_init(void) {
    findout_which_ota_info_is_older();
    /* ...读出较新那份 ota_info... */

    if (ota_info.current_app == FLASH_APP_ID_FACTORY) {
        papp = &ota_info.factory;  pappu = &ota_info.app1;
        flash_addr = NORFLASH_APP1_ADDR;
        appid_to_upgrade = FLASH_APP_ID_APP1;
    } else if (ota_info.current_app == FLASH_APP_ID_APP1) {
        papp = &ota_info.app1;     pappu = &ota_info.app2;
        flash_addr = NORFLASH_APP2_ADDR;
        appid_to_upgrade = FLASH_APP_ID_APP2;
    } else {  /* APP2 */
        papp = &ota_info.app2;     pappu = &ota_info.app1;
        flash_addr = NORFLASH_APP1_ADDR;
        appid_to_upgrade = FLASH_APP_ID_APP1;
    }

    /* 下载上下文异常复位：上次断电停在中间状态，一律归零重来 */
    switch (ota_info.dlctx.state) {
        case DL_STATE_INVALID:
        case DL_STATE_IDLE:
            break;
        default:
            ota_info.dlctx.state = DL_STATE_IDLE;
            ota_info.seq++;
            save_ota_info();
            sysctx.dat.st.otaid = !sysctx.dat.st.otaid;
            break;
    }
}
```

三行 if 是乒乓的本质：**升级目标永远是"不是我"的下一个分区**。Factory→App1→App2→App1→App2……当前运行分区的数据永远不会被下载写碰——这就是"下载不会杀死自己"的分区级保证。

`dlctx` 异常复位是另一处细节：断电时状态机停在 ERASING/DOWNLOADING 中间，重启后这些状态对应的 RAM 变量（地址、进度）全丢了，光凭 flash 里的 state 字段接不上。与其带病续传，不如归零：下载本身有超时重传，重来一遍的代价可接受。诚实地说，按 sector 断点续传是 TODO——目前是"擦除可恢复（重擦幂等）、下载断电重来"的取舍。

### 5.2 ota_run：擦除与下载

状态机本体是个 `uint8_t` 的 `ota_state`，取值如下（已砍掉本文不展开的差分/回退分支）：

```c
enum {
    OTA_STATE_IDLE,                    /* 平稳期 */
    OTA_STATE_IDLE_TIMEOUT,            /* 查询超时后的歇息 */
    OTA_STATE_IDLE_NO_NEW_VERSION,     /* 无新版本 */
    OTA_STATE_TIMEUP,                  /* 触发条件满足，待发起查询 */
    OTA_STATE_CHECKING,                /* 已发查询，等服务器响应 */
    OTA_STATE_TIMEOUT,                 /* 查询超时 */
    OTA_STATE_FULL_UPDATE_PREPARING,   /* 全量升级：计算擦除区 */
    OTA_STATE_FULL_UPDATE_ERASING,     /* 全量升级：擦目标分区 */
    OTA_STATE_FULL_UPDATE_DOWNLOADING, /* 全量升级：收块 */
    OTA_STATE_FULL_UPDATE_APPLYING,    /* 已生效，等重启 */
    OTA_STATE_ERROR,                   /* 错误，停留到下次上电 */
    OTA_STATE_REBOOTING,               /* 正在重启 */
};
```

状态机的骨架（节选，去掉了回退/差分分支）：

```c
void ota_run(void) {
    switch (ota_state) {
    case OTA_STATE_TIMEUP:
        ota_state = OTA_STATE_CHECKING;
        cli_send_ota_check(OTA_CLI_CTX, papp);     /* 问服务器：有新版本吗 */
        ota_timeout = OTA_TIMEOUT_MAX;
        break;

    case OTA_STATE_FULL_UPDATE_PREPARING:
        erase_end_addr = flash_addr;    /* 罪魁祸首：这里曾经忘了 +flash_addr */
        erase_end_addr += (pappu->size + NORFLASH_SECTOR_SIZE - 1)
                          & ~(NORFLASH_SECTOR_SIZE - 1);   /* 按 4K 向上取整 */
        addr = flash_addr;
        ota_info.seq++;
        ota_info.dlctx.state = DL_STATE_FULL_UPDATE_ERASING;   /* 先落状态再干活 */
        ota_info.dlctx.received = 0;
        ota_info.dlctx.crc = 0;
        save_ota_info();        /* 状态迁移即时持久化 */
        sysctx.dat.st.otaid = !sysctx.dat.st.otaid;
        ota_state = OTA_STATE_FULL_UPDATE_ERASING;
        break;

    case OTA_STATE_FULL_UPDATE_ERASING:
        if (addr < erase_end_addr) {
            if ((addr % NORFLASH_BLOCK_SIZE) == 0 &&
                addr + NORFLASH_BLOCK_SIZE <= erase_end_addr) {
                norflash_erase_block(nf, addr);    /* 64K 块擦更快 */
                addr += NORFLASH_BLOCK_SIZE;
            } else {
                norflash_erase_sector(nf, addr);   /* 4K 兜底 */
                addr += NORFLASH_SECTOR_SIZE;
            }
            erase_progress = (addr - flash_addr) * 100 / (erase_end_addr - flash_addr);
        } else {
            addr = flash_addr;
            ota_info.seq++;
            ota_info.dlctx.state = DL_STATE_FULL_UPDATE_DOWNLOADING;
            ota_info.dlctx.received = 0;
            ota_info.dlctx.crc = crc32_init();
            save_ota_info();
            sysctx.dat.st.otaid = !sysctx.dat.st.otaid;
            ota_state = OTA_STATE_FULL_UPDATE_DOWNLOADING;
            request_next_full_app_block();         /* 摇人：开始要数据 */
        }
        break;

    case OTA_STATE_FULL_UPDATE_APPLYING:
        if (host.settings.ota_settings.cfg.st.auto_install) {
            host_save_all_immediately();           /* 用户数据落盘 */
            reboot("ota");                          /* 见好就收，重启换新 */
        }
        break;
    }
}
```

两处设计值得停下看：

* **每次状态迁移都 `save_ota_info()`**。代价是每次迁移多一次 sector 擦写（4KB 擦+写约几十毫秒），换来的是"元数据永远不落后于现实两个状态"。擦除中途断电？重启后 `dlctx.state` 仍是 ERASING，`ota_init` 复位成 IDLE，一切重来，无损。元数据的 sector 每轮升级最多被写五六次，NorFlash 10 万次寿命，够用到产品退市。
* **块擦优先、sector 兜底**。W25Q32 块擦 64KB 一次搞定，sector 擦 16 次，尾部不足一块的零头用 sector 收边。擦除全程被 `ota_run` 每圈推进一点，主循环（LCD/按键/探测器）完全不卡。

### 5.3 收数据：offset 对齐、CRC 累加、翻标志

服务器把固件切块送来，每块的回调是整个 OTA 的收银台：

```c
void ota_on_full_app_data(const ota_full_app_data_res_t* res) {
    if (ota_state != OTA_STATE_FULL_UPDATE_DOWNLOADING)
        return;

    if (res->result == RES_OK &&
        res->offset == ota_info.dlctx.received &&    /* 顺序性：必须接得上 */
        0 < res->size && res->size <= IAP_BLOCK_MAX) {
        /* 实际产品这里还先验了本块自身的 CRC（对 res->dat 算一遍与 res->crc 比对），
           与整份 CRC 是两级校验，此处略去以聚焦主线 */

        ota_timeout = OTA_TIMEOUT_MAX;               /* 有响应，重置超时 */

        norflash_write(nf, flash_addr + ota_info.dlctx.received, res->dat, res->size);

        ota_info.dlctx.received += res->size;
        ota_info.dlctx.crc = crc32_update(ota_info.dlctx.crc, res->dat, res->size);

        if (ota_info.dlctx.received < pappu->size) {
            request_next_full_app_block();           /* 下一块 */
        } else {
            ota_info.dlctx.crc = crc32_finalize(ota_info.dlctx.crc);
            if (ota_info.dlctx.crc == pappu->crc) {
                /* 整份 CRC 对上了 —— 这是"生效"的时刻 */
                ota_info.seq++;
                ota_info.current_app = appid_to_upgrade;   /* 只改这一个标志 */
                ota_info.dlctx.state = DL_STATE_IDLE;
                ota_info.dlctx.received = 0;
                ota_info.dlctx.crc = 0;
                save_ota_info();
                sysctx.dat.st.otaid = !sysctx.dat.st.otaid;
                ota_state = OTA_STATE_FULL_UPDATE_APPLYING;
            } else {
                ota_state = OTA_STATE_ERROR;
            }
        }
    } else {
        ota_state = OTA_STATE_ERROR;
    }
}

static void request_next_full_app_block(void) {
    ota_full_app_data_req_t req;
    req.offset = ota_info.dlctx.received;
    req.size = pappu->size - ota_info.dlctx.received;
    if (req.size > IAP_BLOCK_MAX)     /* 单块上限，比如 1KB */
        req.size = IAP_BLOCK_MAX;
    req.version = pappu->version;
    cli_send_ota_get_full_app_data(OTA_CLI_CTX, &req);
}
```

注意"生效"的物理含义：**下载完成的那一刻，片内运行区一个字节都没动**。变的只是外部 Flash 里 12 字节的 `current_app` 标志（连它也是通过翻写整套 ota_info 完成的）。新固件在下次重启、由 BL 验证搬运之后才真正上岗。这个"写标志≠换固件"的分离，是整套方案心理安全感的来源。

超时重传在秒级事件里：

```c
void ota_1s_event(void) {
    if (ota_timeout && ota_state >= OTA_STATE_CHECKING &&
        ota_state <= OTA_STATE_FULL_UPDATE_DOWNLOADING) {
        if (--ota_timeout == 0) {
            if (ota_state == OTA_STATE_FULL_UPDATE_DOWNLOADING) {
                ota_timeout = OTA_TIMEOUT_MAX;
                request_next_full_app_block();   /* 丢块重发，不升级不降级 */
            } else {
                ota_state = OTA_STATE_TIMEOUT;
            }
        }
    }
}
```

4G 网络下丢块是常态，下载状态对超时的反应是**重发请求**而不是失败；只有查询阶段超时才算失败回 IDLE。状态机全图：

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> CHECKING : 检查周期到 / 用户请求
    CHECKING --> IDLE_NO_NEW : 无新版本
    CHECKING --> FULL_PREP : 有新版本(全量)
    CHECKING --> TIMEOUT : 查询超时
    FULL_PREP --> FULL_ERASE : 计算擦除区 + dlctx落盘
    FULL_ERASE --> FULL_ERASE : 64K块擦/4K兜底
    FULL_ERASE --> FULL_DL : 擦完置DOWNLOADING + 首块请求
    FULL_DL --> FULL_DL : 收块→写flash→CRC累加→请求下一块
    FULL_DL --> APPLY : 整份CRC通过, seq++, 翻current_app
    FULL_DL --> FULL_DL : 超时→重发当前块
    APPLY --> REBOOT : auto_install=1
    APPLY --> APPLY : 等用户手动重启
    REBOOT --> BL : reboot()
    IDLE_NO_NEW --> IDLE
    TIMEOUT --> IDLE
```

## 六、BL 侧：启动决策与逐级回退

重启之后，舞台交还 BL。

### 6.1 启动顺序：一张三元素的选票

```c
/* boot order:
 * 1. current_app  —— 上次运行的
 * 2. 另一个 App   —— AB 互备
 * 3. factory      —— 出厂兜底
 */
void check_ota(void) {
    uint8_t boot[3], n = 0;

    findout_which_ota_info_is_older();
    /* ...读出较新那份 ota_info... */

    if (ota_info.current_app > FLASH_APP_ID_MAX) {
        return;    /* 元数据全烂，留在 BL */
    } else if (ota_info.current_app == FLASH_APP_ID_FACTORY) {
        boot[n++] = FLASH_APP_ID_FACTORY;
    } else {
        boot[n++] = ota_info.current_app;
        boot[n++] = (ota_info.current_app == FLASH_APP_ID_APP1)
                        ? FLASH_APP_ID_APP2 : FLASH_APP_ID_APP1;
        boot[n++] = FLASH_APP_ID_FACTORY;
    }

    for (uint8_t i = 0; i < n; i++) {
        if (try_load_flash_app(boot[i])) {
            sysctx.dat.st.appid = boot[i];
            if (ota_info.current_app != boot[i]) {
                /* 实际加载的和元数据说的不一样（回退发生了），
                   把现实写回元数据 */
                ota_info.seq++;
                ota_info.current_app = boot[i];
                save_ota_info();
                sysctx.dat.st.otaid = !sysctx.dat.st.otaid;
            }
            return;
        }
    }
    /* 三个都失败：留在 BL */
}
```

`boot[]` 数组就是全部的回退哲学：先信元数据，失败了换备胎，备胎也烂了回工厂。**升级失败自动回退发生在下一次上电**——新固件写坏了（CRC 不过），`try_load_flash_app` 返回 false，循环自然走到下一票。用户感知是"升级没成，设备还是好的"，而不是砖。

### 6.2 try_load_flash_app：验、比、搬

```c
static bool try_load_flash_app(uint8_t appid) {
    uint32_t flash_addr = get_norflash_app_addr(appid);
    app_info_t* papp = appid == FLASH_APP_ID_FACTORY ? &ota_info.factory
                     : appid == FLASH_APP_ID_APP1     ? &ota_info.app1
                                                       : &ota_info.app2;
    uint8_t fail_times = 0;

    if (papp->size == 0 || papp->size > APP_MAX_SIZE)
        return false;

    /* 1. 整份 CRC —— 先信数据本身 */
    uint32_t crc = crc32_init();
    for (uint32_t i = 0; i < papp->size;) {
        uint32_t len = papp->size - i;
        if (len > sizeof(buf.total))
            len = sizeof(buf.total);
        norflash_read(nf, flash_addr + i, buf.total, len);
        crc = crc32_update(crc, buf.total, len);
        i += len;
        feed_dog();
    }
    if (crc32_finalize(crc) != papp->crc)
        return false;

    /* 2. 快速路径：内容已在片上（上次启动搬过），零擦写直接过 */
    if (norflash_equals_onchip(flash_addr, APP_BASE_ADDR, papp->size))
        return true;

    /* 3. 逐页比对搬运：差异页擦+写+回读，各有 30 次重试 */
    for (uint32_t i = 0; i < papp->size;) {
        uint32_t len = papp->size - i;
        if (len > sizeof(buf.split.flash))
            len = sizeof(buf.split.flash);
        norflash_read(nf, flash_addr + i, buf.split.flash, len);
        iap_read_bytes(APP_BASE_ADDR + i, buf.split.iap, len);
        if (memcmp(buf.split.flash, buf.split.iap, len) != 0) {
            if (!iap_erase_page_check(APP_BASE_ADDR + i)) {
                if (++fail_times < 30) { HAL_Delay(100); continue; }
                return false;
            }
            if (!iap_write_bytes_check(APP_BASE_ADDR + i, buf.split.flash, len)) {
                if (++fail_times < 30) { HAL_Delay(100); continue; }
                return false;
            }
        }
        i += len;
        feed_dog();
    }
    return true;
}
```

联合体缓冲是个内存小技巧：两块 2KB 用 `union` 摆在同 4KB 空间里——快速校验路径只需要连续 4KB，比对路径需要拆成"外部侧/片上侧"各 2KB，一份数组两种切法：

```c
union {
    uint8_t total[FLASH_PAGE_SIZE * 2];      /* CRC 校验：连续读 */
    struct {
        uint8_t iap[FLASH_PAGE_SIZE];        /* 比对搬运：片上侧 */
        uint8_t flash[FLASH_PAGE_SIZE];      /* 比对搬运：外部侧 */
    } split;
} buf;
```

三次防御层层递进：元数据说有固件（size 合法）→ 数据本身没坏（整份 CRC）→ 片上已经是它（memcmp 快速路径）。走到第三步的擦写是最后手段，而且写完回读。启动最坏代价（全量搬运 454KB）约十几秒，最好代价（一切已就绪）零擦写毫秒级。日常重启全是快速路径，只有 OTA 后第一次重启才付出搬运成本。

### 6.3 出厂固件首启搬移：只烧一次的产线

最后一块拼图是产线效率。理想产线：烧录器只烧**一个**文件到 `0x08000000`（BL + 出厂元数据 + 出厂 APP 连体），设备首次上电自动完成外部 Flash 初始化。原理：出厂元数据区（片内 `0x0800E000`，2KB）由烧录工具随固件一起写入，BL 上电检测到它有效，就把片上 454KB 出厂固件复制到外部三个分区、初始化 ota_info、最后**擦掉片上元数据**防止重复搬移：

```mermaid
flowchart TD
    A[BL 上电] --> B{片上出厂元数据有效?<br/>size 合法 + 整份 CRC 通过}
    B -->|否| C[正常 check_ota 流程]
    B -->|是| D1[复制片上固件到外部 Factory 区<br/>逐 sector 比对, 一致跳过]
    D1 --> D2[同样复制到 App1 / App2]
    D2 --> D3[初始化 ota_info:<br/>seq=0, 三区信息都 = 出厂元数据]
    D3 --> D4[双份写入 Master + Backup]
    D4 --> E[擦除片上出厂元数据]
    E --> C
```

关键代码（节选）：

```c
static app_info_t meta;      /* 片上出厂元数据，check_onchip_factory_metadata() 读出并 CRC 验过 */

void copy_onchip_factory_app_to_norflash(void) {
    ota_info_t ota_verify;
    copy_area_if_needed(NORFLASH_FACTORY_APP_ADDR, meta.size);
    copy_area_if_needed(NORFLASH_APP1_ADDR, meta.size);
    copy_area_if_needed(NORFLASH_APP2_ADDR, meta.size);

    findout_which_ota_info_is_older();
    /* 读出旧的那份，全部字段推倒重来 */
    ota_info.seq = 0;                     /* 出厂重置，seq 从零开始 */
    ota_info.current_app = FLASH_APP_ID_FACTORY;
    ota_info.factory = meta;
    ota_info.app1 = meta;
    ota_info.app2 = meta;

    /* 双份都写（这里不是主备翻写，是初始化，两份都写） */
    norflash_erase_sector(nf, NORFLASH_OTA_MASTER_ADDR);
    norflash_write(nf, NORFLASH_OTA_MASTER_ADDR, (uint8_t*)&ota_info, sizeof(ota_info_t));
    norflash_read(nf, NORFLASH_OTA_MASTER_ADDR, (uint8_t*)&ota_verify, sizeof(ota_info_t));
    if (memcmp(&ota_info, &ota_verify, sizeof(ota_info_t)) != 0)
        reboot("bl.iap");
    /* backup 同样写 + 同样验证... */

    /* 擦掉片上元数据，本流程一次性 */
    iap_erase_page_check(ST_ROM_OFFSET + META_OFFSET);
}
```

首次搬移约 20 秒（三区各 454KB 复制），产线上设备通电老化阶段顺手完成，之后永远不会再走这条路径。`seq=0` 重置的用意：把 NorFlash 上的版本历史彻底归零，此后 `findout_which_ota_info_is_older` 从干净状态起算。

至此全链路闭环。升一次级的完整旅程：

```mermaid
flowchart LR
    subgraph APP["APP（现任固件）"]
        A1["查服务器: 有新版本"] --> A2[擦外部目标分区]
        A2 --> A3[分块下载+CRC累加<br/>断电重来,超时重发]
        A3 --> A4[整份CRC通过<br/>seq++ 翻current_app]
        A4 --> A5[reboot]
    end
    A5 --> B1
    subgraph BL["BL（下次上电）"]
        B1[读最新ota_info<br/>check_ota定顺序] --> B2[try_load_flash_app:<br/>CRC→比对→搬运]
        B2 --> B3[jump_to_app]
    end
    B3 --> C[新固件上岗<br/>旧固件仍在另一分区待命]
```

## 七、踩坑清单

一路走来的坑，按疼痛等级排序：

1. **272 字节跨页静默失败**。`ota_info_t`（含签名时 272 字节）超过 NorFlash 单页 256 字节，写单页的驱动函数静默返回参数错误，上层不看返回值。症状是"元数据偶尔丢"，排查一下午。教训：跨页结构体写 NorFlash 必须用跨页安全的写函数；**驱动返回值一行都不能瞎**。
2. **`erase_end_addr` 忘了加基址**。计算目标分区擦除终点时写成了 `pappu->size` 向上取整的"分区内偏移"，忘了 `+flash_addr`。擦的是 0 号分区往后 454KB——从 OTA Master 区一路擦穿。这段代码现在还留着 `/* 罪魁祸首，忘了+flash_addr */` 的注释示众。教训：**分区偏移和绝对地址混用时，一律以绝对地址为准**，宏里最好只提供绝对地址版本。
3. **跳转前禁中断 = APP 必死**。直觉上跳转前"收拾干净"：`__disable_irq()` + `HAL_DeInit()`。实际 HAL 的超时机制全靠 SysTick 中断，禁了中断的 APP 在第一个 `HAL_Delay` 里死等。定稿版本两个都不做，让 APP 自己接管。
4. **共享内存是协议，不是变量**。`sysctx` 两侧各自编入，BL 改了结构体 APP 没重编，位域读出来全是错位——软复位后设备行为诡异且不可复现。对策：`_Static_assert(sizeof == 12)` 双侧同报错 + "改结构体必须双侧同编同发版"写进注释，把隐性协议显性化。
5. **栈顶没给共享内存让位**。`_estack` 仍指 RAM 顶，深中断嵌套写穿栈底踩进 `.shared_mem`。CRC 会发现，但只表现为"交接偶尔失效"。链接脚本里 `_estack = _shared_mem_addr - 4` 这行必须显式存在。
6. **长循环必须铺满喂狗点**。IWDG 满门狗期约 15 秒（256 分频 × 重装 2340 @ 40kHz LSI），单次 NorFlash 块擦、454KB CRC 校验、逐页搬运都咬不到——但重试循环（30 次 × 100ms 延时）和日后塞进循环的慢代码会。每个循环体里 `feed_dog()` 比业务逻辑还显眼——这是故意的，宁要密不要漏。
7. **下载断点不续传**。`dlctx.state` 存了 DOWNLOADING，但 RAM 侧的进度变量断电即丢，目前策略是复位重来（擦除幂等，下载重来）。按 sector 续传是明确的 TODO——够用优先。

## Reference

* RM0008 — STM32F103 参考手册，Flash 编程章节（页擦/字编/解锁时序的权威定义）
* AN2557 — STM32F10xxx In-Application Programming (IAP) 应用笔记
* Winbond W25Q32JV Datasheet — 4KB/64KB/32K 擦除层次与页编程时序
* zlib — CRC32 查表实现参考
* mermaid.live — 文中流程图/状态图的语法验证
