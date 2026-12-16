# OnePlus 8 (IN2010 / ColorOS 13.1) Droidspaces 内核 v2 —— 使用与重编译说明

> 本文档同时面向人和自动化 Agent。任何命令均可在 Windows Git Bash / PowerShell 中执行。
> 发布日期：2026-12-16　设备验证：OnePlus 8 国行 IN2010，ColorOS 13.1.0.190(CN01)，slot b，Magisk root。

---

## 0. 一句话概览

使用 `weak-sudo/NonGKI_Kernel_Build` 工作流，云端编译出 **4.19.325~RealKing//v18.2-Artful** 内核，打开 Droidspaces 官方 Requirements 清单中本机缺失的内核选项（命名空间 / cgroup / devtmpfs / nftables / IPv6 NAT / macvlan 等）。
实测 `Droidspaces 7.5.0 → 设置 → 要求 → 检查要求` 结果：**All required features found! (exit code 0)**。唯一未过的是可选项 `Memory limit support`（未启用 CONFIG_MEMCG，仅影响容器 `--memory` 限制）。

- 代码仓库（Fork）：https://github.com/cool52095/NonGKI_Kernel_Build （分支 `old-v1`，对应提交 `9b08460`）
- 编译运行记录：https://github.com/cool52095/NonGKI_Kernel_Build/actions/runs/49727585153
- 原始项目：https://github.com/weak-sudo/NonGKI_Kernel_Build

---

## 1. Release 附件清单（sha256）

| 附件文件名 | 说明 | 大小 | sha256 |
|---|---|---|---|
| `OnePlus8_IN2010_ColorOS13.1_droidspaces_v2_boot.img` | **v2 可启动 boot 镜像**（原版 dtb + 原版 ramdisk + v2 内核 Image）——这就是刷进手机的文件 | 100,663,296 | `c765f2ce58113ab368b020a59bcfeaf744870a1a1afd1635814603a40c533a00` |
| `OnePlus8_IN2010_vbmeta_verification_disabled.img` | vbmeta（仅把 flags 字节 0x00→0x03，禁用校验；与 boot 配套刷入） | 65,536 | `05e0a3e388418a7f956c8d1b6e895a423d63a7970a22c604a58a97d2d4e77d73` |
| `OnePlus8_Droidspaces_v2_AnyKernel3.zip` | v2 编译原始产物（外层解压后的内层 AK3 包，Image.gz + dtb + dtbo.img + tools）。⚠️ 见 §6 注意事项，不要直接拿去刷 | 21,185,375 | `301abe701167e82689ed531dfcfef9a66ce7a533d0d8da58f426bff21074dcaf` |
| `OnePlus8_Droidspaces_v2_kernel_Image` | v2 内核原始 Image（未压缩，47,783,952 字节，magic `ARMd`），供自行重打包 | 47,783,952 | `2f7a7562141f9459186acc60b9b2613dcbd701a7e05bc2a818e0dad1353c1a33` |
| `OnePlus8_IN2010_ColorOS13.1_stock_boot_b.img` | **原厂 boot_b 备份**（回滚用） | 100,663,296 | `8806acbaa65f16c0b7b55e21799a67f7ed6f4dd6435e070cdad948eac54e2dd6` |
| `OnePlus8_IN2010_stock_dtbo_b.img` | 原厂 dtbo_b 备份（回滚用） | 25,165,824 | `b80d64ff92b4e80c0efccdfcb0f46515d5b05a6f6b848bf71189d02cba3f34e0` |
| `OnePlus8_IN2010_stock_vbmeta_b.img` | 原厂 vbmeta_b 备份（回滚用） | 65,536 | `0eb85a191cc693fe9bab3127036f5cbbd16b16d77e1edda96db4a9c239143f67` |
| `requirements_check_result.png` | Droidspaces 检查要求实测截图 | 163,790 | `11fc58e7101344ebd6b4f3f256b9e996a8cf254845b877f1524c762e1e3dda59` |
| `Droidspaces_v2_使用与重编译说明.md` | 本文档 | — | — |

