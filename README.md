# OneOPCAI Clipper · 一人AI突围社媒插件助手

在抖音作品旁收藏到 AgentSchool「自媒体工作台」，或将你有权保存的视频下载到本机。收藏需要登录，视频下载在浏览器本地完成。

## 下载

**当前版本 0.5.19**

- [Gitee 下载（国内推荐）](https://gitee.com/oneopcai/browser-extension/raw/main/clipper/oneopcai-clipper-0.5.19.zip)
- [GitHub 下载](https://raw.githubusercontent.com/oneopcai/browser-extension/main/clipper/oneopcai-clipper-0.5.19.zip)

SHA-256：`24d003b204cb735da1a772be7d7342ae204b63574f89b63f4adf6fe90cb77703`。包内文件指纹见[校验清单](https://gitee.com/oneopcai/browser-extension/raw/main/clipper/oneopcai-clipper-0.5.19.zip.json)。

## 安装

推荐使用 Chrome 141 或更高版本。

1. 将 ZIP 解压到固定文件夹，保留该文件夹供浏览器加载。
2. 在地址栏打开 `chrome://extensions`。如果使用支持该扩展的 Edge 版本，打开 `edge://extensions`。
3. 打开「开发者模式」。
4. 点「加载已解压的扩展程序」，选择包含 `manifest.json` 的文件夹。

Chrome 可能提示「请停用开发者模式扩展」。如果希望继续使用手动加载的插件，可以关闭提示。

## 升级

下载并解压新版，覆盖原安装目录。打开扩展管理页，点 OneOPCAI Clipper 的「重新加载」（↻），再刷新已打开的抖音页面。

## 使用

- **收藏**：在抖音支持的内容旁点书签图标，作品会存入自媒体工作台。首次使用时，从插件助手侧栏进入平台统一登录。
- **下载**：在抖音视频详情页、精选列表卡片或精选作品弹层点下载箭头。插件优先选择兼容性较好的 H.264 视频，按需在本机封装有声 MP4。是否可下载取决于当前页面提供的媒体资源与保存状态。
- **页面操作按钮**：在插件侧栏设置书签和下载图标的显示方式。网页数字球可展开浮窗，点右上角 × 收起。

[查看 AgentSchool 接入说明](https://docs.agentschool.me/agent-onboarding.md)

## 代码许可与内容使用

Clipper 的自有代码按 MIT 许可证发布，完整条款见安装包里的 `LICENSE.txt`。Mediabunny 适用 MPL-2.0，许可全文和对应版本源码获取地址见包内的 `mediabunny-LICENSE.txt`。

Clipper 面向个人学习、研究和资料整理。软件许可不授予第三方视频、音频、字幕或转写内容的使用权。作品可以公开播放，并不意味着可以自由下载、转载或公开分享。

请仅在你拥有相应权利、已获得必要授权，或适用法律允许的范围内下载、转写、上传或分享内容。请遵守适用的平台规则，勿使用 Clipper 批量搬运、未经授权转载或销售他人作品。

## 版本历史

| 版本 | 日期 | 要点 |
| --- | --- | --- |
| 0.5.19 | 2026-11-12 | 支持抖音详情页和精选视频本地下载，更新页面浮窗和品牌图标，安装包随附 MIT 与 MPL-2.0 许可 |
| 0.5.6 | 2026-11-02 | 统一登录改为在当前窗口的新标签页打开 |
