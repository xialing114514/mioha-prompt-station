## 梧桐提示词站 · Windows 4.0.57 / Android 4.0.43

### 下载与升级

- [Windows 10/11 x64 安装器](https://github.com/xialing114514/mioha-prompt-station/releases/download/v4.0.57/Mioha-Prompt-Station-4.0.57-Setup.exe)（启动修复版 1）。保存工作并从托盘退出后，覆盖安装到原目录。遇到「定向更新不能替换旧版或自定义规则」时，无需卸载、删除数据或清空规则。
- [Android ARM64 标准版](https://github.com/xialing114514/mioha-prompt-station/releases/download/v4.0.57/Mioha-Android-4.0.43-arm64.apk) 适合大多数手机。[ARM32 兼容版](https://github.com/xialing114514/mioha-prompt-station/releases/download/v4.0.57/Mioha-Android-4.0.43-armeabi-v7a.apk) 供 32 位 ARM 设备使用。Android 7.0 起，版本码 85，按设备架构选择一个覆盖安装即可。
- [SHA256 校验值](https://github.com/xialing114514/mioha-prompt-station/releases/download/v4.0.57/SHA256.txt) · [Windows 许可](https://github.com/xialing114514/mioha-prompt-station/releases/download/v4.0.57/Windows-ThirdPartyLicenses-4.0.57.zip) · [Android 许可](https://github.com/xialing114514/mioha-prompt-station/releases/download/v4.0.57/Android-ThirdPartyLicenses-4.0.43.zip)

### 更新内容

- 应用图标恢复小梧桐头像，开屏保留眼睛标志。PC 取消额外的启动白框。主题支持在同一主题内切换浅色和深色外观。
- AI 选词支持「反推图片」。电脑在「联网查证」旁开启，手机从「＋ → 创作设置」开启。每次最多附 4 张图片。
- 图片反推优先使用图片已有的生成参数。视觉模型默认勾选「反推 Skill」，跟随 AI 选词的绘图模型和规则选择。使用外部视觉模型时，图片和适用规则会发送给选定服务。也可选择本地 WD14。
- PC 整合 5 个内置工作流入口、7 种流程，Krea2 RAW 和 MOSS 可切换单采、双采。原生 LoRA 槽位支持折叠并记住选择。
- 修复 PC 缺少旧规则资源时的启动失败。遇到旧版、自定义或未登记的规则会保留原文件，暂缓冲突更新。

### 验证范围

PC 已验证全新安装、覆盖升级和规则冲突场景。Android 核对了包名、版本、签名、启动器图标和内置运行时。Google 账号登录需要另行配置 OAuth 客户端和用户自己的 Cloud 项目。原有 API Key 和中转方案保留。