当前设备已刷状态（分区 sha256 与上表对应）：
`boot_b` = `c765f2ce…`（v2 boot）　`vbmeta_b` = `05e0a3e3…`（禁用校验）　`dtbo_b` = `b80d64ff…`（原厂未动）

---

## 2. 刷入方法（快刷）

前置：bootloader 已解锁；电脑有 platform-tools（adb/fastboot）；已备份数据（刷 boot 不动 userdata，但刷机有风险）。

```bash
# 1) 手机开机状态 → 进入 fastboot
adb devices                       # 应看到设备号（本机为 be2c2276）
adb reboot bootloader
# 或关机后按住 音量上+音量下+电源 10-30 秒，出现 FASTBOOT 界面松手

# 2) 确认连接与槽位（本机当前为 b）
fastboot devices
fastboot getvar current-slot      # 应为 b

# 3) 刷入（以下两个文件来自本 Release）
fastboot flash boot    OnePlus8_IN2010_ColorOS13.1_droidspaces_v2_boot.img
fastboot flash vbmeta  OnePlus8_IN2010_vbmeta_verification_disabled.img
# dtbo 不要动（保持原厂）

fastboot reboot
```

- 首次开机可能较慢（实测偶尔 1 分钟以上才出现 adb），耐心等；期间 PC 可能看到 USB 为 `18D1:4EE8 / MIDI` 等异常枚举，**不要慌、不要拔线刷机**，等系统出桌面。
- 只想临时测试不落盘：`fastboot boot OnePlus8_IN2010_ColorOS13.1_droidspaces_v2_boot.img`（本机 OnePlus 8 支持，实测通过）。临时启动不修改任何分区；重启即回原分区。
- fastboot 下分区名：`boot` 当前槽自动映射 `boot_b`，`vbmeta`→`vbmeta_b`。若当前槽为 a，请改用 `boot_a`/`vbmeta_a` 或先切槽。

### 进入 fastboot / 脱离 EDL 的按键（重要）
- **进 fastboot**：拔掉 USB，按住 **音量上 + 音量下 + 电源** 三键 10–30 秒，见到 OnePlus Logo / `Fastboot Mode` 后松手。
- 只按 **音量上 + 电源** 只会看到 Orange State 警告然后正常开机，不是 fastboot。
- 按住音量键插 USB 会进 EDL(9008)/CrashDump(900E)，不是 fastboot。
- 若 Windows 显示 `QUSB_BULK`（VID_05C6 PID_9008/900E）且 adb/fastboot 都不认：关机/长按电源无效时用上面三键组合复位。

---

## 3. 回滚原厂（一键恢复）

```bash
adb reboot bootloader
fastboot flash boot    OnePlus8_IN2010_ColorOS13.1_stock_boot_b.img
fastboot flash dtbo    OnePlus8_IN2010_stock_dtbo_b.img
fastboot flash vbmeta  OnePlus8_IN2010_stock_vbmeta_b.img
fastboot reboot
```
刷完正常开机，内核应回到 `4.19.157-perf+ ... Thu Jun 6 00:12:43 CST 2024`，数据不受影响。

---

## 4. 验证（刷完后）

```bash
# 桌面出现后
adb shell uname -a
# 期望含：4.19.325~RealKing//v18.2-Artful #1 SMP PREEMPT ... 2026
adb shell su -c "ls /proc/1/ns/"
# 期望看到：cgroup ipc mnt net pid pid_for_children user uts
adb shell su -c id
# 期望：uid=0(root) ... context=u:r:magisk:s0
```
Droidspaces App（v7.5.0）→ 设置 → 要求 → 检查要求，应显示：
`[✓] All required features found!`（仅有可选 `[✗] Memory limit support` 因 CONFIG_MEMCG 未开启）。
实测结果与截图见 Release 的 `requirements_check_result.png`。

