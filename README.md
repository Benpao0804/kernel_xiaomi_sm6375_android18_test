# kernel_xiaomi_sm6375 — veux Android 18 (Kernel 6.1.157 spoof)

Redmi Note 11E Pro / Redmi Note 11 Pro 5G / POCO X4 Pro 5G（`veux` / `peux`，SM6375）的 5.4.302 内核，
基于 [Nebula](https://github.com/frost-testzone/kernel_xiaomi_sm6375) `ksu` 分支，
回移了 Android 18（Android 17 QPR3 / DEV）bpfloader 所需的内核补丁，并对 UTS 版本号做了伪装。

> **注意**：版本号 `6.1.157-android18-veux` 是**伪装**，真实内核仍是 Linux 5.4.302。
> `LINUX_VERSION_CODE` 保持 5.4.302 不变，不会触发内核源码中 5.x/6.x 的条件编译路径。

---

## 特性

| 特性 | 说明 |
|---|---|
| Nebula 5.4.302 基线 | 含 LineageOS / CAF 合并、display、PASR 等修复 |
| **Android 18 BPF 支持** | 回移上游 `b44123b`（`bpf_{get,set}_retval`）与 `eb166e522c77`（`bpf_get_[ns_]current_pid_tgid` 全程序类型可用） |
| UAPI helper 编号对齐 | 补齐 `__BPF_FUNC_MAPPER` 156–187，保证 `get_retval = 186`、`set_retval = 187` 与上游/Android 18 用户态一致 |
| UTS 版本伪装 | `init_uts_ns.name.release` 与 `linux_banner` 输出 `6.1.157-android18-veux` |
| KernelSU | [backslashxx/KernelSU](https://github.com/backslashxx/KernelSU)（非 GKI），默认开启 `KSU_TAMPER_SYSCALL_TABLE` |
| BPF 5.15 ringbuf | 基线已含 ringbuf map type / `bpf_ringbuf_output` 等回移 |
| LTO | 默认关闭（`CONFIG_LTO_CLANG=n`），低内存机器可编译 |
| 链接修正 | 构建时 `LDFLAGS_vmlinux=` 跳过 Cortex-A53 erratum 843419 扫描（SM6375 为 A78+A55，不受影响） |

---

## 目录结构

```
arch/arm64/configs/veux_defconfig   默认配置（LTO 关闭）
include/uapi/linux/bpf.h            BPF helper 枚举补齐 156–187
kernel/bpf/cgroup.c                 bpf_get_retval / bpf_set_retval 实现 + 5 个 cgroup hook 接入
kernel/bpf/helpers.c                pid_tgid 类 helper 提升到 bpf_base_func_proto
init/version.c                      UTS release / linux_banner 伪装
localversion                        -android18-veux
```

---

## 编译

依赖：clang 22（LLVM），aarch64-linux-gnu 交叉 binutils 可选。

```bash
export CL=/path/to/clang/bin
export PATH=$CL:$PATH

make -j$(nproc) O=out ARCH=arm64 \
  CC=$CL/clang CLANG_TRIPLE=aarch64-linux-gnu- CROSS_COMPILE=aarch64-linux-gnu- \
  LD=$CL/ld.lld AR=$CL/llvm-ar NM=$CL/llvm-nm \
  OBJCOPY=$CL/llvm-objcopy OBJDUMP=$CL/llvm-objdump STRIP=$CL/llvm-strip \
  LLVM_IAS=1 veux_defconfig

make -j$(nproc) O=out ARCH=arm64 \
  CC=$CL/clang CLANG_TRIPLE=aarch64-linux-gnu- CROSS_COMPILE=aarch64-linux-gnu- \
  LD=$CL/ld.lld AR=$CL/llvm-ar NM=$CL/llvm-nm \
  OBJCOPY=$CL/llvm-objcopy OBJDUMP=$CL/llvm-objdump STRIP=$CL/llvm-strip \
  LLVM_IAS=1 LDFLAGS_vmlinux= Image dtbs
```

产物：`out/arch/arm64/boot/Image`、`out/arch/arm64/boot/dts/**/*.dtb`

> `LDFLAGS_vmlinux=` 不可省略：否则 lld 的 A53 erratum 扫描会因 KSU 引入的 PLT 报
> `Unexpected GOT/PLT entries detected!` 导致链接失败。

---

## 打包与刷入

推荐 AnyKernel3 框架（boot + vendor_boot + 擦除 dtbo）：

```
boot.img          Image（本内核）
vendor_boot.img   原厂/基线 dtb + cmdline
dtbo.img          擦除（Nebula 方案）
```

刷机：

```bash
fastboot flash boot boot.img
fastboot flash vendor_boot vendor_boot.img
fastboot flash dtbo dtbo.img      # 或 fastboot erase dtbo
fastboot reboot
```

---

## Android 18 BPF 回移细节

Android 18 要求内核 ≥ 6.1，老内核伪装版本号后会卡在 bpfloader：

```
Program 条件未满足
```

原因是 Android 18 的 cgroup BPF 程序使用了 5.4 没有的两个 helper 族：

1. `bpf_get_retval()` / `bpf_set_retval()`（上游 `b44123b`，helper 186/187）
2. `bpf_get_current_pid_tgid()` / `bpf_get_ns_current_pid_tgid()` 在非 tracing 程序里可用
   （上游 `eb166e522c77`）

本仓库对应实现：

- `kernel/bpf/cgroup.c`
  - `DEFINE_PER_CPU(int, bpf_cg_retval)` 保存 syscall 返回值
  - `bpf_get_retval` / `bpf_set_retval` + `cgroup_base_func_proto()` 放行
  - 在 `skb` / `sk` / `sock_addr` / `sock_ops` / `device` 五个 cgroup hook 前后
    `bpf_cg_retval_reset()` / `bpf_cg_retval_take()`
- `kernel/bpf/helpers.c`
  - 两个 pid_tgid helper 加入 `bpf_base_func_proto()`
- `include/uapi/linux/bpf.h`
  - 枚举补齐 156–187（占位，未实现的 helper 返回 `NULL`）

### 已知限制

- 156–185 的 helper（`task_storage_*`、`timer_*`、`loop`、`snprintf`、`sys_bpf` 等）
  仅为**枚举占位**，未实现；若用户态调用会得到 `unknown func`，需按需补齐。
- `get/set_retval` 使用 per-CPU 存储（5.4 缺少上游 `bpf_cg_run_ctx` 基础设施），
  语义与上游基本一致，嵌套 cgroup 程序场景下不如上游严谨。

---

## 免责声明 / Disclaimer

本内核源码未经测试，不确定是否能开机 Android 18。如果您使用，则代表您已经知悉这一点，本人不负责任。

This kernel source has not been tested, and there is no guarantee that it will boot Android 18. By using it, you acknowledge that you are aware of this, and the author accepts no responsibility for any consequences.

---

## 致谢

- [frost-testzone/kernel_xiaomi_sm6375](https://github.com/frost-testzone/kernel_xiaomi_sm6375) — Nebula 内核基线
- [backslashxx/KernelSU](https://github.com/backslashxx/KernelSU) — 非 GKI KernelSU
- Linux kernel upstream — `b44123b`、`eb166e522c77`

## 许可

本项目跟随 Linux 内核许可：**GPL-2.0-only**（见 `COPYING`）。
KernelSU 部分为 GPL-2.0，Nebula 基线里的厂商代码遵循其原始许可。
