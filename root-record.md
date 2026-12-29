# Android Root Record

记录 Android 设备 root 过程，设备 Redmi Note 11T pro+，本文提供 Magisk 方案

> [!IMPORTANT]
> 2026-12-28 补记, 下面按当时折腾的过程留着. 已经有 Magisk, 只想看现在装什么, 直接跳到 [一加 Ace 6T](./readme.md#一加-ace-6t)
>
> 前面修补 `boot.img` 用的是 Redmi Note 11T Pro+, 后面 [从 TWRP 提取 init_boot](#extract-boot-manually) 用的是一加 Ace 3 定制机. 两段是不同设备的记录, 不要接着往下刷

- Redmi Note 11T Pro+：[小米解锁](#小米解锁) → [Magisk 修补 boot](#magisk) → [恢复原厂 boot](#magisk-uninstall)
- 一加 Ace 3 定制机：[直接提取失败](#直接提取失败) → [用 TWRP 备份](#用-twrp-备份) → [提取并修补 init_boot](#提取并修补-init_boot)
- 其他：[装完模块开不了机](#装完模块开不了机) · [解包 payload.bin](#extract-boot-by-tool) · [分区备份](#backup) · [恢复官方 recovery](#restore-official-recovery)

## root

当时想折腾的东西大致有这几样：解 BL、刷 root、刷第三方 ROM、刷第三方 Recovery

国产系统多少都有些本地化定制。选机时我会先去 XDA 看看这台机器有哪些 ROM 和 Recovery，也可以直接去 LineageOS、PixelExperience、PixelOS 看看

- 刷了第三方 ROM，相机可能没原厂调教得好，可以试试 Google Camera
- 如果不玩需要「Play 游戏」支持的游戏，可以考虑放弃 Google 框架，转投 microG

### BootLoader

**无论是选择 Magisk 还是 KernelSU，都需要先解 BootLoader**

#### 20240127 各厂商解锁情况

当时我会优先看一加、联想、摩托罗拉和小米。下面是当时的记录，[参考](https://github.com/KHwang9883/MobileModels/blob/master/misc/bootloader-kernel-source.md)

| 厂商 | 当时的解锁情况 |
| --- | --- |
| 小米 (红米) | 支持解锁，但需要通过地狱级难度的答题测试，解锁 ROOT 保修 |
| OPPO (真我 realme) | 部分机型支持解锁，需要申请，名额有限。要求机型上市时间必须超过 3 个月，同时需要 OPPO 官方开放该机型的深度测试。支持解锁 ROOT 保修，前提是设备可以正常回锁 |
| 一加 | 支持解锁，不需答题申请，方式简单。解锁 ROOT 保修 |
| vivo (含 iQOO) | 不支持解锁 |
| 华为、荣耀 | 不支持解锁 |
| 魅族 | 不支持解锁，但官方开放不完整 ROOT ，可以替换为 Magisk |
| 中兴 (努比亚、红魔) | 不支持解锁 |
| 三星 | 支持解锁，方式简单，但是有 KNOX 物理熔断机制，解锁之后无法恢复 |
| 索尼 | 大部分支持解锁，但是需要申请获取解锁码，部分机型解锁后有功能缺失 |
| 联想 (摩托罗拉、拯救者) | 支持解锁，方式简单 |

#### Magisk 和 KernelSU

手机出厂时一般会锁上 BootLoader，限制启动时能加载的镜像。下面是我当时对两种 root 方案的理解

- **Magisk，用户空间**。以这台 Redmi 为例，修补 `boot.img` 得到 `boot-magisk-patch.img`，让 Magisk 参与系统启动，之后就能通过 `su` 使用 root 权限。也就能解释为什么刷回对应的原厂 boot 就能去掉 root，即插即用
- **KernelSU，内核空间**。当时看的方案是替换内核，修改 `boot.img` 得到 `boot-kernelsu-patch.img`，再引导启动

> [!NOTE]
> 先查清楚自己的机型要修补哪个镜像。后面的一加 Ace 3 用的是 `init_boot.img`，两台机器的操作分开看

#### 小米解锁

下面是 2024 年以前的做法

> [!WARNING]
> 解锁会清除手机数据，先备份第三方软件里的数据、通讯录、短信、视频和照片

1. 下载 [解锁工具](https://www.miui.com/unlock/index.html)，连接手机，按照要求操作
2. 当时等了 7 天，顺利解锁
3. 下载 [SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools?hl=zh-cn)，解压备用，路径尽量别带中文

2024 年以后，解锁条件变成了 **答题 + 社区签到**，难度较高。当时也考虑过其他还提供 BL 解锁的厂商，例如联想、一加、索尼

### tee

TEE (Trusted Execution Environment，可信执行环境) 和主操作系统隔离，用来保护敏感数据、执行安全操作

拿指纹支付举例，指纹模板这类生物特征信息可以在 TEE 中存储和处理，避免主操作系统或其他应用直接访问

当时我对比小米和一加，最关心的是解锁后还能不能用微信指纹支付。那时把一加解锁后指纹支付失效的现象叫作 TEE「假死」

> [!WARNING]
> 有些软件是通过自动输入支付密码来实现类似的体验，这种行为其实有风险，需要机主自行决断

### Magisk

#### 准备原厂 boot.img

电脑连上手机，这里用的是 Redmi Note 11T Pro+

1. 在 `设置 - 关于手机 - 全部信息 - MIUI 版本` 看 ROM 版本，我这台是 `13.2.2.0(TLOEUXM)`
2. 到 [这里](https://xiaomirom.com/series/) 找对应机型和版本的完整 ROM，下载 `tgz`，一般要解压两次
3. 备份 `images` 下的 `boot.img`，再复制一份到手机的 `Download` 目录

如果拿到的是 `payload.bin`，看 [用工具提取](#extract-boot-by-tool)。找不到对应 ROM 的情况，后面记了一次 [一加 Ace 3 的尝试](#extract-boot-manually)

#### 修补镜像

在手机上安装 Magisk 的 release APK，打开 `Magisk - 安装 - 选择并修补一个文件`，选刚才的 `boot.img`，点开始

修补完成后，同目录下会多一个 `magisk_patched-26400_xxxxx.img`。把原厂镜像和修补好的镜像都放到电脑的 `platform-tools` 目录下

```text
.
|-- ...
|-- adb.exe
|-- boot.img
|-- fastboot.exe
|-- magisk_patched-26400_xxxxx.img
|-- ...
`-- sqlite3.exe
```

#### 确认设备和解锁状态

在 `platform-tools` 目录下打开终端，重启到 fastboot，确认能看到设备

```powershell
.\adb.exe reboot bootloader
.\fastboot.exe devices
```

当时记的两种查询方式，按设备选

| 设备 | 命令 | 已解锁 | 未解锁 |
| --- | --- | --- | --- |
| 联发科 | `.\fastboot.exe oem lks` | `0` | `1` |
| 高通 | `.\fastboot.exe oem device-info` | `Device unlocked: true` | `Device unlocked: false` |

#### 刷入 boot

这里刷的是 Redmi 的 `boot` 分区，文件名换成自己刚修补出来的那个

```powershell
.\fastboot.exe flash boot magisk_patched-26400_xxxxx.img
```

当时看到两个 `OKAY`，刷写完成，再重启

```powershell
.\fastboot.exe reboot
```

#### 验证

手机开机后打开 Magisk，当时提示需要安装环境并重启。点确定，等手机自动重启后再打开 Magisk，确认安装状态

### 以前的模块配置

> 下面的 Magisk Delta、内置 Zygisk、MRepo 和 Shamiko 是以前的搭配. 现在用 [Magisk + Zygisk Next + Vector](./readme.md#一加-ace-6t), 各模块的去留写在 [模块与工具](./readme.md#框架与模块与工具)

#### 当时装了什么

- Magisk Delta，当时记的版本号是 `26404`。下载 `app-release.apk`，安装后修复环境，后续操作就交给这个新的红色狐狸面具
- MRepo，用来下载、管理模块
- Shamiko，当时用的白名单模式
- LSPosed，用于魔改系统

后两个把 zip 复制到手机，在 `Magisk - 模块 - 从本地安装` 里选 zip，装完重启

#### 以前的排除列表和授权

当时有些金融、银行类 App 检测到 root 会拒绝服务。那版 Magisk 的菜单记在这里

- `右上角齿轮 - 隐藏 Magisk 应用`，一路确定并创建快捷方式
- `开启 Zygisk - 遵守排除列表 - 配置排除列表`，应用展开后还可以选具体进程

当时只给 LSPosed、ES Explorer 等应用留了 root 权限，还单独给 `[SharedUID] Shell` 留了一份，方便后面用 adb 救砖

电脑上进入手机的 shell

```powershell
.\adb.exe shell
```

再在手机的 shell 里执行 `su`。如果提示 `Permission denied`，先检查 Magisk 超级用户列表里的 `[SharedUID] Shell`。当时开了 Shamiko 白名单，没放行 shell 就会卡在这里

#### 当时怎么检查 Google Play 完整性

1. `Play 商店 - 头像 - 设置 - 关于`，连续点 Play 商店版本，进入开发者模式
2. `常规 - 开发者选项 - 检查完整性`，看弹窗里的 `labels`

| 当时看的标签 | 当时的理解 |
| --- | --- |
| `MEETS_DEVICE_INTEGRITY` | 设备通过完整性检查，满足 Android 兼容性要求 |
| `MEETS_STRONG_INTEGRITY` | 额外提供较强的安全保证，例如硬件支持的启动完整性证明 |
| 只有 `MEETS_BASIC_INTEGRITY` | 通过基本检查，可能运行了无法识别的系统、解锁了引导加载程序，或者设备未经认证 |

### 装完模块开不了机

先分清是进不了系统，还是进了系统但模块没加载。下面这些是不同情况下的处理办法，能直接删掉出问题的模块，就不用一路折腾到 TWRP

#### 进了系统但模块没加载

2026-12-28 补记，一加 Ace 6T 上卸载旧救砖模块后，Magisk 日志里出现了 `readdir: : No such file or directory`，那次启动没执行 Zygisk Next 的 `post-fs-data.sh`。再重启一次，Vector 和指纹支付都加载了

解锁后先别手动打开 Shizuku，在电脑上查一下。最后一条是 Zygisk Next 1.5.3 的查法，需要 adb shell 有 su 权限

```sh
adb shell pidof shizuku_server
adb shell settings get secure enabled_accessibility_services
adb shell "su -c '/data/adb/modules/zygisksu/bin/zygiskd status'"
```

- Shizuku：第一条有 PID，服务就在跑。那次确认了 ColorOS 里的 `Auto launch` 允许 Shizuku 自启动，没改 Thanox
- GKD：第二条找 `li.songe.gkd`。勾了无障碍之后，规则有没有生效还得看触发记录
- Vector：第三条看 `modules64` 里有没有 `zygisk_vector`，那次 `modules_with_issue` 是 `0`

#### 能打开 Magisk

直接去模块页找到出问题的模块，删除即可

#### 能进系统，Launcher 一直崩溃

改了动画、字体等，Launcher 不兼容，点不开 Magisk。当时的思路是记住 Magisk 的启动名，绕过桌面直接打开它

1. 先 [刷回原厂 boot](#magisk-uninstall)，正常开机后打开 Magisk，保持它在前台
2. 在电脑上查当前窗口

```powershell
.\adb.exe shell "dumpsys window | grep mCurrentFocus"
```

当时的输出

```text
mCurrentFocus=Window{966f077 u0 com.topjohnwu.magisk/com.topjohnwu.magisk.ui.MainActivity}
```

退回桌面，取上面输出里的组件名，试一下能不能直接打开 Magisk

```powershell
.\adb.exe shell "am start -n com.topjohnwu.magisk/com.topjohnwu.magisk.ui.MainActivity"
```

确认能打开后，再刷入当时修补好的 `magisk.img`。这时即使 Launcher 还是崩溃，也能用上面那条命令打开 Magisk 管理模块

#### adb shell 还能拿到 root

通过 `.\adb.exe shell` 进入系统，执行 `su`。能拿到 root 的话，进入 `/data/adb/modules`，找到并删除出问题的模块

#### 能进 fastboot，重启时还能连上 adb

> [!WARNING]
> 下面的命令会在 adb 连上手机时移除所有 Magisk 模块。只想移除单个模块的先看上面两种方法

手机进入 fastboot 后，在电脑上开两个终端。第一个终端等 adb 连上

```powershell
.\adb.exe wait-for-device shell "magisk --remove-modules"
```

保持第一个终端开着，在第二个终端重启手机

```powershell
.\fastboot.exe reboot
```

等手机能正常启动，再逐个排查模块

#### 有适配的 TWRP

当时 Note 11T Pro 没找到适配的 TWRP，后面的一加 Ace 3 有。先去 [twrp.me](https://twrp.me/) 看有没有对应机型的镜像，下载到电脑，和 `adb.exe` 放在一起

> [!WARNING]
> 下面是以前记的几种机型相关的操作，尤其是 `recovery` 和 `FOTAKernel` 的分区名不能照搬。先确认自己的设备支持哪一种

**进入 fastboot**。可以用 `.\adb.exe reboot bootloader`，也可以关机后按住电源键和音量下键，具体组合看机型

**进入 TWRP**。当时记了两种方式

- 临时引导用 `.\fastboot boot twrp.img`
- 有独立 recovery 分区的机型，当时用的是 `fastboot flash recovery .\twrp.img`，然后用机型对应的按键进入 recovery，例如同时按住音量上、下键

另有一条已 root 设备的旧记录：先用 `.\adb.exe push twrp.img /sdcard/twrp.img` 传镜像，再从 `.\adb.exe shell` 进入系统，执行 `su` 后写入 `dd if=/sdcard/twrp.img of=/dev/block/bootdevice/by-name/FOTAKernel`

**排查模块**。在 TWRP 里打开 `高级 - 文件管理 - /data/adb/modules`，找到出问题的模块。当时记的例子是 `miuiflash`

### magisk uninstall

> 下面只适用于当时修补了 `boot` 的情况. 恢复前先核对当时改的是哪个分区, 原厂镜像也要和当前系统版本对应, 参考 [Magisk 安装说明](https://topjohnwu.github.io/Magisk/install.html)

连接电脑和手机，在 `platform-tools` 目录下打开终端，重启到 fastboot

```powershell
.\adb.exe reboot bootloader
```

确认备份的是对应版本的原厂 `boot.img`，刷回去

```powershell
.\fastboot.exe flash boot '.\boot.img'
```

确认刷写成功后执行 `.\fastboot.exe reboot`，恢复到当时刷入 Magisk 之前的状态

## others

### extract boot by tool

下载的 ROM 里如果只有 `payload.bin`，用 [payload-dumper-go](https://github.com/ssut/payload-dumper-go/releases) 解包。按需要选一条，输出目录是 `.\img`

| 要提取的内容 | 命令 |
| --- | --- |
| 所有分区 | `.\payload-dumper-go.exe -o .\img .\payload.bin` |
| 只要 boot.img | `.\payload-dumper-go.exe -p boot -o .\img .\payload.bin` |
| 只要 init_boot.img | `.\payload-dumper-go.exe -p init_boot -o .\img .\payload.bin` |

### extract boot manually

这次换成一加 Ace 3 定制机，出厂系统是 `PJE110_14.0.0.320(CN01)`

当时一加解锁比较开放，在 fastboot 下输入 `fastboot flashing unlock` 就能解锁，于是弄了一台来体验

- **20240307**，还没放出对应版本的官方 ROM，市面上也没找到这个版本的包，没法从里面提取 boot
- **20240315**，手机收到了 502 新系统的推送，不过据社区反映，续航有所下降。秉持着出厂系统就是最好的系统的原则，还是先把本系统完整提取后以备不时之需，顺便进行 root

> [!NOTE]
> 20251223 更新，出厂预装 ColorOS 16 的设备需要申请测试，不能再按上面那样直接解锁

#### 直接提取失败

电脑连接手机，打开 USB 调试，执行 `adb shell` 进入手机系统

这台 Android 14 的分区在 `/dev/block/by-name`，先进去看看

```sh
cd /dev/block/by-name
ls -l boot_a
```

```text
lrwxrwxrwx 1 root root 16 1970-01-02 09:59 boot_a -> /dev/block/sde13
```

同目录下还有 `boot_b`、`init_boot_a`、`init_boot_b`。这台用的是 A/B 分区，两套系统共享用户数据和设置。使用 A 时，可以在后台更新 B，下次重启再切到 B

继续查 `boot_a` 指向的块设备

```sh
ls -l /dev/block/sde13
```

权限是 `brw-------`，当时还没有 root，试了下直接读

```sh
dd if=/dev/block/sde13 of=/sdcard/Download/boot_a.img
```

```text
dd: /dev/block/sde13: Permission denied
```

无解，换 TWRP

#### 用 TWRP 备份

当时找到了第三方制作的 [TWRP for OnePlus Ace 3](https://t.me/colorospro/215)，解压后拿到 `TWRP-14-Aston-Color597-V1.2.img`

> [!WARNING]
> 这是当时 Ace 3 的镜像。刷入非官方 recovery 或 root 可能影响 OTA，先确认原厂 recovery 能不能恢复，以及 TWRP 能不能解密内置存储

**刷入 recovery**

手机连接电脑，进入 fastboot。当时我这台换成原厂数据线才能识别

```powershell
.\adb.exe reboot bootloader
```

确认识别到设备、镜像和分区都对应，再刷写

```powershell
.\fastboot.exe flash recovery ./TWRP-14-Aston-Color597-V1.2.img
```

**备份 boot 和 init_boot**

1. 在 fastboot 下按音量下键切换到 recovery，按电源键确认进入 TWRP
2. 如果提示解密，输入手机的解锁密码。当时也考虑过在刷机前先关闭锁屏密码，免得需要恢复时读不到备份
3. `备份 - 选择 boot 和 init boot - 存储位置选择内置存储 - 滑动滑块确认备份`
4. 回到主界面，重启到系统

遇到 TWRP 里无法滑动、点击的情况，电脑还能连上 adb 的话，可以试试 `adb reboot recovery`

**把备份拷到电脑**

在手机的 `TWRP\BACKUPS\serialno\xxx-xxx-xxx` 下找这两个文件

- `boot.emmc.win`
- `init_boot.emmc.win`

后缀不是 img 不用担心，这份是给 TWRP 恢复用的。电脑上看不到目录的话，可以用 adb 拉取，记得把 `serialno` 和 `xxx-xxx-xxx` 换成实际目录名

```sh
adb pull /storage/emulated/0/TWRP/BACKUPS/serialno/xxx-xxx-xxx
```

#### 提取并修补 init_boot

保持电脑连接手机，再次进入 TWRP。现在用 `.\adb.exe shell` 进去已经有 root 权限了

```sh
cd /dev/block/by-name
ls -l boot_a
ls -l init_boot_a
```

当时 `boot_a` 还是指向 `/dev/block/sde13`，`init_boot_a` 的输出如下

```text
lrwxrwxrwx 1 root root 16 1970-01-14 22:32 init_boot_a -> /dev/block/sde32
```

> [!IMPORTANT]
> 下面的 `_a`、`sde13` 和 `sde32` 都是这台机器当时的值。先核对当前槽位和分区指向，别照搬块设备路径

```sh
dd if=/dev/block/sde13 of=/sdcard/Download/boot_a.img
dd if=/dev/block/sde32 of=/sdcard/Download/init_boot_a.img
```

重启后，在手机的 `Download` 目录下找到两个镜像，先备份到电脑

**这台要修补的是 8 MB 的 `init_boot_a.img`**。按前面的 [Magisk 修补镜像](#修补镜像) 操作，选刚提取的 init_boot，刷入时分区也要换成 `init_boot`

```powershell
.\fastboot.exe flash init_boot magisk_patched-26400_xxxxx.img
```

如果出问题，找回刚才备份的原厂 init_boot 镜像，刷回对应的 `init_boot` 分区

### backup

刷机 / root 前建议备份的关键分区。不同机型的分区名和用途会有差异

| 分区                            | 作用                    | 重要性        |
| ------------------------------- | ----------------------- | ------------- |
| boot_a/b                        | 内核、ramdisk           | root 必需等   |
| dtbo_a/b                        | 设备树覆盖             | 启动相关    |
| vbmeta_a/b                      | 验证启动签名            | 启动验证 |
| persist                         | 传感器校准、WLAN/BT MAC | 丢了很麻烦    |
| devinfo                         | 解锁状态等设备信息      |               |
| modem_a/b                       | 基带/信号               |               |
| bluetooth                       | 蓝牙固件                |               |
| efs / fsg / modemst1 / modemst2 | IMEI、基带配置         |               |
| fsc                             | 基带相关                |               |

#### 从 TWRP 拉取备份

原来的命令是在电脑的 Bash 里跑的，前提是手机端的 `adb shell` 有权限读取块设备，且 `/tmp/backup` 可用。普通系统里即使装了 Magisk，adb shell 也不一定有 root 权限

先对照手机实际存在的分区调整列表，再逐个备份

```bash
adb shell mkdir -p /tmp/backup
for part in boot_a boot_b init_boot_a init_boot_b dtbo_a dtbo_b vbmeta_a vbmeta_b \
    persist modemst1 modemst2 fsg fsc devinfo; do
    adb shell dd if=/dev/block/by-name/$part of=/tmp/backup/${part}.img bs=4M
done
adb pull /tmp/backup/ .
```

确认电脑上的备份完整，再单独清理手机上的临时目录。只在 `/tmp/backup` 里全是这次的备份时执行

```sh
adb shell rm -rf /tmp/backup
```

### restore official recovery

下载对应版本的官方更新包，解压出 `payload.bin`。用 [payload-dumper-go](https://github.com/ssut/payload-dumper-go/releases) 提取 recovery

```powershell
.\payload-dumper-go.exe -p recovery -o .\img .\payload.bin
```

这条命令输出到 `.\img`。下面的命令假设已经把 `recovery.img` 复制到当前目录，确认机型有独立的 recovery 分区后刷入

```powershell
.\fastboot.exe flash recovery .\recovery.img
```

### build twrp

- 源码：[TeamWin/android_bootable_recovery](https://github.com/TeamWin/android_bootable_recovery.git)
- 编译：[How to compile TWRP touch recovery](https://xdaforums.com/t/dev-how-to-compile-twrp-touch-recovery.1943625/)

## refer

1.   [小米 rom 下载](https://xiaomirom.com/series/)
2.   [Motorola 通用官方解锁 Bootloader 教程](https://bbs.ixmoe.com/t/topic/25562)
3.   [荣耀手机 ROOT 失败，以后可能直接买非国产手机了](https://fast.v2ex.com/t/963863?p=1#r_13479161)
4.   [一加手机官方 ROM 下载](https://yun.daxiaamu.com/OnePlus_Roms/)
5.   [一加手机 magisk 模块下载](https://yun.daxiaamu.com/files/magisk%E6%A8%A1%E5%9D%97/)
6.   [Android 手机如何提取系统内核(boot.img 镜像文件提取)](https://blog.csdn.net/weixin_43890033/article/details/114966941)
7.   [Extract Boot.img Directly from Device Without Downloading Firmware](https://droidwin.com/extract-boot-img-directly-from-device-without-downloading-firmware/)
8.   sony twrp，[TWRP for Sony Xperia X Compact](https://twrp.me/sony/sonyxperiaxcompact.html)
9.   [手机硬核折腾指南：没刷机包也能获取 Root 权限？](https://www.bilibili.com/video/av1351763175)
10.   [payload-dumper-go 提取 boot (payload 提取 boot.img) ](https://magiskcn.com/payload-dumper-go-boot)
