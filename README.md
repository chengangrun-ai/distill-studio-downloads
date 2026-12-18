# 蒸馏 DISTILL 下载仓库

这里只放蒸馏 DISTILL 的正式版安装包、更新签名和更新清单，游客不需要登录 GitHub 就能下载。
本仓库不含任何源代码。

## 下载

- Windows 安装包（1.0.16）：https://github.com/chengangrun-ai/distill-studio-downloads/releases/download/v1.0.16/Distill-Setup-1.0.16-x64.exe
- 大小：4284635 字节
- SHA-256：`071c1207417b8ad696a5fda998920d142499243a8122c3bad1fba19d52aeb49a`

## 校验

下载后可以在 PowerShell 里核对大小和哈希：

```powershell
Get-Item .\Distill-Setup-1.0.16-x64.exe | Select-Object Length
Get-FileHash .\Distill-Setup-1.0.16-x64.exe -Algorithm SHA256
```

## 自动更新

- `Distill-Setup-1.0.16-x64.exe.sig` 是安装包的更新签名。
- `latest.json` 是更新清单，桌面端和自动更新服务会用到。

官网：https://distill-studio.pages.dev/
