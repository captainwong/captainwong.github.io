---
layout: post
title:  "抛弃 uVision：Git Bash + GNU Make 编译 Keil C51 工程"
subtitle: "把 IDE 藏起来的构建参数，一行行摊在阳光下"
date:   "2026-12-03"
author: "cj"
mermaid: true
tags:
    c51
    keil
    make
    toolchain
    embedded
---

# 抛弃 uVision：Git Bash + GNU Make 编译 Keil C51 工程

## 0. 起因

这篇的出生证明要从另一篇教程说起。老板要求我给同事们科普 AI 辅助编程——我们的同事画像非常整齐：平时用 Keil 写单片机程序，没碰过 VS Code，更别提 AI。我推荐的是 VS Code + CodeBuddy，为此写了一篇上手指南。

指南写到一半，卡在一句违心的话上：**"VS Code 不是编译器，不能替代 Keil，我们仍然用 Keil 编译、生成 hex、烧录。"** 也就是说，同事们未来的工作流是——在 VS Code 里让 AI 帮你写代码，切到 uVision 点一下 Build，再切回来把编译错误喂给 AI……两头横跳。当然是可以的，就是不够优雅。写下那句话的时候我浑身难受，干脆一不做二不休：把 Keil 的编译器从 IDE 里拆出来交给 GNU Make——从此 VS Code 一个窗口搞定写代码、AI、编译三件事。

