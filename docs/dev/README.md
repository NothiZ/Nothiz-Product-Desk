# 开发记录

- `2026-11-16-tls-packaging-fix.md`：TLS 打包问题的定位与验证记录。

## 命令行用法

详情生成可将 [`.env.example`](../../.env.example) 复制为 `.env` 后填写 API Key，然后在 `run.py` 顶部配置输入表、输出表、服务商和模板。默认输入为 `products.xlsx`，默认输出为 `products_output.xlsx`。

```powershell
.\venv\Scripts\python.exe login.py alibaba
.\venv\Scripts\python.exe run.py
.\venv\Scripts\python.exe image_collection.py --help
```

淘宝或天猫使用 `login.py taobao`。图片采集命令接受任务选品表和图片保存目录，更多选项可通过 `--help` 查看。

## Windows 打包和离线测试

```powershell
.\venv\Scripts\python.exe -m pip install -r requirements-build.txt
.\build_desktop.ps1
.\venv\Scripts\python.exe -B -m unittest discover -s tests -v
```

默认构建到 `dist/`。可用 `-OutputRoot` 另选项目内的构建目录，用 `-SkipZip` 只生成程序目录。回归测试使用本地样本和模拟接口。

当前使用方式和平台范围见仓库根目录的 [README](../../README.zh-CN.md) 与 [使用指南](../user-guide.zh-CN.md)。
