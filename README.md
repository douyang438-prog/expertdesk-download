# 专家工作台 · 安装包下载镜像

这里只存放「专家工作台」桌面客户端的安装包，用作官网下载的高速镜像，不含任何源代码。

- 每个版本在 [Releases](../../releases) 里，文件与官网完全一致（同步时逐一核对官网公布的 SHA-256）。
- 客户端自动更新时会同时从官网和这里分段下载，下载完成后再核对 SHA-256 与数字签名，校验不通过不会安装。
- 最新版本与安装说明请以官网为准。

## 自己核对安装包

```bash
# macOS / Linux
shasum -a 256 ExpertDesk-Setup-x.y.z.exe
# Windows PowerShell
Get-FileHash .\ExpertDesk-Setup-x.y.z.exe -Algorithm SHA256
```

结果应与官网下载中心显示的 SHA-256 一致。
