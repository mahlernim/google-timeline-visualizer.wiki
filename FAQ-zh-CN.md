# 常见问题

[[English|FAQ]] · [[한국어|FAQ-ko]] · [[日本語|FAQ-ja]] · [[Español|FAQ-es]] · [[Português|FAQ-pt]] · **简体中文** · [[Français|FAQ-fr]]

- Android · [在 Google Play 安装 MahlerLab 开发的 Timeline Visualizer Original](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer)
- iPhone、iPad 或电脑 · [打开网页版](https://ahn-lab.org/google-timeline-visualizer/)

## Timeline Visualizer 使用什么数据？

它根据从 Google 地图导出的 `Timeline.json` 或 `location-history.json` 创建旅行轨迹动画。它不使用 Google 相册、照片元数据或设备的实时位置。

## 可以在 iPhone、iPad 或电脑上使用吗？

可以。无需安装，只需在支持的浏览器中打开[网页版](https://ahn-lab.org/google-timeline-visualizer/)。在 iPhone 或 iPad 上，通过 **Google 地图 → 个人资料照片 → 设置 → 个人内容 → 导出时间轴数据**导出数据，并将 JSON 保存到“文件”应用中。使用电脑时，请先将从手机导出的 JSON 文件传到电脑，再在网页版中选择该文件。

在 iPhone 和 iPad 上创建 MP4 需要支持 H.264 编码的 Safari 16.4 或更新版本。创建视频时，请保持浏览器标签页打开。APK 仅适用于 Android。

## Android 用户应该下载哪个文件？

请从 [Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer) 安装 MahlerLab 开发的 **Timeline Visualizer Original**。需要 Android 8.0 或更高版本。Google Play 会显示你的设备和所在国家是否受支持。

如果希望直接安装 APK，也可以打开 [GitHub 最新版本](https://github.com/mahlernim/google-timeline-visualizer/releases/latest)，只下载文件名以 `.apk` 结尾的文件。安装应用不需要源代码压缩包或校验和文件。请只从此仓库下载 APK。只有直接安装 APK 时，Android 才可能要求你暂时允许浏览器或文件管理器安装未知应用。安装完成后可以关闭此权限。

## 如何确认原版应用和官方网站？

[Google Play 上的原版应用](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer)是 **MahlerLab** 开发的 **Timeline Visualizer Original**。官方网站是 [ahn-lab.org/google-timeline-visualizer/](https://ahn-lab.org/google-timeline-visualizer/)，源代码仓库是 [mahlernim/google-timeline-visualizer](https://github.com/mahlernim/google-timeline-visualizer)。

名称相同或相似的应用或网站不一定由原始项目提供，请确认开发者名称并使用上述官方链接。Timeline Visualizer 是独立应用，与 Google 没有隶属关系，也未经 Google 认可。

## 如何导出 Timeline.json？

在 Android 上，打开 **手机设置 → 位置信息 → 位置信息服务 → 时间轴 → 导出时间轴数据**。不同手机上的菜单名称可能不同。

在 iPhone 或 iPad 上，打开 **Google 地图 → 个人资料照片 → 设置 → 个人内容 → 导出时间轴数据**。

如果找不到该菜单，请参阅 [Google 地图时间轴帮助](https://support.google.com/maps/answer/6258979?hl=zh-Hans)。

## 为什么时间轴为空或缺少以前的旅行？

Timeline Visualizer 只能显示已导入的时间轴数据中包含的记录。Android 的旅行日志可能保留之前导入的数据。它无法重建 Google 地图时间轴关闭期间的位置。

如果更换或重置手机后历史记录消失，请先查看[时间轴恢复指南](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/restore-google-maps-timeline.md)。先在 Google 地图中恢复历史记录，然后重新导出 JSON 文件。

## 是否支持 Apple 地图或其他位置文件？

目前不支持。输入文件必须是 Google 地图时间轴 JSON 导出文件。Apple 地图使用不同的格式。请关注或评论 [Apple 地图功能请求](https://github.com/mahlernim/google-timeline-visualizer/issues/100)，不要重复创建 Issue。

## 我的位置历史记录会被上传吗？

Android 应用在设备上处理所选 JSON 并创建媒体文件。网页版在浏览器标签页中完成处理。Timeline JSON、完整路线、标题、视频帧和生成的视频不会上传给开发者。

Android 的旅行日志将导入的行程保存在此设备的应用私有存储空间中，不会包含在 Android 备份或设备间迁移中。清除应用存储空间或卸载应用会删除旅行日志。如果之后可能需要重新导入，请保留原始导出文件。

地图图块由 CARTO 提供并使用 OpenStreetMap 数据。图块请求和普通网络信息可能会让 CARTO 得知所显示的地图区域。网页版还使用汇总的 Cloudflare Web Analytics，其中不包含时间轴内容或路线坐标。

详情请阅读 [Android 隐私说明](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy.md)或[网页版隐私说明](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy-web.md)。

## 可以隐藏家庭、工作地点或其他私密地点吗？

当前普通稳定版尚不能隐藏家庭、工作地点或其他私密地点。Android 和网页版的 **隐藏日期** 选项会隐藏视频中的日期叠加显示，同时保留距离，但不会更改标题或隐藏路线。公开分享视频或图片之前，请务必检查标题和完整路线。

## 导入或创建视频失败时该怎么办？

1. Android 应用请通过 [Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer) 更新。如果是通过 APK 安装的，请更新到 [GitHub 最新版本](https://github.com/mahlernim/google-timeline-visualizer/releases/latest)。使用网页版时，请重新加载页面后再选择文件。
2. 确认所选文件是 Google 地图时间轴 JSON 导出文件，例如 `Timeline.json` 或 `location-history.json`，而不是 ZIP 文件或与时间轴无关的 JSON 文件。
3. 如果导入成功但创建视频失败，请尝试选择更短的日期范围，尤其是在内存较小的设备上。
4. 记录应用版本、Android 或浏览器版本、设备型号、JSON 大致大小、所选日期范围和完整错误信息。
5. 先在 [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a) 中提问。如果问题可以稳定复现，再创建 Issue。

请勿附加或公开分享完整的 Timeline JSON，其中包含敏感的位置历史记录。如果开发者需要示例，请只提供保留复现所需结构的小型匿名样本。

## 应该在哪里提问或建议新功能？

- 使用 [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a) 获取帮助和询问使用问题。
- 使用 [Discussions Ideas](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/ideas) 提出早期想法。
- 使用 [Issues](https://github.com/mahlernim/google-timeline-visualizer/issues) 报告可复现的错误或具体且可验证的功能工作。

发帖前请先搜索 Wiki、Discussions 以及已打开和已关闭的 Issues。
