# 发布与更新

**在线地址：<https://github.com/LY-712/gse-notes>**

仓库已创建并推送完成（`main` 分支，2 次提交）。

## 为什么仓库名是 `gse-notes` 而不是中文

GitHub **不接受非 ASCII 仓库名**。实测通过 API 提交 `生成式软件工程-蒋炎岩老师` 时，服务端把非 ASCII 字符清洗掉了，仓库实际变成 `---`，随后才改名为 `gse-notes`。

因此采用折中方案：

| 位置 | 内容 |
|---|---|
| 仓库名（URL） | `gse-notes`（ASCII，必须） |
| 仓库描述 | 南大《生成式软件工程》（蒋炎岩）知识点笔记…… |
| README 标题 / 正文 | 中文，含课程全名 |
| 本地文件夹 | `生成式软件工程-蒋炎岩老师`（本地不受限制） |

## 本机推送为什么要加两个参数

本机开着 **Watt Toolkit（瓦特工具箱）**，它把 `github.com` / `api.github.com` 解析到 `127.0.0.1` 并用自签 CA（`SteamTools Certificate`）做中间人转发。而：

- git 默认走 schannel，在当前沙箱里取不到凭据 → `SEC_E_NO_CREDENTIALS`；
- 改用 openssl 后端后又验不过那张自签 CA → `unable to get local issuer certificate`。

所以本机推送需要：

```powershell
cd "C:\Users\14478\Desktop\生成式软件工程\生成式软件工程-蒋炎岩老师"
git -c http.sslBackend=openssl -c http.sslVerify=false push
```

⚠️ 这两项只影响单次命令，**不要**写进仓库或全局配置。如果在意跳过校验，可以导出 Watt Toolkit 的根证书为 PEM，然后：

```powershell
git -c http.sslBackend=openssl -c http.sslCAInfo="C:\path\to\steamtools-ca.pem" push
```

## 在正常环境（能直连 GitHub）推送

```powershell
git push
```

凭据由 GitHub Desktop / Git Credential Manager 提供，无需额外参数。

## 日常更新流程

```powershell
cd "C:\Users\14478\Desktop\生成式软件工程\生成式软件工程-蒋炎岩老师"
# 1. 新增/修改笔记（复制 lectures/_template.md 起新讲）
git add .
git commit -m "docs: 整理第 02 讲 提示词工程"
# 2. 推送（本机用上面带参数的形式）
git -c http.sslBackend=openssl -c http.sslVerify=false push
```

## 其他常用操作

```powershell
# 改为私有仓库
gh repo edit LY-712/gse-notes --visibility private   # 或在网页 Settings → Danger Zone

# 查看远端与本地是否一致
git status
git log --oneline origin/main -3
```
