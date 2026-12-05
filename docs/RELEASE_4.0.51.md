# 梧桐提示词站 · Windows 4.0.51 / Android 4.0.40

2026-12-05

## Windows 4.0.51

- 画师与风格 ZIP 与手机统一为同一套格式和校验，支持旧版手机包；保留分类、模型归属、本地和在线封面。
- 当前版本包含此前本地修复：AI 选词有效结果与生图同步错误分开处理，避免原生节点选项错误导致已生成的提示词丢失；原生节点错误可定位到节点与字段。
- 通用 ComfyUI 简易参数绑定、原生提示词同步和标签原名检索沿用此前本地更新。

## Android 4.0.40

- 修复宽屏酒馆下方露出隐藏 AI 页、聊天区未填满高度的问题，输入区保持在底部。
- 酒馆与 AI 选词独立保存模型、连接与参数，保留旧配置迁移；模型选择不再随选项刷新回退，参数页“完成”会保存。
- PC/手机画师包限额统一为最多 500 项、ZIP 48 MB、解压后 96 MB、清单 8 MB、单封面 10 MB；导入预览可选择缺失条目的所属模型。
- 补充 PC 导出 WebP 封面的 Android 原生解码兼容，ZIP 系统保存限额同步为 48 MB。
- 规则包随应用附带，默认只勾选新版，旧版保留供手动选择。

## 下载与升级

| 平台 | 安装包 |
| --- | --- |
| Windows 10/11 · x64 | [Windows 4.0.51](https://github.com/xialing114514/mioha-prompt-station/releases/download/v4.0.51/Mioha-Prompt-Station-4.0.51-Setup.exe) |
| Android 7.0+ · 64 位 ARM | [Android 4.0.40 标准 APK](https://github.com/xialing114514/mioha-prompt-station/releases/download/v4.0.51/Mioha-Android-4.0.40-arm64.apk) |
| Android 7.0+ · 32 位 ARM | [Android 4.0.40 兼容 APK](https://github.com/xialing114514/mioha-prompt-station/releases/download/v4.0.51/Mioha-Android-4.0.40-armeabi-v7a.apk) |

Windows 请先保存临时内容并从托盘退出，再覆盖安装。Android 根据设备架构选择 APK，可覆盖升级；升级前建议手动导出重要创作资料，勿先卸载旧应用。规则已随包附带，不需要导入历史公开 v24 规则才能使用。

## 验证范围与已知限制

- 连接配置单元测试 17 项通过；浏览器覆盖 390 / 600 / 1024 / 1200 宽度。
- Android 7（Chrome 69、x86）与 Android 15（x86_64）模拟器完成模型切换、普通对话、PC WebP 画师包导入、通用格式导出和页面重建检查。普通对话使用本地中性响应，不能代替实体手机和所有在线服务验收。
- PC 冻结程序实际导入新格式和旧手机格式的包通过；本地原目录已更新并启动，2187 项程序文件校验通过。
- 两份 ARM APK 签名及运行时摘要已核对。没有把 x86 模拟器测试说成 ARM 实体手机实测。
- 自定义 Gemini 兼容接口另有两次中性真实请求通过（普通与流式）；没有验证 Google 官方直连或 NovelAI 真实付费出图。
- 高级 API 转换不列入本次已验证功能：PC 尚无回廊调用链，手机版实际转换未验收。普通 Gemini 连通不代表转换生效。
- PC 完整远程/P2P 自检未完成，本次不宣称远程链路全量验收通过。
- Windows 与 Android 版本号独立。部分旧更新界面可能显示综合 Release 的 Windows 版本，请以对应平台安装包标注为准。

## 规则与隐私

本次随包规则修订为 `ds-20261202-02`，保留旧规则可选；仅按原字节封装，没有读取或改写规则正文。公开 `skills/` 目录和历史 v24 包保持原样，不代表当前随包规则版本。

不发布开发源码、个人数据库、历史会话、私人 Key、Token 或本机测试材料。AI/NovelAI/自定义服务需每位用户自己的可用连接和凭据，服务额度与可用性由提供方决定。

## 校验与许可

[SHA256](https://github.com/xialing114514/mioha-prompt-station/releases/download/v4.0.51/SHA256.txt) · [Windows 第三方许可](https://github.com/xialing114514/mioha-prompt-station/releases/download/v4.0.51/Windows-ThirdPartyLicenses-4.0.51.zip) · [Android 第三方许可](https://github.com/xialing114514/mioha-prompt-station/releases/download/v4.0.51/Android-ThirdPartyLicenses-4.0.40.zip) · [已有 FFmpeg 对应源码与构建资料](https://github.com/xialing114514/mioha-prompt-station/releases/download/v4.0.28/Mioha-4.0.0-FFmpeg-ThirdParty-Sources.zip)

原有第三方来源及许可元数据随应用保留。安装包未作 Windows 发布者代码签名。
