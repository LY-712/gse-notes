# 推送到 GitHub

仓库名：**`生成式软件工程-蒋炎岩老师`**

这个文件夹已经是一个**完整的本地 git 仓库**（已 `git init` 并完成首次提交），只差连远端。

> 关于中文仓库名：GitHub 完全支持，网页上会正常显示中文；只是在终端里粘贴时 URL 可能被转义成
> `%E7%94%9F%E6%88%90%E5%BC%8F...` 的形式，两者等价，`git` 都能识别。
> 若某个 CI 或脚本对非 ASCII 路径敏感，可另建一个 ASCII 镜像（如 `gse-notes`）指向同一份代码。

## 为什么没有直接帮你建仓

整理这份笔记的机器上：

- `github.com` / `api.github.com` 在 hosts 里被指向 `127.0.0.1`（本机原有的屏蔽规则）；
- 并且 shell 侧的 TLS 被沙箱拦截，`git ls-remote` 会报 `schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS`；
- 没有 `gh` CLI，也没有任何 GitHub 凭据。

所以**远端仓库需要你在有 GitHub 访问能力的环境里建**。内容和提交都已就绪，下面三选一。

---

## 方案 A · 网页建仓 + 命令行推送（推荐）

1. 打开 <https://github.com/new>，仓库名填 `生成式软件工程-蒋炎岩老师`，**不要**勾选 "Add a README / .gitignore / license"（保持空仓库）。
2. 在该文件夹里执行：

```powershell
cd "C:\Users\14478\Desktop\生成式软件工程\生成式软件工程-蒋炎岩老师"
git remote add origin https://github.com/<你的用户名>/生成式软件工程-蒋炎岩老师.git
git branch -M main
git push -u origin main
```

3. 建议的仓库设置：
   - Description：`南大《生成式软件工程》（蒋炎岩）知识点笔记：每讲的知识点、逻辑关系、自测题与参考答案`
   - Topics：`software-engineering`、`nju`、`llm`、`ai-agent`、`notes`、`vibe-coding`
   - 若不想公开：建 Private repo，推送命令完全相同。

> 如果 `git push` 报 URL 格式错误，改用转义写法设置 origin：
> `git remote set-url origin https://github.com/<用户名>/%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B-%E8%92%8B%E7%82%8E%E5%B2%A9%E8%80%81%E5%B8%88.git`

## 方案 B · GitHub Desktop

打开 GitHub Desktop → `File → Add local repository` → 选这个 `生成式软件工程-蒋炎岩老师` 文件夹 → 点 `Publish repository` → 仓库名填 `生成式软件工程-蒋炎岩老师` → 决定是否勾选 "Keep this code private" → Publish。

## 方案 C · gh CLI

```powershell
cd "C:\Users\14478\Desktop\生成式软件工程\生成式软件工程-蒋炎岩老师"
gh auth login
gh repo create "生成式软件工程-蒋炎岩老师" --public --source=. --remote=origin --push --description "南大《生成式软件工程》知识点笔记"
```

---

## 如果想让这台机器本身能推

需要同时满足两件事，且都超出当前会话的权限：

1. **改 hosts**：以管理员身份编辑 `C:\Windows\System32\drivers\etc\hosts`，注释掉 `127.0.0.1 github.com`、`127.0.0.1 api.github.com` 等行（这些是你的环境里**有意加的屏蔽规则**，不要在没弄清来源前删除，建议先备份）。
2. **让 TLS 可用**：沙箱内进程访问不了凭据库，需在**非沙箱**的普通终端里执行 `git`，并视网络情况配置代理，例如：

```powershell
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890
```

验证：`git ls-remote https://github.com/<用户名>/生成式软件工程-蒋炎岩老师.git` 能列出 ref 即通。

> 提醒：改 hosts 与设全局代理都会影响整机网络行为，属于你自己的环境决策；本仓库内容不依赖任何代理即可阅读。

---

## 后续更新

```powershell
cd "C:\Users\14478\Desktop\生成式软件工程\生成式软件工程-蒋炎岩老师"
git add .
git commit -m "docs: 整理第 02 讲 提示词工程"
git push
```