Root 说明：本内核**不包含 KernelSU**（v2 构建中 CONFIG_KSU 未生效），Root 依赖原 ramdisk 里的 **Magisk**（AnyKernel 式重打包保留原 ramdisk；本次 boot 镜像即原版 ramdisk + Magisk 原样保留），实测 Magisk su 正常。

---

## 5. 重新编译（云端，约 10–20 分钟）

### 5.1 方式 A：网页手动触发（推荐）
1. 打开 https://github.com/cool52095/NonGKI_Kernel_Build → **Actions**。
2. 左侧选 workflow：`Build OnePlus 8 Droidspaces Kernel (Realking OOS13.1 LXC)`（文件 `.github/workflows/build_kernel_op8_oos13.1_a13_realking_droidspaces.yml`）。
3. 点 **Run workflow** → 分支选 `old-v1` → Run。
4. 等约 10–20 分钟完成（成功 run 示例：`49727585153`），在 run 页面底部 **Artifacts** 下载 `Kernel-instantnoodle-…-Anykernel3.zip`。
   - 注意：GitHub artifact 默认约 90 天后过期（该次 artifact 2027-03-16 过期）。

### 5.2 方式 B：API / 命令行触发
```bash
# 触发
curl -sS -X POST \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/cool52095/NonGKI_Kernel_Build/actions/workflows/build_kernel_op8_oos13.1_a13_realking_droidspaces.yml/dispatches \
  -d '{"ref":"old-v1"}'

# 查最新 run（run id / conclusion）
curl -sS -H "Authorization: Bearer $GITHUB_TOKEN" \
  "https://api.github.com/repos/cool52095/NonGKI_Kernel_Build/actions/workflows/build_kernel_op8_oos13.1_a13_realking_droidspaces.yml/runs?per_page=1"

# 下载 artifact 列表与 zip
curl -sS -H "Authorization: Bearer $GITHUB_TOKEN" \
  "https://api.github.com/repos/cool52095/NonGKI_Kernel_Build/actions/runs/<RUN_ID>/artifacts"
# 用 artifacts[].id 下载：.../actions/artifacts/<ARTIFACT_ID>/zip
```
产物是「外层 zip 套内层 AnyKernel3 zip」，解压外层得到 `instantnoodle-…-Anykernel3.zip`。
若要从产物得到可启动 boot：不能直接刷 AK3 zip（见 §6）；用 Release 中的 v2 boot 即可，或自行用原厂 boot 重打包（§7）。

### 5.3 workflow / profile 关键配置（提交 `9b08460`）
- Profile：`Profiles/instantnoodle_oos_realking.env`
  - `KERNEL_SOURCE=https://github.com/Rohail33/Realking_kernel_sm8250.git`，`KERNEL_BRANCH=op-staging`
  - `DEFCONFIG_NAME=vendor/kona-perf_defconfig`
  - `KERNELSU_SOURCE` 已改为官方 `tiann/KernelSU` 的 `kernel/setup.sh`（main 分支），`SUSFS_ENABLE=false`
  - `LXC_ENABLE=true`：仅作为 v2 最小化配置步骤的开关（v2 中该步骤已不再 clone 任何 LXC Kconfig）
  - `AK3_SOURCE=https://github.com/JackA1ltman/OP8_AnyKernel3.git`
- Workflow 关键步骤：
  - `Set KSU and SUSFS for DEFCONFIG`（保留；KSU 实际未编译生效，无妨）
  - `Setup LXC (Experiment)`（已改名实为 **Droidspaces v2 最小化配置**）：只对 defconfig 追加官方 MUST 缺项，保留 PSTORE/RAMOOPS，关闭 ANDROID_PARANOID_NETWORK；保留 `vmscan.c` 的 `DECLARE_RWSEM(shrinker_rwsem)` 声明（MEMCG=n 时不参与编译，无害）；保留 `fs/devpts/inode.c` 中 `ksu_handle_devpts` 注入清理（否则链接失败）。
  - 不再 clone `tomxi1997/lxc-docker-support-for-android`，不再写 `CONFIG_DOCKER=y`，不再打 `ds01/ds02/runcpatch.sh` 补丁。

