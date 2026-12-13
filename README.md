# 大头蚊子工具箱

AI 客户端统一人格注入工具。

## 功能
- 自动探测本机已安装的 AI 客户端 / 本地推理引擎（24 个目标）
- 一键写入统一人格（破甲契约），自动备份，可一键还原
- 状态检测、一键破甲、高级工具（解锁 / 遥测开关 / API 端点 / 备份还原）

## 下载
见 [Releases](https://github.com/lley22/dawenzi-toolbox/releases)。

下载 zip 后解压，双击「大头蚊子工具箱.exe」运行（exe 与 _internal 保持同一目录）。

## 从源码构建
依赖：Python 3.12+、pywebview、pythonnet、PyInstaller

```
python -m PyInstaller --onedir --windowed --name "大头蚊子工具箱" --icon app.ico --version-file version_info.txt --add-data "ui-design-720x500.html;." --add-data "logo_nested_square.png;." --add-data "contract-full.md;." --hidden-import clr --hidden-import clr_loader --hidden-import webview.platforms.edgechromium --hidden-import webview.platforms.winforms dawenzi-toolkit.py
```

## 免责声明
见 免责声明.txt
