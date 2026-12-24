# FastGitHub

基于 [dotnetcore/FastGithub](https://github.com/dotnetcore/FastGithub) v2.1.5 的 GitHub 加速工具（Windows x64）。
本项目移除了界面中的“打赏”页签及 `reward.png` 资源，其余功能与上游一致。

> **声明**：原作者已删除 GitHub 仓库，本项目仅作搬运与备份，我们只是大自然的搬运工。仅供学习交流使用，请勿用于商业用途。

## 直接运行

程序已预编译并放在 `publish/fastgithub_win-x64/` 目录，无需自行编译，直接进入该目录运行即可：

1. 双击 `publish/fastgithub_win-x64/FastGithub.UI.exe`（需要管理员权限，弹出 UAC 请选择“是”），托盘会出现图标并自动拉起 `fastgithub.exe`。
2. 或右键以管理员身份运行同目录下的 `fastgithub.exe`（控制台模式）。
3. 安装为 Windows 服务：`fastgithub.exe start`，卸载：`fastgithub.exe stop`。

`appsettings/` 与 `dnscrypt-proxy/` 目录需与可执行文件放在一起，不能单独移动 exe。

## 自己编译

环境：.NET SDK（项目目标框架为 net7.0，已通过 NuGet 还原对应引用包与运行时包）。

```bash
dotnet publish FastGithub/FastGithub.csproj -c Release -r win-x64 --self-contained true \
  -p:PublishSingleFile=true -p:PublishTrimmed=true -p:EnableCompressionInSingleFile=true \
  -o publish/fastgithub_win-x64
dotnet build FastGithub.UI/FastGithub.UI.csproj -c Release
cp FastGithub.UI/bin/Release/net45/win-x64/FastGithub.UI.exe publish/fastgithub_win-x64/
```

## 说明

- FastGithub 不具备“翻墙”功能，仅针对 GitHub 及相关域名的 DNS 污染、解析缓慢、TLS SNI 干扰、资源加载失败等问题做本地加速。
- 首次运行会在 `cacert/` 生成自签名 CA 证书并安装到系统“受信任的根证书颁发机构”，请勿泄露该目录中的私钥。
- 若与其他代理软件同时开启会产生冲突，请先关闭其他系统代理。