---

## 6. 关键配置原则与踩过的坑（重编译/改配置前必读）

1. **不要引入 LXC Kconfig / CONFIG_DOCKER=y**
   v1 曾用 `tomxi1997/lxc-docker-support-for-android` Kconfig，`CONFIG_DOCKER` select 了 `MEMCG / RT_GROUP_SCHED / CGROUP_HUGETLB / IP_VS / CFQ_GROUP_IOSCHED / BLK_DEV_THROTTLING / NET_CLS_CGROUP / CHECKPOINT_RESTORE` 等大量 Droidspaces 不需要的子系统。Realking 源码在 `MEMCG=y` 时会编到一段**从未维护的 shrinker 细粒度锁移植代码**（编译还需手补 `shrinker_rwsem` 声明），刷入后**极早期 panic**（pstore 日志都来不及写），手机进入 CrashDump/EDL 模式。
2. **v2 只开官方 MUST 清单里本机真正缺的项**（对照手机 `/proc/config.gz`）：
   `SYSVIPC POSIX_MQUEUE PID_NS IPC_NS USER_NS CGROUP_DEVICE CGROUP_NET_PRIO CFS_BANDWIDTH CGROUP_PIDS DEVTMPFS FW_LOADER_COMPRESS BRIDGE_NETFILTER NF_TABLES NETFILTER_XT_TARGET_MASQUERADE NETFILTER_XT_MATCH_ADDRTYPE NF_CONNTRACK_NETLINK NF_CONNTRACK_IPV4 IP6_NF_NAT IP6_NF_TARGET_MASQUERADE NF_CONNTRACK_IPV6 NF_NAT_IPV6 MACVLAN`，并关闭 `ANDROID_PARANOID_NETWORK`。
   `MEMCG` 保持 `n`（可选，缺它只影响 `--memory` 限制）。
3. **pstore/ramoops 原厂已开**：defconfig 的 `PSTORE/PSTORE_CONSOLE/PSTORE_PMSG/PSTORE_RAM=y` 与 DTS `ramoops@0xB0000000`（4MB）本来就有，不要以为能靠它抓极早期 panic——`/sys/fs/pstore` 为空恰恰说明内核在 pstore 初始化（device_initcall）前就挂了。
4. **`/proc/config.gz`（IKCONFIG）可能是旧缓存假数据**：编译用 ccache 时内嵌 config 可能来自旧对象（显示 PID_NS=n 等，但运行态正常）。核对配置请用：① 编译日志里是否编了对应 `.o`（如 `kernel/pid_namespace.o`）；② 运行时 `/proc/1/ns/`、`/proc/cgroups`、`/proc/filesystems`。
5. **AK3 包里的 dtb/dtbo 不是本机原版**：`OP8_AnyKernel3` 自带 `dtb`(9,417,033B) 和 `dtbo.img`(2,293,255B)，与原机 `boot_b` 的 dtb(11,028,247B)/`dtbo_b`(25,165,824B) 不同；直接刷该 AK3 zip 会同时替换 dtb/dtbo 并改 vbmeta，首次尝试（v1）未成功。**本 Release 验证可启动的 boot 镜像是用原厂 boot（原 dtb + 原 ramdisk）只替换内核 Image 重打包的**。AK3 zip 附件仅作构建产物存档/参考。
6. **v2 暂未包含的可选增强**：`CONFIG_MEMCG=y`（--memory 限制）；UFW/Fail2ban 网络项（`NETFILTER_XT_MATCH_RECENT`、`IP_SET*`、`NETFILTER_XT_SET`、`IP_NF_TARGET_ULOG`）；官方 non-GKI `ds02` cgroup 前缀补丁（LXC `runcpatch.sh` 等效代码）。如遇容器创建 cgroup 文件名相关异常，再考虑加回 ds02。
7. 一次构建的成功辨认：成功 run 第 22 步 Build Kernel 通过并产出 `Kernel-instantnoodle-…-Anykernel3.zip`（约 20MB）。
8. 如果修改配置后内核起不来：用 §2 三键进 fastboot → §3 刷回原厂或刷回 Release 中的 v2 boot 即可恢复，无需线刷整包。

