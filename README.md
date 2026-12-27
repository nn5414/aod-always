# AOD 常亮（com.zwp.aodalways）

realme Neo8 / RMX8899 / ColorOS 17.0.2.300 / Android 17 专用。LSPosed 模块，作用域
`com.android.systemui` + `com.oplus.aod`，不申请 root。

## 它做什么

| 功能 | 实现方式 |
|---|---|
| 强制 AOD 常亮 | `AODDisplayUtil.getKeepAodOn` 返 1；`isPanoramicProcessTypeInEnergySaveSituation`、`AodOptionsManager.isCurrentEnergySavingOpen` 返 false；`setDozeScreenState` 放行 3（进入 AOD 常亮）、吞掉 4（真关面板）；两个超时 onReceive 吞掉 |
| 面板保活 | `onDreamingStarted` 起守护线程，Dozing 期间发现面板不是 DOZE/ON 就反射设回 `STATE_DOZE`，兜住别的路径关屏 |
| 全景 AOD 能显示 | `SmoothTransitionController` 各能力位与 `getDisplayPanelFeature \|= 14` 强制打开；`com.oplus.aod` 侧 `getKeyAodAllDaySupportSettings`、`CommonUtils.isSupportFullAod`、两个 `oplus_keyguard_panoramic_*` 键返回 1 |
| 像素位移防烧屏 | 强制 `shouldDoPanoramicAodUIDeBurnIn` 为 true；放大 `getBurnInOffset` / `BurnInInteractor.calculateOffset` 的 maxOffset（百分比可调，绝对上限按屏宽换算） |
| 状态栏同步位移 | `performAodUpdate` 时把系统这一步给内容层算出的 offset 施加到 `status_bar` 容器，方向与幅度和内容层一致；命中过的视图留弱引用缓存，不再每步扫全树 |
| 通知文字对齐 | 系统 de-burn-in 只平移通知内容层（`android:id/status_bar_latest_event_content`），卡片背景只跟外层容器走，于是文字在卡里漂、卡不动。`performAodUpdate` 之后延迟 400ms 把内容层那一层的 translationY 清零，让整张卡随容器移动 |
| 亮度 | `setBrightnessBeforeDozing` 按暗光/亮光初值改写；`setDozeScreenBrightness` 乘倍率并可夹上限 |
| 屏蔽单击唤醒 | AOD 单击回调吞掉，350ms 内第二次放行（保留双击亮屏） |
| 定时熄灭 | 重排 `AodUpdateManager.mHideIntent` 闹钟到自定义秒数（节能/全天两档生效） |
| 设置页开关卡 | 在两个 AOD 设置页注入「息屏常亮增强 / 防烧屏」卡片；`AodSettingsDisplayActivity` 走 RecyclerView 外层叠层 + 底部留白，不抢列表高度 |
| 检查更新 | 读 `api.github.com/repos/nn5414/aod-always/releases/latest`，拿 `tag_name` 跟本机 versionName 比；有新版本给直链下载，GitHub 不通时报错并提示走云盘镜像。只点按钮时请求一次，不后台轮询 |

系统显示模式（`Settings.Secure.aod_display_mode`：1 节能 / 2 全天 / 3 定时）只有 =2 时模块才接管常亮，
节能与定时两档模块主动让位，系统自己的到点熄灭、时间窗照常生效。

## 构建

```
powershell -File build.ps1                                  # 用 AndroidManifest 里写的版本号
powershell -File build.ps1 -VersionCode 38 -VersionName 2.2.7   # 发版时直接指定
```

带版本参数时只改 `build\AndroidManifest.xml` 这份副本，不动仓库里的源文件。

依赖：JDK 17、aapt2/d8/zipalign/apksigner（`..\aod_module\tools` 下），产物 `AOD-Always.apk`，
签名 `aod.jks`（storepass/keypass `aodaod`，alias `aod`）。

> **这个 jks 不能丢。** 换签名之后所有已安装用户都没法覆盖升级，只能卸载重装再重配作用域。

`pack.py` 负责把 dex 和 `META-INF/xposed/*` 塞进 aapt2 产出的 base.apk（resources.arsc 必须 STORED）。

## 目录

```
src/com/zwp/aodalways/
  HookEntry.java       入口：按包分发 SystemUI / AOD 两套 hook
  Bridge.java          hook 注册（按类名/方法名/参数个数，或按 Method 签名）、日志限流、关键 hook 名单
  Config.java          配置模型 + Settings.System 逐键读取（5 秒 TTL 缓存）+ 系统模式判断
  Store.java           zwp_aod_* 键读写、配置广播、批量清理
  Heartbeat.java       心跳、配置接收器、亮屏接收器、位移上报
  SystemUiHooks.java   SystemUI 侧全部 hook
  AodAppHooks.java     com.oplus.aod 侧 hook
  StatusBarShift.java  状态栏跟随内容层位移（视图缓存 + 位移 getter）
  DeviceProfile.java   按屏宽换算位移上下限
  WindowRoots.java     WindowManagerGlobal 反射入口（失败只报一次）
  SettingsInject.java  设置页注入卡（含深浅色适配）
  PermCheck.java       root / LSPosed / 注入态探测
  PagerLayout.java     横向分页容器
  GlyphIcon.java       自绘图标
  StatusBadge.java     状态胶囊
  MainActivity.java    模块界面（含检查更新）
```

