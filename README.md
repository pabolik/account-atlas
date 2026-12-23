# account-atlas（九龙自用版）

基于开源项目 Ckxkx/account-atlas（GPL）改的自用版：记账号关系 + 密码保险箱（本地加密），加了扫已装应用、截图本地 OCR、批量输入。

- 数据默认只存手机本地；开 GitHub 同步时传的是加密密文（Gist），主密码不离开手机。
- 检查更新连本仓库的 version.json，下载走本仓库 Releases，不连原作者服务器。
- 每次发新版：固定同一把签名钥匙、versionCode 递增，才能覆盖安装不丢数据。
