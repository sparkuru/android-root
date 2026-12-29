# android-root

记录自己用过的 Android 设备, 怎么刷机, 怎么 root, 后来又换了哪些工具

## 从哪开始

已经有 Magisk, 想照着配一套, 直接看下面的 [一加 Ace 6T](#一加-ace-6t).

[模块与工具](#模块与工具) 里也留了以前用过的东西, 不用全装

想看当时怎么折腾的, 按机型找

1. Redmi Note 11T Pro+ 的 [MIUI 线刷](./mi-rom-flash.md), [解 BL](./root-record.md#bootloader), [用 Magisk 修补 boot](./root-record.md#magisk). 另外记了一次 [刷 LineageOS](./flash-LineageOS-record.md)
2. 一加 Ace 3 定制机找不到对应版本的 ROM, 试了下直接 [提取](./root-record.md#extract-boot-manually), 最后用 TWRP 备份 boot 和 init_boot
3. 完整的 root [记录](./root-record.md)
   1. 分区 [备份](./root-record.md#backup)
   2. [装完模块开不了机](./root-record.md#装完模块开不了机)
   3. [用 adb 导出 APK](./tips.md)
   4. [以前的装机清单](./all-my-apk.md)

还没 root 的先看 [Magisk 安装说明](https://topjohnwu.github.io/Magisk/install.html),

确认机型、系统版本和要修补的分区, 备份原厂镜像.

## 一加 Ace 6T

PLR110, ColorOS 16, Android 16.

建议安装 [Magisk 31.1](https://github.com/topjohnwu/Magisk/releases/tag/v31.1) + [Zygisk Next 1.5.3](https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.5.3) + [Vector 2.2](https://github.com/JingMatrix/Vector/releases/tag/v2.2) + [Shizuku](https://github.com/RikkaApps/Shizuku)

## 框架与模块与工具

-   **建议** 是有需求时我会优先选的
-   *备选* 看个人习惯
-   ~~弃用~~ 只表示我不用了, 不代表上游停更
-   `✓` 是我在 Ace 6T 上用的

下面是我在当前主力机上使用的情况

| 模块 | 作用 | 地址 | 需要框架 | 选型 | 在用 |
| --- | --- | --- | --- | :---: | :---: |
|  |  |  |  |  |  |
|  | **基础框架与授权** | | | | |
| Magisk | 管理 su 授权和模块 | [GitHub](https://github.com/topjohnwu/Magisk) | — | **建议** | ✓ |
| Zygisk Next | 替代内置 Zygisk | [GitHub](https://github.com/Dr-TSNG/ZygiskNext) | Magisk | **建议** | ✓ |
| ~~Shamiko~~ | ~~隐藏 root 环境, 换 Zygisk Next 后没再单独装~~ | ~~[GitHub](https://github.com/LSPosed/LSPosed.github.io/releases)~~ | ~~Zygisk~~ | ~~弃用~~ | ~~—~~ |
| Vector | 加载 Xposed 模块 | [GitHub](https://github.com/JingMatrix/Vector) | Zygisk | **建议** | ✓ |
| ~~LSPosed~~ | ~~加载 Xposed 模块, 现在用 Vector~~ | ~~[GitHub](https://github.com/LSPosed/LSPosed)~~ | ~~Zygisk~~ | ~~弃用~~ | ~~—~~ |
| Shizuku | 统一管理应用的特权授权 | [GitHub](https://github.com/RikkaApps/Shizuku) | Root / ADB | **建议** | ✓ |
|  |  |  |  |  |  |
|  | **系统与自动化** | | | | |
| GKD | 按订阅规则自动点击, 跳过广告 | [v1.13.2](https://github.com/gkd-kit/gkd/releases/tag/v1.13.2) | 无障碍 + Shizuku | **建议** | ✓ |
| Thanox | 管理后台, 给 Shizuku 加常驻 | [GitHub](https://github.com/Tornaco/Thanox) | Vector | **建议** | ✓ |
| OplusKeyHook | 自定义一加快捷键的单击、双击和长按 | [GitHub](https://github.com/siowu/OplusKeyHook) | Vector | **建议** | ✓ |
| FingerprintPay | 模拟输入支付密码, 自己评估风险 | [GitHub](https://github.com/eritpchy/FingerprintPay) | Zygisk | *备选* | ✓ |
| Hide My Applist | 管理应用列表可见性 | [GitHub](https://github.com/Dr-TSNG/Hide-My-Applist) | Vector | *备选* | ✓ |
| DisableFlagSecure | 截屏相关, 注意敏感页面的隐私 | [GitHub](https://github.com/LSPosed/DisableFlagSecure) | Vector | *备选* | ✓ |
| 安装器增强 | 修改系统安装器, 和爱玩机的安装器独立 | `com.modify.installer` | Vector | *备选* | ✓ |
| ~~爱玩机工具箱~~ | ~~以前用它装 APK, 这次连同拓展一起卸了~~ | ~~[原链接](https://aiwanji.xiake.pro/)~~ | ~~Root / Shizuku~~ | ~~弃用~~ | ~~—~~ |
| LuckyTool | ColorOS 定制 | [GitHub](https://github.com/Xposed-Modules-Repo/com.luckyzyx.luckytool) | Vector | *备选* | — |
| ~~一加全能盒子~~ | ~~一加系统工具, 很久没用了~~ | ~~—~~ | ~~Root~~ | ~~弃用~~ | ~~—~~ |
| ~~ChiMi~~ | ~~MIUI 13 界面定制, 后来换了 ColorOS~~ | ~~[GitHub](https://github.com/yonghen/chimi-)~~ | ~~Xposed~~ | ~~弃用~~ | ~~—~~ |
| Fuck Shake | 屏蔽摇一摇广告 | [GitHub](https://github.com/pwh-pwh/fuck_shake) | Vector | *备选* | — |
| KTweak | 内核调优, 这台没测过续航收益 | [GitHub](https://github.com/tytydraco/KTweak-Android-App) | Magisk | *备选* | — |
| ~~自动神仙救砖 Lite v3~~ | ~~v220228 缺了脚本, 改用 Magisk 安全模式~~ | ~~[原链接](https://magisk.suchenqaq.club/query.php?file_type=magisk&is_classification_list=true)~~ | ~~Magisk~~ | ~~弃用~~ | ~~—~~ |
|  |  |  |  |  |  |
|  | **应用增强** | | | | |
| TAuxiliary | 屏蔽 Telegram 赞助消息, 调整聊天界面 | [模块仓库](https://modules.lsposed.org/module/org.telegram.auxiliary/) | Vector | **建议** | ✓ |
| ~~Killergram~~ | ~~Telegram 去广告, 和 TAuxiliary 功能重叠~~ | ~~[GitHub](https://github.com/shatyuka/Killergram)~~ | ~~Xposed~~ | ~~弃用~~ | ~~—~~ |
| FuckCainiao | 精简菜鸟界面, 去广告 | [GitHub](https://github.com/duzhaokun123/FuckCainiao) | Vector | **建议** | ✓ |
| 知了 | 去除知乎开屏、信息流和评论区广告 | [GitHub](https://github.com/shatyuka/Zhiliao) | Vector | **建议** | ✓ |
| DouyinEnhancer | 抖音增强 | [GitHub](https://github.com/twyora/DouyinEnhancer) | Vector | **建议** | ✓ |
| BBZQ | B 站增强 | [GitHub](https://github.com/HSSkyBoy/BBZQ) | Vector | **建议** | — |
| Mikufans | B 站增强, 自己写的, 锁定哔哩哔哩国际版 3.20.4 | [Github](https://github.com/sparkuru/mikufans.git) | Vector | *备选* | ✓ |
| ~~哔哩漫游~~ | ~~B 站增强, 现在推荐 BBZQ~~ | ~~[GitHub](https://github.com/yujincheng08/BiliRoaming)~~ | ~~Xposed~~ | ~~弃用~~ | ~~—~~ |
| QAuxiliary | QQ 增强, 注意账号风控 | [GitHub](https://github.com/cinit/QAuxiliary) | Vector | *备选* | — |
| TwiFucker | Twitter 增强 | [GitHub](https://github.com/Dr-TSNG/TwiFucker) | Vector | *备选* | — |
|  |  |  |  |  |  |
|  | **模块管理与检测** | | | | |
| MMRL | 浏览多个模块仓库 | [GitHub](https://github.com/MMRLApp/MMRL) | Root | *备选* | — |
| ~~MRepo~~ | ~~上游已归档, 现在用 Magisk 从本地装模块~~ | ~~[GitHub](https://github.com/MRepoApp/MRepo)~~ | ~~Root~~ | ~~弃用~~ | ~~—~~ |
| momo | 检查 root 环境 | [Telegram](https://t.me/s/magiskalpha/517) | — | *备选* | — |
| ApplistDetector | 检查应用能读到哪些已安装的包 | [GitHub](https://github.com/Dr-TSNG/ApplistDetector) | Root | **建议** | ✓ |
| ~~PlayIntegrityFix~~ | ~~以前用 SPIC 测 Google Play 完整性, 现在不折腾了~~ | ~~[GitHub](https://github.com/KOWX712/PlayIntegrityFix)~~ | ~~Magisk~~ | ~~弃用~~ | ~~—~~ |
| ~~safetynet-fix~~ | ~~旧版 Android 的 SafetyNet 方案~~ | ~~[GitHub](https://github.com/kdrag0n/safetynet-fix)~~ | ~~Magisk~~ | ~~弃用~~ | ~~—~~ |

### LSPosed / Vector 兼容性对照

- **LSPosed**：适配 libxposed 100 之前；[LSPosed/LSPosed](https://github.com/LSPosed/LSPosed.git)
- **Vector**：推荐使用，适配 libxposed 100 以前及之后的版本；[JingMatrix/Vector](https://github.com/JingMatrix/Vector.git)

| 模块名称/作用目标 | 地址 | LSPosed | Vector | 备注 |
| --- | --- | --- | --- | --- |
| Thanox | [Tornaco/Thanox](https://github.com/Tornaco/Thanox) | ✓ | ✓ | 冰箱类似物，需要付费（`20RMB / 设备 / 永久` 或 `$5 / 不限设备 / 永久`） |
| 哔哩哔哩 | [yujincheng08/BiliRoaming](https://github.com/yujincheng08/BiliRoaming.git) | ✓ | ✓ | 软件优化；已经 PA，推荐用 BBZQ |
| BBZQ | [HSSkyBoy/BBZQ](https://github.com/HSSkyBoy/BBZQ.git) | ✗ | ✓ | 软件优化 |
| Telegram | [unexpecteds/TAuxiliary](https://modules.lsposed.org/module/org.telegram.auxiliary/) | ✗ | ✓ | 软件优化；另推荐 [shatyuka/Killergram](https://github.com/shatyuka/Killergram.git) 去广告 |
| qq | [cinit/QAuxiliary](https://github.com/cinit/QAuxiliary.git) | ✓ | ✓ | 软件优化；有风控风险，谨慎使用 |
| 菜鸟 | [duzhaokun123/FuckCainiao](https://github.com/duzhaokun123/FuckCainiao.git) | ✓ | ✓ | 软件优化 |
| 知乎 | [shatyuka/Zhiliao](https://github.com/shatyuka/Zhiliao.git) | ✓ | ✓ | 软件优化 |
| 抖音 | [twyora/DouyinEnhancer](https://github.com/twyora/DouyinEnhancer.git) | ✓ | ✓ | 软件优化 |
| ChiMi | [yonghen/chimi-](https://github.com/yonghen/chimi-) | ✓ | ✓ | MIUI 13 界面定制信息等优化 |
| DisableFlagSecure | [LSPosed/DisableFlagSecure](https://github.com/LSPosed/DisableFlagSecure.git) | ✗ | ✓ | 解除安卓安全限制（可以强制截屏） |
| Fuck Shake | [pwh-pwh/fuck_shake](https://github.com/pwh-pwh/fuck_shake.git) | ✓ | ✓ | 屏蔽摇一摇广告 |
| TwiFucker | [Dr-TSNG/TwiFucker](https://github.com/Dr-TSNG/TwiFucker.git) | ✓ | ✓ | 软件优化 |
| Hide My Applist | [Dr-TSNG/Hide-My-Applist](https://github.com/Dr-TSNG/Hide-My-Applist.git) | ✗ | ✓ | 喜欢侵犯隐私；旧版支持 api 100 之前，新版仅支持 101+ |
| LuckyTool | [Xposed-Modules-Repo/com.luckyzyx.luckytool](https://github.com/Xposed-Modules-Repo/com.luckyzyx.luckytool.git) | ✓ | ✓ | ColorOS 相关优化 |

## more

1.   adb 调试工具，[SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools?hl=zh-cn)，解压备用（文件路径不能含有中文名）
2.   [aida64](https://www.aida64.com/downloads)，用于查看手机信息，非常好用
3.   miui 解锁工具，[链接](https://www.miui.com/unlock/index.html)
4.   miui rom 下载，[xiaomirom](https://xiaomirom.com/series/)

## refer

1.   [刷了 Magisk 之后装什么？我推荐这 20+ 个模块](https://sspai.com/post/68531)
2.   [2023 年 Magisk 推薦安裝的模組，提升手機效能、擋廣告、自定義主題](https://ivonblog.com/posts/magisk-recommended-modules/)
3.   [一加手机官方 ROM 下载](https://yun.daxiaamu.com/OnePlus_Roms/)
4.   [一加手机 magisk 模块下载](https://yun.daxiaamu.com/files/magisk%E6%A8%A1%E5%9D%97/)
5.   [小米 rom 下载](https://xiaomirom.com/series/)