## 数据落在哪

所有跨进程数据都走 `Settings.System` 的 `zwp_aod_*` 键（不用 ContentProvider，ColorOS 的
`OplusAppStartupManager` 会拦掉 SystemUI 拉第三方 App 的 provider）：

- 配置：`zwp_aod_master`、`zwp_aod_burn_shift` 等 `Config.COLUMNS` 里那批；
- 心跳：`zwp_aod_hb_systemui`、`zwp_aod_hb_aod`（每分钟一次，界面靠它判活）；
- 位移：`zwp_aod_shift_dy` / `zwp_aod_shift_dx`（变化时才写）；
- 系统模式：`zwp_aod_sys_mode`。

批量读取是不行的：Settings provider 只放行 `name=?` 这类单键查询，`LIKE` / `IN` 会直接抛
`IllegalArgumentException("Supported SQL")`（Android 17 实测）。

## 发版流程

1. `build.ps1 -VersionCode <N> -VersionName <X.Y.Z>` 出包；
2. 在 Releases 里建 tag `v<X.Y.Z>`，把 `AOD-Always.apk` 挂附件；
3. 模块内「检查更新」读的就是这个 Release 的 `tag_name` 和第一个 `.apk` 附件地址。

`UPDATE_MIRROR_URL`（MainActivity 里）填云盘分享链接后，检测卡会多一个「从云盘下载」按钮，
给 GitHub 打不开的人兜底。

## 已知限制

- 只在 realme Neo8（RMX8899）实测过。别的机型按屏宽换算位移，理论上能跑，但依赖具体类名的
  功能（定时熄灭、状态栏跟随、设置页注入）不保证生效；界面会在非 Neo8 上显示「未验证」提示。
- 这块屏是 LTPS + PDFR（`dumpsys display` 最低 41.25Hz、无 1Hz、`vrrConfig=N/A`），
  **不是 LTPO**，所以「AOD 降刷新率防烧屏」在本机不成立，只有位移 + 压亮度。
- 位移绝对上限按屏宽换算，本机是 48~161px（幅度 200% 时封顶 96px），不是写死的固定值。
- 系统类名/字段名硬编码，系统大版本升级后可能整体失效；界面会显示「关键 hook 没挂上」。
  息屏勾选那条（`androidx.preference.Preference`）混淆名换掉时会退化成按方法签名挂载。
- 检查更新依赖 GitHub API 可达性，国内网络偶尔会失败；失败时只给提示，不会崩。
- 依赖临时 root 环境（KernelSU），重启后需重新获取 root；模块本身不需要 root 权限。
  只有「卸载清理」「读 LSPosed 日志」「立刻熄屏测试」这几处会调用 `su`。
- 界面上的「软重启（用户空间）」调 `ksud soft-reboot`，和 KernelSU 管理器的软重启是同一套
  userspace 重启流程（停服务、重跑 post-fs-data/service/boot-completed），不重启内核、不关机；
  临时 root 若以内核模块方式载入，软重启后 root 一般保留，冷重启才会掉。
- **软重启后无线调试可能不会自动恢复**，需要在手机上重新开一次「无线调试」再重新连接。
- 调试时**不要**反复 `kill -9 com.android.systemui`：会触发 LSPosed 安全模式把全部模块停掉。

## 开源与参考声明

本模块的 hook 结构参考了 [Qjj7679/ColorOS_Aod_Enhance](https://github.com/Qjj7679/ColorOS_Aod_Enhance)，原作者 Qjj7679，采用 MIT 许可证。
原项目 LICENSE 原始版权声明为：Copyright © 2026 Qjj7679。本项目保留原 LICENSE 中的版权声明、MIT 许可声明与免责声明。

常亮相关系统行为曾对照 `com.dshgo.aodkeeper` 3.10 的运行表现，仅用于功能验证，未包含其任何源码。

除上述参考与对照外，本模块其余代码为 `com.zwp.aodalways` 自有实现。

作者：s属性大爆发（酷安主页：https://www.coolapk.com/u/22907379）

## 辅助脚本

`checkdex.py` 核对目标 APK 里类是否存在；`sig.py`/`dump_burnin.py` 导出真机签名；
`measure_shift.py`/`measure_card*.py`/`make_*_compare.py` 从截图里量位移像素。