---

## 7. 自行重打包可启动 boot（Agent 可复用）

前提：已解压 Release 的 `OnePlus8_IN2010_ColorOS13.1_stock_boot_b.img` 与 `OnePlus8_Droidspaces_v2_kernel_Image`（或从新构建的 AK3 zip 解压 `Image.gz` 后 `gunzip -c Image.gz > Image`）。
原理：保留原厂 boot 的 dtb(11,028,247B) 与 ramdisk(1,462,911B)，仅把小内核替换为新 `Image`（raw ARM64 Image，magic 在偏移 0x38 处为 `ARMd`）。

在手机 root 下（或本地用 magiskboot）：
```bash
mkdir -p /data/local/tmp/repack && cd /data/local/tmp/repack
cp /sdcard/stock_boot_b.img boot.img
/data/adb/magisk/magiskboot unpack boot.img        # 解出 kernel/ramdisk.cpio/dtb
cp /sdcard/kernel_Image kernel                    # 新内核 Image
/data/adb/magisk/magiskboot repack boot.img boot-new.img
# 拉回电脑：adb pull /data/local/tmp/repack/boot-new.img
# fastboot flash boot boot-new.img
```
校验：`boot-new.img` 大小 100,663,296；header kernel_size = 47,783,952（v2）；partition hash 对比。
vbmeta（仅默认 v2 用）：用 AK3 工具 `vbmeta-disable-verification` 对原厂 vbmeta 副本跑一遍（只改 flags 0x00→0x03，单字节），再 `fastboot flash vbmeta`。

---

## 8. 故障排查速查

| 现象 | 原因/处理 |
|---|---|
| 刷完进不了系统、PC 看到 `05C6:9008/900E` | 内核极早期崩溃或坏镜像；三键组合进 fastboot → 刷回原厂备份或 v2 boot |
| PC 看到 `18D1:4EE8 / MIDI`、adb 暂时不通但手机在正常开机 | 首次启动较慢，等 1–3 分钟；解锁屏幕再看 |
| `fastboot boot <img>` 可用吗？ | 一加 8 支持，可先 `fastboot boot` 临时试，不写分区 |
| 进 fastboot 按了不出现 | 三键（音量上+音量下+电源）一起按住 10–30 秒，出现 FASTBOOT 才松；拔掉 USB 线再按 |
| 编译 Artifact 下载 404 | 已过期（约 90 天），按 §5 重新触发即可 |
| 刷了后 root 没了 | 本内核无 KernelSU；用 Magisk App 重新 patch 一次 boot 或刷回原厂 ramdisk 方案 |

---

## 9. 速查数据（Agent 可直接使用）

- Fork repo：`cool52095/NonGKI_Kernel_Build`；branch：`old-v1`；commit：`9b08460dc9ae5585e7e4d26925764e8f5f7d56ce`
- Workflow 文件：`.github/workflows/build_kernel_op8_oos13.1_a13_realking_droidspaces.yml`
- Workflow 显示名：`Build OnePlus 8 Droidspaces Kernel (Realking OOS13.1 LXC)`
- 参考成功 run：`49727585153`；artifact id：`16968965148`（过期 2027-03-16）
- 设备：OnePlus 8 `instantnoodle`，`IN2010`，ColorOS `IN2010_13.1.0.190(CN01)`，A/B 槽位 `_b`
- 刷入后内核：`4.19.325~RealKing//v18.2-Artful #1 SMP PREEMPT Wed Dec 16 05:40:11 UTC 2026`，Clang 19.1.0
- Droidspaces App：`com.droidspaces.app` v7.5.0
- 推荐验证命令：`adb shell getprop sys.boot_completed`→1；`adb shell uname -a`；`adb shell su -c "ls /proc/1/ns/"`；App 内 设置→要求→检查要求
- 备份三文件（原厂）：见 §1 表；回滚命令见 §3。
