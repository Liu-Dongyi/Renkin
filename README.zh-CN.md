简体中文 (README.zh-CN.md) | English (README.md)
# Renkin

在手机上制作你自己的 Android 图标包。

Renkin 根据你自己的选择构建可安装的图标包。从你已有的图标包中挑选图标，重新绘制或重新着色，Renkin 会在手机上编译并签名。然后在你的启动器中选择它。无需电脑，无需账号，支持离线使用。

Renkin 是 kaanelloed 的 Alembicons（前身为 Iconeration）的一个分支。

## 下载

需要 Android 7.0 或更新版本。

F-Droid 从源代码构建 Renkin 并使用自己的密钥签名。

Obtainium 安装 GitHub 发布版并保持更新。点击徽章会在 Obtainium 中打开，且已自动填写此仓库。

GitHub Releases 提供每个版本的 APK。

F-Droid 和 GitHub 构建的签名不同。Android 无法用一个更新另一个。要切换，请在 Renkin 中创建备份，卸载，安装另一个构建，然后恢复。

## 截图

（此处保留原截图）

## 功能

### 图标

- 从任何已安装的图标包、应用自身获取图标，或从应用名称生成图标。
- 为应用导入你自己的图片。SVG 文件保持清晰，或可作为可编辑路径导入。
- 当应用有矢量或单色图层时可使用。
- 文本图标支持自定义文本、字母大小写和任何系统字体（内置 Arcticons Sans）。
- 随日期变化的日历图标。
- 来自支持该功能的图标包的时钟图标在 Nova 和 Lawnchair 中持续走动。其他启动器显示静态图标。

### 编辑

- 路径追踪、边缘检测、着色、背景移除和矢量编辑。
- 轮廓：添加彩色轮廓或重新着色现有轮廓。用手指擦除部分。
- 形状：将图标裁剪为 Material You 形状，或放置在彩色形状上。
- 构建包中的主题（Material You）图标。

### 配置方案和备份

- 配置方案：多个图标集，每个构建为自己的包。
- 将配置方案分享为文件。来自付费包的图标在另一台手机上保持锁定，直到安装该包。
- 备份和恢复：一个文件包含所有配置方案、设置、关注规则和上传。

### 图标关注

- 当你关注的应用有新图标时收到通知。

### 启动器支持

- 构建的包包含 appfilter.xml、appmap.xml、theme_resources.xml 和 icon_pack 资源数组，因此大多数启动器可以读取它们。
- 带有主题图标的包也可在 Lawnchair 和 Kvaesitso 中作为主题图标来源使用，Material You 包会告诉 Smart Launcher 为主题化它未覆盖的应用。

### 报告错误

- 使用错误报告表单打开 Issue。它会要求你的 Renkin 版本、Android 版本、设备和启动器。Renkin 版本在设置底部。如果 Renkin 崩溃，从设置 → 崩溃日志复制日志并粘贴到表单中。
- 想法请在功能请求表单中提交。

## 构建

Kotlin、Jetpack Compose（Material 3）、Hilt 和 Room。包 APK 在设备上组装和签名。

