# 空壳播放器清单

「空壳播放器 + 自己导入源」模式：播放器本身不含频道，导入 `tv.m3u` 后观看。本页只链接发布页，不搬运 APK / IPA 到本仓库。

标注说明：**官方**＝作者 / 官方商店发布页；**成品转载（非官方）**＝他人收集仓里的成品包，来源非官方，请自行甄别、核对版本与权限后再安装。

## 安卓电视 / 电视盒子

| 播放器 | 说明 | 下载 | 来源 |
|---|---|---|---|
| VsTV | 手机 / 电视 / 盒子通用（arm 版为默认选择），导入 M3U 直播源，遥控器操作 | [GitHub Releases（vesaaa/vstv）](https://github.com/vesaaa/vstv/releases) | 官方 |
| 观屿TV（VoyaTV） | 安卓 6.0+，电视 / 盒子 / 手机自适应，支持 M3U/M3U8/TXT、EPG 节目单、频道收藏，需自备源；有标准版与 NoLauncher 版 | [youhunwl/TVAPP 收集仓](https://github.com/youhunwl/TVAPP)（在仓内一览表找「观屿TV」下载） | 成品转载（非官方） |
| 酷9直播 | 纯空壳，首次打开走「列表设置 → 列表订阅」选源后重启 | [youhunwl/TVAPP 收集仓](https://github.com/youhunwl/TVAPP)（在仓内一览表找「酷9直播」下载） | 成品转载（非官方） |
| 云影空蒙 | 简洁空壳版电视直播软件 | [youhunwl/TVAPP 收集仓](https://github.com/youhunwl/TVAPP)（在仓内一览表找「云影空蒙」下载） | 成品转载（非官方） |
| mytv-android（我的电视） | Android / Android TV IPTV 播放器，支持 M3U，遥控器操作，网页端配置源 | [GitHub 仓库（mytv-android/mytv-android）](https://github.com/mytv-android/mytv-android)（Releases 下载） | 官方 |
| Televizo | Android 手机 / 平板 / Android TV，支持 M3U 播放列表与 EPG | Google Play 搜索「Televizo – IPTV player」（开发者 Andrey Menscikov）安装 | 官方商店 |

## 安卓手机

| 播放器 | 说明 | 下载 | 来源 |
|---|---|---|---|
| VsTV | 见上，手机 / 电视 / 盒子通用 | [GitHub Releases（vesaaa/vstv）](https://github.com/vesaaa/vstv/releases) | 官方 |
| 观屿TV（VoyaTV） | 电视 / 盒子 / 手机自适应，支持 M3U/M3U8/TXT、EPG | [youhunwl/TVAPP 收集仓](https://github.com/youhunwl/TVAPP)（仓内找「观屿TV」） | 成品转载（非官方） |
| mytv-android（我的电视） | Android 手机 / TV 均可，支持 M3U | [GitHub 仓库](https://github.com/mytv-android/mytv-android)（Releases 下载） | 官方 |
| Televizo | 轻量 IPTV 播放器，支持 M3U 与 EPG | Google Play 搜索「Televizo – IPTV player」安装 | 官方商店 |
| VLC | 通用播放器，可打开 M3U 链接 / 文件（无节目单） | Google Play 搜索「VLC」（VideoLAN）安装 | 官方商店 |

## 苹果 iPhone / iPad（iOS / iPadOS）

| 播放器 | 说明 | 下载 | 来源 |
|---|---|---|---|
| APTV | 中文界面，支持 iOS / iPadOS / tvOS / macOS，M3U 播放列表、EPG、频道分类收藏；免费下载、部分功能内购 | [App Store（中国区）](https://apps.apple.com/cn/app/aptv/id1630403500) | 官方商店 |
| GSE Smart IPTV | 支持 M3U 播放列表与 EPG，无预置频道；免费下载、部分功能内购 | [App Store](https://apps.apple.com/ie/app/gse-smart-iptv-player-live-tv/id6444845680)（或在 App Store 搜索「GSE Smart IPTV」） | 官方商店 |
| VLC | 通用播放器，可打开 M3U 链接 / 文件（无节目单），适合快速测试源是否可用 | App Store 搜索「VLC」（VideoLAN）安装 | 官方商店 |

注：苹果系统不能直接装 APK，须走 App Store；部分播放器在中国区商店可能搜不到，可换区账号或用同类替代。

## Apple TV（tvOS）

| 播放器 | 说明 | 下载 | 来源 |
|---|---|---|---|
| APTV | 支持 tvOS 15.0+，M3U、EPG、频道管理 | [App Store（中国区）](https://apps.apple.com/cn/app/aptv/id1630403500)（在 Apple TV 的 App Store 搜索「APTV」安装） | 官方商店 |
| GSE Smart IPTV | 支持 M3U 与 EPG（tvOS 版以当地商店上架为准） | 在 Apple TV 的 App Store 搜索「GSE Smart IPTV」安装 | 官方商店 |
| VLC | 可打开 M3U 链接（无节目单） | 在 Apple TV 的 App Store 搜索「VLC」安装 | 官方商店 |

## 导入方法（通用）

1. 复制本仓库 `tv.m3u` 的 Raw 链接，或下载文件到设备。
2. 在播放器里选「添加播放列表 / 订阅源 / M3U URL」，粘贴链接或选本地文件。
3. 导入新版前先删除旧合并源，避免跨源重复。

下载请优先认准官方发布渠道；成品转载包请自行甄别，勿装来路不明的改版包。