拆的对象是一个真实项目（[captainwong/stc_isp_demo](https://github.com/captainwong/stc_isp_demo)，STC8H8K64U 上的串口 IAP Bootloader，架构故事见[上一篇考古文](https://wangyapeng.me/2026/12/03/c51-stc8h-iap-ota-archaeology/)）的完整构建：**Git Bash + GNU Make + Keil C51 命令行工具链**。先在公司内部以教程形式流传，现在感觉没什么可藏着掖着的，整理成博文公开——不提供本地开箱即用的工具包，读者直接 clone 仓库、备好三样前置（Git Bash + make、Keil C51、TCC）就能复现全文的每一条命令。

实测环境：

* Windows 10/11 + Git for Windows 2.55.0 + GNU Make 4.4.1（手动放入 Git 的 `usr/bin`，见第 2 节——**Git 不自带 make**）
* Keil C51 V9.60.7.0
* 一条命令 `./make.sh` 完成双工程构建 + 容量检查 + 固件转换，全程 3~4 秒/工程

## 1. 为什么要用命令行编译

"不优雅"只是最表层的动机。uVision 是 8051 开发的传统选择，但它有四个实打实的局限：

* **不便于自动化**：CI/CD 服务器上没有图形界面，没人去点 "Build"；
* **工程文件难做版本管理**：`.uvproj/.uvopt` 是 XML 与二进制的混合体，多人协作合并冲突频繁；
* **构建过程不透明**：IDE 隐藏了编译、链接、定位的具体参数，出问题只能翻输出窗口；
* **无法做参数化构建**：比如本项目需要为 USER_APP 动态计算中断向量基址（`INTVECTOR`）和代码段定位（`CLASSES`）——分区一改全链路要跟着走，这在 IDE 里意味着每次手工改工程配置。

而 git-bash + make + Makefile 的组合反过来：所有编译/链接参数显式写在 Makefile 里进 git；用 shell 脚本从头文件的分区宏里**动态计算**链接参数——改一处分区，构建全链路自动跟随。这是 IDE 做不到的，也是本方案的核心卖点。

## 2. 环境清单

| 组件 | 版本（实测） | 位置 | 作用 |
|---|---|---|---|
| Git for Windows | 2.55.0 | `C:\Program Files\Git` | bash、sed/awk/grep 等整套 GNU 工具 |
| Keil C51 | V9.60.7.0 (C51.EXE) | `D:\mdk\C51` | 编译器/汇编器/链接器/HEX 转换 |
| GNU Make | 4.4.1 | 手动放入 Git 的 `usr/bin` | 构建引擎（**Git for Windows 不自带**，见下方说明） |
| TCC | 0.9.27 (x86_64) | 手动下载：[TinyCC](https://github.com/TinyCC/tinycc) | 运行 `c51io.c` 代码生成器，产出 `gpio.h` |

两点说明：

1. **GNU Make 不随 Git for Windows 分发**。Git Bash 自带 bash/sed/awk/grep 一整套 GNU 工具，唯独没有 make——全新安装的 Git Bash 里 `make: command not found` 才是正常状态。我自己就栽过跟头：用了几年的机器上 `make` 一直"开箱即用"，换了台新机器才发现根本不是自带的——翻文件时间戳才想起当年是手动放进去的（Git 升级会保留 `usr/bin` 里的"外来户"，所以完全忘了这回事）。获取方式任选其一：
   * [ezwinports](https://sourceforge.net/projects/ezwinports/files/) 下载 `make-4.4.1-without-guile-w32-bin.zip`，解压后把 `make.exe` 丢进 `C:\Program Files\Git\usr\bin\`；
   * [equation.com](https://www.equation.com/servlet/equation.cmd?fa=make) 直接下载 x86_64 的单文件 `make.exe`；
   * 有 Chocolatey 的话 `choco install make -y`。

   放进 Git 的 `usr/bin` 有个额外好处：Git 升级不会动它，一次安装长期有效。若某些终端（如 VS Code 集成终端配置不当）仍提示 `make: command not found`，补一下 PATH：

   ```bash
   export PATH="/c/Program Files/Git/usr/bin:$PATH"
   ```

2. **Keil C51 只需安装，无需激活 IDE**。命令行工具（`C51.EXE`、`A51.EXE`、`LX51.EXE`、`OHX51.EXE`）都在 `Keil安装目录\C51\BIN` 下。本仓库 Makefile 默认路径是 `/d/mdk/C51`（git-bash 写法，对应 `D:\mdk\C51`），安装位置不同就改 Makefile 开头的 `C51_DIR` 变量。

3. **TCC 需手动下载**。从 [TinyCC](https://github.com/TinyCC/tinycc) 的 [releases](https://github.com/TinyCC/tinycc/releases) 页下载 0.9.27 的 win64 版（`tcc-0.9.27-win64-bin.zip`），解压到任意位置，改 Makefile 的 `TCC` 变量指向 `tcc.exe` 即可。TCC 在构建里只干一件事：跑第 5.6 节的 `c51io.c` 代码生成器。

验证环境：

```bash
$ make --version
GNU Make 4.4.1_st_20231030-1220
Built for x86_64-w64-mingw32

$ /d/mdk/C51/Bin/C51.EXE
C51 COMPILER V9.60.7.0
...
```

## 3. Keil C51 命令行"四件套"

抛弃 IDE 后，构建一个 8051 程序需要自己串起四个工具——对应 GCC 世界里的 `gcc → as → ld → objcopy`：

```mermaid
flowchart LR
    A[.c 源文件] -->|C51.EXE 编译| O1[.obj]
    B[.asm 汇编] -->|A51.EXE 汇编| O2[.obj]
    O1 --> L
    O2 --> L[LX51.EXE 链接/定位<br/>多个 obj 逗号分隔<br/>CLASSES/INTVECTOR 在这里生效]
    L --> ABS[.ABS 即 OMF2]
    ABS -->|OHX51.EXE 转换| HEX[.hex Intel HEX]
```

| 工具 | 作用 | 典型用法 |
|---|---|---|
| `C51.EXE` | C 编译器 | `C51.EXE main.c "OPTIMIZE(9,SPEED) SMALL" "OBJECT(out/main.obj)" "PRINT(out/main.lst)"` |
| `A51.EXE` | 汇编器 | `A51.EXE isr.asm "SET (SMALL) DEBUG EP" "OBJECT(out/isr.obj)"` |
| `LX51.EXE` | 链接器/定位器（扩展版 BL51） | `LX51.EXE a.obj,b.obj,c.obj TO out.ABS "REMOVEUNUSED" "CLASSES(...)"` |
| `OHX51.EXE` | OMF→Intel HEX | `OHX51.EXE out.ABS "HEXFILE(out.hex)"` |

从 GCC 世界过来的同学，有四个必须刻进肌肉记忆的差异：

1. **C51 的参数不带 `-` 前缀**，用 `KEY(value)` 形式。因为参数里有括号和空格，在 bash 里必须整体加引号：`"OPTIMIZE(9,SPEED) SMALL"`。
2. **LX51 链接多个 .obj 时用逗号分隔**，不是空格——这是 Makefile 里要 `sed 's/ /,/g'` 转换的原因（见第 5 节）。
3. **退出码语义特殊**，Makefile 必须专门处理：
   * `0`：完全成功；
   * `1`：成功但有警告——构建应当继续；
   * `≥2`：有错误——构建必须失败。

   直接 `set -e` 会在"警告"时误杀构建，所以每条编译命令都包了一层 `set +e ... 判断退出码 ... set -e` 的壳（见第 5 节）。
4. **LX51 vs BL51**：LX51 是扩展链接器，配合 `OMF2` 目标格式支持 `CLASSES` 精确定位。本项目要用，所以链接是 LX51 而非老的 BL51。

## 4. 实例项目：为什么这个构建"不平凡"

拿一个 hello-world 来讲命令行编译是浪费读者时间，本仓库是真实项目：STC8H8K64U（64KB Flash / 8KB xRAM）上的串口 IAP 方案——上电先跑 BOOTLOADER（收上位机指令烧固件），再跳 USER_APP。它的构建特殊性在于 **APP 不能从 0 地址开始放**：必须整体挪到 BL 之后的区域，且中断向量表要重定向。分区定义全部集中在 `common/common.h`：

| 区域 | 地址范围 | 大小 | 宏 |
|------|---------|------|-----|
| BOOTLOADER（中断向量表 + IAP 逻辑） | `0x0000 – 0x39FF` | 14.5KB | `LDR_SIZE = 0x3A00` |
| factory meta | `0x3A00 – 0x3BFF` | 512B | `FACTORY_META_SIZE = 0x200` |
| USER_APP（`INTVECTOR` 重定向于此） | `0x3C00 – 0xFFFF` | 49KB | `IAP_ADDR_APP_START = 0x3C00` |

```c
#define STC_RAM_SIZE 0x2000    // 8KB xdata
#define STC_ROM_SIZE 0x10000   // 64KB flash
#define LDR_SIZE 0x3A00        // bootloader 空间 14.5KB
#define FACTORY_META_SIZE 0x200  // 工厂元数据 512B
#define IAP_ADDR_APP_START (LDR_SIZE + FACTORY_META_SIZE)  // 0x3C00
```

**这份头文件是构建脚本的唯一数据源**：`app/make.sh` 用 `grep` 从这里抽取宏值，动态算出 `INTVECTOR` 和 `CLASSES` 传给 make。改一处分区，构建全链路自动跟随——这就是第 1 节说的"参数化构建"落地后的样子。

## 5. Makefile 逐段精讲（以 app/Makefile 为例）

完整文件在仓库 `app/Makefile`，这里按逻辑块过。

### 5.1 工具链路径与变量

```makefile
C51_DIR=/D/mdk/C51                # git-bash 风格路径（D:\mdk\C51）
AS=${C51_DIR}/Bin/A51.EXE
CC=${C51_DIR}/Bin/C51.EXE
LINK=${C51_DIR}/Bin/LX51.EXE
HEX=${C51_DIR}/Bin/OHX51.EXE
MKDIR="C:/Program Files/Git/usr/bin/mkdir.exe"   # 见下方"为什么写绝对路径"
DEBUG ?= 0                         # ?= 允许命令行覆盖：make DEBUG=1
INTVECTOR ?= 0x1000                # 中断向量基址（实际由 make.sh 传入 0x3C00）
CLASSES ?=                         # 代码段定位范围（实际由 make.sh 传入）
```

* **`C51_DIR=/D/mdk/C51`**：make 在 bash 里执行命令，所以用 git-bash 的盘符挂载写法 `/d/...`。Keil 是 Windows 程序，两种写法它都认（make 调 bash，bash 启动 exe，路径由 MSYS 运行时转换）。
* **`MKDIR` 写绝对路径**是防坑设计：git-bash 继承 Windows PATH，如果系统里装过 GnuWin32、UnxUtils、Strawberry Perl 之类第三方 Unix 工具集，或 make 从 cmd/PowerShell 启动，裸命令 `mkdir` 可能解析到别的实现，`mkdir -p` 的行为便不可控。写死 Git 自带的 `mkdir.exe` 保证语义正确——也可以改为 `export PATH="/c/Program Files/Git/usr/bin:$PATH"` 把 Git 的 usr/bin 提到最前。
* **`?= 赋默认值 + 命令行覆盖**：make 命令行 `make INTVECTOR=0x3C00 CLASSES="..."` 的优先级高于 Makefile 内赋值——这是 make.sh 动态传参的通道。

### 5.2 头文件搜索路径与宏定义

```makefile
LIBHB_DIR=../libhb
INC_DIR=${LIBHB_DIR};${LIBHB_DIR}/libemb;${LIBHB_DIR}/libstc;${LIBHB_DIR}/libhbcheck;src;../common
DEFINES=EMB_ENABLE_CUSTOM_TIME    # 启用自实现 time 接口（详见第 7 节）
ifeq ($(DEBUG), 1)
DEFINES+=,DEBUG
endif

CFLAGS=SYMBOLS CODE DEBUG OBJECTEXTEND OMF2 OPTIMIZE(9,SPEED) BROWSE \
        INCDIR(${INC_DIR}) DEFINE(${DEFINES}) SMALL ROM (LARGE) INTVECTOR(${INTVECTOR})
```

* **`INCDIR` 用分号分隔**（C51 约定，不是冒号/空格）；
* **`DEFINE` 逗号分隔**，所以追加 `DEBUG` 时是 `DEFINES+=,DEBUG`——注意那个逗号；
* **`OMF2`**：生成扩展 OMF 目标格式，LX51 的 `CLASSES` 定位需要它；
* **`INTVECTOR(0x3C00)`**：IAP 项目的灵魂参数。告诉编译器"中断向量表不放在默认的 0x0003/0x000B/...，而是放到 0x3C03/0x3C0B/..."——APP 的中断服务函数入口才会落在 APP 区。Makefile 里的 `0x1000` 只是占位默认值，真实值由 make.sh 算好从命令行传入；
* `SMALL`（小内存模型）、`ROM (LARGE)`（允许 64KB 范围调用）、`OPTIMIZE(9,SPEED)`（最高级速度优化）。

### 5.3 源文件清单与 vpath 多目录映射

```makefile
C_SOURCES= \
${LIBHB_DIR}/libemb/emb_bitrev.c \
${LIBHB_DIR}/libhbcheck/hb_check.c \
../common/common.c \
../common/protocol.c \
../common/bsp/spi.c \
../common/bsp/norflash.c \
src/main.c \
src/uart.c \
src/timer.c \
src/ota.c

# 所有 .obj 统一平铺到 output/ 目录，用"去掉路径的文件名"命名
OBJECTS = $(addprefix $(BUILD_DIR)/,$(notdir $(C_SOURCES:.c=.obj)))
# vpath 告诉 make：遇到找不到的 .c，按这些目录去找
vpath %.c $(sort $(dir $(C_SOURCES)))
```

这是本 Makefile 最巧的一段。设计目标：**源文件分散在 4 个目录，但中间产物统一放 `output/` 且文件名不冲突**：

* `$(notdir ...)` 去掉路径只留文件名 → `output/common.obj` 而不是 `output/../common/common.obj`；
* 但模式规则 `%.obj: %.c` 匹配到 `common.obj` 时，make 不知道 `common.c` 在哪 → `vpath %.c ...` 按目录列表搜索（`$(sort $(dir ...))` 去重排序）；
* **代价**：不同目录的同名 .c 会互相覆盖（本项目保证不重名；你的项目若有同名文件，把 notdir 方案改成按目录分组输出即可）。

### 5.4 编译规则：处理 C51 特殊退出码

```makefile
$(BUILD_DIR)/%.obj: %.c | Makefile gen_gpio_h
	@echo "compiling $<..."
	@set +e; \
	msg=`${CC} $< "${CFLAGS}" "PRINT(${BUILD_DIR}/$(basename $(notdir $@)).lst)" "OBJECT($@)"`; \
	e=$$?; \
	if [ $$e -eq 0 ]; then \
		:; \
	elif [ $$e -eq 1 ]; then \
		echo "Compile success but with warnings, here is the message:"; \
		printf "%s\n" "$${msg}"; \
	else \
		echo "Compile failed, here is the message:"; \
		printf "%s\n" "$${msg}"; \
		exit 1; \
	fi; \
	set -e
```

逐点解释：

* **`| Makefile gen_gpio_h`** 是 order-only prerequisite（管道符语法）：Makefile 变化或代码生成器未跑过时**先执行** `gen_gpio_h`，但不因其时间戳新而连带重编所有 .obj。`gen_gpio_h` 调 TCC 运行 `c51io.c`，从 `sys.h` 生成 `gpio.h`（见 5.6）；
* **`set +e` → 取 `$$?` → 三档分支 → `set -e`**：C51 返回 1 表示"有警告但成功"，make 默认行为会把警告当失败。这段壳把退出码 0/1/≥2 分开处理，并用反引号捕获编译器输出、按需打印；
* **`$$?`、`$${msg}`**：Makefile 里 `$` 要写成 `$$` 才能传给 shell；
* `PRINT(...lst)` 生成列表文件、`OBJECT($@)` 指定 obj 输出路径。

`.asm` 的规则完全同理，换成 `A51.EXE` 和 `ASFLAGS`。

### 5.5 链接规则：空格转逗号 + 容量日志

```makefile
LDFALGS=REMOVEUNUSED,CLASSES(${CLASSES})

$(BUILD_DIR)/$(TARGET): $(OBJECTS)
	@echo "linking..."
	@objs="$(OBJECTS)"; \
	objs=$$(echo $${objs} | sed 's/ /,/g'); \
	set +e; \
	msg=`${LINK} $${objs} TO ${BUILD_DIR}/${TARGET}.ABS "${LDFALGS}" "PRINT(${BUILD_DIR}/${TARGET}.map)"`; \
	e=$$?; \
	if [ $$e -eq 0 ]; then \
		echo "Link success"; \
		log=`echo "$${msg}" | grep "Program Size"`; \
		echo "$${log}"; \
		echo "$${log}" >> buildLog.txt; \
	...
```

* **`sed 's/ /,/g'`**：`$(OBJECTS)` 是空格分隔列表，LX51 要逗号——一行 sed 完成；
* **`grep "Program Size"`**：LX51 输出 `Program Size: data=114.4 xdata=2773 const=2881 code=11019`，追加进 `buildLog.txt`，供 make.sh 做容量检查（第 6 节）；
* **`REMOVEUNUSED`**：剔除未引用的函数/数据（类似 gc-sections），对 8051 紧张的 ROM 很重要；
* **`CLASSES(CODE (C:0x3C03-C:0xFFFF), CONST (...), ECODE (...), HCONST (...))`**：把所有代码/常量段限制在 APP 区间。`CLASSES` 参数内**本身含逗号**，传参时要整体加引号。

### 5.6 代码生成：gen_gpio_h

```makefile
TCC="../tcc-0.9.27-win64-bin/tcc/tcc.exe"
SYS_DIR="./src/sys"
C51IOSH="${LIBHB_DIR}/libstc/c51io/c51io.sh"

gen_gpio_h:
	@(TCC=${TCC} LIBHB_DIR="${LIBHB_DIR}" SYS_DIR="${SYS_DIR}" \
	   DEFINES="${C51IOSH_DEFINES}" ${C51IOSH})
```

`c51io.sh` 内部一行核心：

```bash
$TCC -I"$SYS_DIR" -I"$LIBHB_DIR" -DVSCODE ${NEW_DEFINES} -run c51io.c > gpio.h
```

即用 TCC **即时编译并运行** `c51io.c`（一个跑在 PC 上的"编译期程序"），读取 `sys.h` 里 X-macro 风格的引脚配置表，生成适配 C51 的 `gpio.h`——相当于项目自带的迷你代码生成器，也是构建依赖里为什么会出现一个 C 编译器的原因。

### 5.7 HEX 生成与 clean

```makefile
$(BUILD_DIR)/$(TARGET).hex: $(BUILD_DIR)/$(TARGET)
	@${HEX} ${BUILD_DIR}/${TARGET}.ABS "HEXFILE(${BUILD_DIR}/${TARGET}.hex)" > /dev/null

prepare:
	@$(MKDIR) -p $(BUILD_DIR)

clean:
	@rm -f $(BUILD_DIR)/*.obj ...

.PHONY: all clean prepare gen_gpio_h
```

`all: prepare $(BUILD_DIR)/$(TARGET).hex` 作默认目标，依赖链自动完成：编译所有 .c → 链接 .ABS → 转 .hex。这就是 `make` 一条命令的全过程。

### 5.8 bootloader/Makefile 的差异

bootloader 是"从 0 地址正常链接"的普通程序，与 app 版只有三处不同：

1. **无 `INTVECTOR/CLASSES`**——中断向量表就在默认位置，`CFLAGS` 不含这两个参数；
2. **多了 `src/isr.asm`**——中断重定向跳转表（见 6.3），用 A51 编译；
3. **`ASM_SOURCES` 非空**，走 `.asm` 模式规则。

## 6. make.sh：用 shell 编排"编译之外"的一切

Makefile 解决"怎么编译"，`make.sh` 解决"编译用什么参数、编完怎么校验"。

### 6.1 根 make.sh

```bash
#!/bin/bash
set -e
cd $(dirname "${BASH_SOURCE[0]}")

# libhb 已内置仓库；默认跳过从上游同步
./app/make.sh          # ① 编译 USER_APP
./bootloader/make.sh   # ② 编译 BOOTLOADER
```

### 6.2 app/make.sh：分区参数的自动计算

核心流程（有删节）：

```bash
# 1. 用 grep 从 common.h 抽取分区宏（-oP 是 GNU grep 的 PCRE 模式，\K 丢弃前缀）
LDR_SIZE=$(grep -oP '#define LDR_SIZE \K[0x0-9A-F]+' ${COMMON_H})           # 0x3A00
FACTORY_META_SIZE=$(grep -oP '#define FACTORY_META_SIZE \K[0x0-9A-F]+' ...) # 0x200
IAP_ADDR_APP_START=$((LDR_SIZE + FACTORY_META_SIZE))                        # bash 算术：0x3C00

# 2. 生成 CLASSES 参数：代码段起点比 APP 起点多 3 字节
#    （0 地址放一条 LJMP 跳到 STARTUP.A51，3 字节）
EPROM_START=$(printf "0x%04X" $((IAP_ADDR_APP_START + 3)))                  # 0x3C03
CLASSES="CODE (C:${EPROM_START}-C:0xFFFF), CONST (...), ECODE (...), HCONST (...)"

# 3. 注入构建时间戳（C 源码形式的版本信息）
utc_timestamp=$(date +%s)
echo "#define APP_BUILD_TIME ${utc_timestamp}UL" > src/sys/build_time.h

# 4. 调 make，参数通过命令行传入（覆盖 Makefile 里的 ?= 默认值）
rm -rf ./output || true
time make DEBUG=1 INTVECTOR=${IAP_ADDR_APP_START} CLASSES="${CLASSES}" -j

# 5. 容量检查：从 buildLog.txt 取最后一行 "Program Size"，awk 抠出 const/code
log=`tail -n 1 buildLog.txt`
const=`echo "${log}" | awk '{print $5}' | awk -F '=' '{print $2}'`
code=`echo "${log}" | awk '{print $6}' | awk -F '=' '{print $2}'`
romsize=$((const+code))
if [ $romsize -gt $APP_MAX_SIZE_10 ]; then
    echo "Error: app size $romsize exceeds APP_MAX_SIZE $APP_MAX_SIZE_10" >&2
    exit 1
fi

# 6. HEX → bin + 元数据（供 Bootloader IAP 烧写）
${HEX2METABIN} -i APP.hex -l 0x3A00 -m 0x200 -f 0x00 \
    -t ${BUILD_TIME_HEX} -v ${APP_VERSION_HEX} -M meta.bin -b app.bin
```

几个值得学的技巧：

* **`grep -oP 'pattern \K match'`**：`\K` 让输出只保留匹配的后半段，一步完成"定位宏 + 抽值"；
* **`$((0x3A00 + 0x200))`**：bash 算术扩展原生支持十六进制；
* **`printf "%04XH"` / `printf "0x%04X"`**：在 `0x3800`、`3800H`（A51 语法）、十进制之间来回切换，适配不同工具的输入格式；
* **容量检查闭环**：链接器输出的 `Program Size` 一行 → buildLog.txt → awk 解析 → 与上限比对，超限 `exit 1`。**链接器输出即数据源**，不需要额外工具读 ELF。

### 6.3 bootloader/make.sh：sed 修改汇编源

bootloader 在 0 地址的中断入口写 `LJMP` 跳到 APP 区（`isr.asm`）：

```asm
IAP_ADDR_APP_START EQU 3A00H     ; ← 由 make.sh 用 sed 动态写入

MAPISR MACRO ADDR
CSEG AT ADDR                     ; 定位到原中断入口（0003H、000BH...）
LJMP IAP_ADDR_APP_START + $      ; 跳到 APP 区对应偏移
ENDM

MAPISR  0003H   ; INT0
MAPISR  000BH   ; TIMER0
...
```

make.sh 的职责是在分区变化后自动更新这个值：

```bash
IAP_ADDR_APP_START_HEX=$(printf "%04XH" ${IAP_ADDR_APP_START})    # 0x3A00 → 3A00H（A51 格式）
sed -i "s/IAP_ADDR_APP_START EQU .*/IAP_ADDR_APP_START EQU ${IAP_ADDR_APP_START_HEX}/" src/isr.asm
```

之后还有**双重容量校验**：除了 `Program Size` 检查（同 app），还用 `get_max_addr_from_hex.sh` 解析生成的 HEX 文件，确认最大地址确实没超过 `LDR_SIZE`（0x3A00）——防止链接器报告的体积与实际 HEX 布局不一致。

### 6.4 整体构建流水线

```mermaid
flowchart TD
    A["./make.sh 一键入口"] --> B["app/make.sh"]
    A --> C["bootloader/make.sh"]
    B --> B1["grep common.h → 分区参数"]
    B1 --> B2["生成 build_time.h"]
    B2 --> B3["make INTVECTOR=0x3C00 CLASSES=..."]
    B3 --> B4["gen_gpio_h<br/>TCC 运行 c51io.c → gpio.h"]
    B4 --> B5["C51.EXE ×N 逐个编译 → output/*.obj"]
    B5 --> B6["LX51.EXE 链接定位 0x3C03-0xFFFF"]
    B6 --> B7["OHX51.EXE → APP.hex"]
    B7 --> B8["容量检查（buildLog + awk）"]
    B8 --> B9["hex2metabin → app.bin + meta.bin"]
    C --> C1["sed 更新 isr.asm"]
    C1 --> C2["A51 编译 isr.asm + C51 编译其余 → 链接"]
    C2 --> C3["容量检查 + HEX 最大地址校验"]
    C3 --> C4["BOOTLOADER.hex"]
```

## 7. 依赖库的 C51 适配：把分叉面降到零

仓库的 `libhb` 是一套自研嵌入式基础库，分三块：`libemb`（位反转、time、ringbuf、编译环境适配）、`libstc`（STC8H 外设驱动 + `c51io` 代码生成器）、`libhbcheck`（CRC 校验）。

这里有一个值得单独讲的设计：**C51 没有 `<time.h>`**。库的适配做法不是给 C51 打补丁，而是让项目在 Makefile 里传 `DEFINE(EMB_ENABLE_CUSTOM_TIME)`，嵌入 `emb_config.h` 内部的 `#ifdef` 分支，让 C51 走自实现的 time 接口（`emb_time_t` / `emb_localtime` 等）。好处：库的上游主干不需要为 C51 单独维护补丁，**C51 适配完全收敛在消费方工程的 Makefile 里**，与上游的分叉面为零。

另有两条库的演化记录，顺手分享：频率相关的 `T1MS` 宏改成了函数式宏 `T1MS(fosc)` 以支持多晶振（换晶振只改 `MAIN_Fosc`）；标准库同名标识符加了 `emb_` 前缀避免冲突（`time_t → emb_time_t` 等）。

## 8. 实操：从零跑通

1. 安装 Git for Windows（bash 和整套 GNU 工具都有了），并按第 2 节把 make 放进 `usr/bin`；
2. 安装 Keil C51（路径与 Makefile 默认不同就改 `C51_DIR` 变量），并按第 2 节下载 TCC、把 Makefile 的 `TCC` 变量指过去；
3. clone 仓库到不含中文和空格的路径。

打开 Git Bash：

```bash
cd /path/to/stc_isp_demo
./make.sh
```

实测输出（节选）：

```
$ ./make.sh
IAP_ADDR_APP_START=15360, 3C00H          # 从 common.h 算出的 APP 起始地址
STC_RAM_SIZE=0x2000, 8192
STC_ROM_SIZE=0x10000, 65536
BUILD_TIME=1790581308, 0x6ABA1A0C        # 注入的构建时间戳
APP_VERSION=1.0.20, 0x01000014
EPROM_START=0x3C03
CLASSES=CODE (C:0x3C03-C:0xFFFF), CONST (C:0x3C03-C:0xFFFF), ...
compiling ../libhb/libemb/emb_bitrev.c...
compiling ../common/bsp/spi.c...
compiling src/main.c...
...（共 10 个 .c）
linking...
Link success
Program Size: data=114.4 xdata=2773 const=2881 code=11019
generating hex file...
hex file generated, output is ./output/APP.hex

real    0m3.591s                           # APP 全量构建约 3~4 秒
ROM size: 13900/50176, 13.57KB/49KB, 27.70% Full
                                                          # ↓ 自动接续构建 BOOTLOADER
compiling src/isr.asm...
compiling ../libhb/libstc/stc8h.c...
...
Link success
Program Size: data=108.4 xdata=1449 const=3422 code=10638
hex file generated, output is ./output/BOOTLOADER.hex

real    0m3.446s
ROM size: 14060/14848, 13.73KB/14.50KB, 94.69% Full
```

产物：

| 文件 | 说明 |
|---|---|
| `bootloader/output/BOOTLOADER.hex` | Bootloader 固件，首次用 STC 官方 stc-isp/AiCube 经串口烧录 |
| `app/output/APP.hex` | 应用固件（Intel HEX，含 0x3C00 偏移布局） |
| `app/output/app.bin` | 转换后的二进制（供 Bootloader IAP 烧写；`hex2metabin` 已把 0 地址的 LJMP 挪到 0x3C00 并整体前移） |
| `app/output/meta.bin` | 16 字节固件元数据（size/crc/timestamp/version，大端） |

常用变体：

```bash
cd app
make                                    # 全量
make DEBUG=1                            # 带调试符号
make INTVECTOR=0x3C00 CLASSES="CODE (C:0x3C03-C:0xFFFF)"   # 手动指定分区
make clean                              # 清理 output/
touch src/main.c && make                # 增量：单文件重编 + 重链接
```

## 9. git-bash + Windows 工具链的坑与经验

**路径风格**：

* 给 **bash 用的路径**用 `/d/mdk/C51`（盘符挂载式）或 `C:/Program Files/...`（正斜杠式），两者都有效；
* 传给 **Windows exe 的参数**（如 `OBJECT(output/main.obj)`）用正斜杠即可，Keil 认识，输出里它自己会显示成反斜杠；
* 含空格的路径必须加引号；避免中文/空格的项目根路径，**不要**把 `C:\` 反斜杠写进 Makefile（`\` 在 make 和 bash 里都是转义符）。

**PATH 污染**：git-bash 继承 Windows PATH，`find`、`sort`、`link` 等可能与 `System32` 同名命令冲突（`find` 的参数完全不同）；`mkdir.exe` Windows 本身不提供，但第三方工具集可能提供同名不同版本。三种对策（本项目用第 1 种）：关键命令写绝对路径；脚本开头 `export PATH="/usr/bin:$PATH"`；装 Git 时选 "Use Git and optional Unix tools from the Command Prompt"。

**`make: command not found`**：第一嫌疑人应该是"根本没装 make"——Git for Windows 不自带它（见第 2 节，这是本方案最容易踩的环境坑）。确认装过之后若 VS Code 集成终端、cmd 里仍找不到，再补 `export PATH="/c/Program Files/Git/usr/bin:$PATH"`。

**进程替换 `>(...)` 的兼容性**：`| tee >(cat >&1) >> buildLog.txt`（同时打印 + 追加日志）在部分受限 shell 下会报 `/dev/fd/63: No such file or directory`。改成语义等价的 `| tee -a buildLog.txt` 即可。

**C51 输出里的干扰**：`WARNING C317: attempt to redefine macro 'T1MS'` 这类宏重复定义警告无害（退出码 1，构建继续）；编译器 banner 每次都打印，用反引号捕获输出、只在警告/错误时展示，保持日志干净。

**中文与编码**：Keil 工具链输出为 GBK/英文，源码注释保持 UTF-8 可正常编译；但**不要**在 Makefile 变量/路径里用中文。

## 10. 迁移到你自己的 C51 项目

最小改动清单：

1. **改 `C51_DIR`**（及 `TCC`）指向你的安装路径；
2. **替换 `C_SOURCES/ASM_SOURCES`** 为你的源文件列表（不同目录不能有同名文件，否则把 notdir 方案改成按目录分组输出）；
3. **普通应用**（无 IAP/分区）直接删掉 `INTVECTOR/CLASSES` 相关内容——`bootloader/Makefile` 就是现成模板；
4. **保留退出码处理壳**（`set +e ... $$? ... set -e`），否则 C51 的 warning 会被误判为失败；
5. 需要烧录集成的话，Makefile 里追加调用 stc-isp 命令行（`stc-isp.exe` 支持 CLI 参数下载）即可实现 `make flash`。

## Reference

* [captainwong/stc_isp_demo](https://github.com/captainwong/stc_isp_demo) — 实例项目仓库（Makefile / make.sh / isr.asm 全文）
* [TinyCC](https://github.com/TinyCC/tinycc) — TCC 编译器（构建期运行 c51io 代码生成器，需手动下载）
* [C51 考古现场：STC8H 上的 OTA 技术验证](https://wangyapeng.me/2026/12/03/c51-stc8h-iap-ota-archaeology/) — 这个仓库本身的故事
* Keil C51 / LX51 用户手册 — `KEY(value)` 参数体系与退出码定义
* GNU Make 手册 — order-only prerequisite、`?=`、vpath
