# 代理配置详解（Clash / 小云朵 / ClashX）

## 为什么浏览器能用、终端却 403

终端（zsh/bash）和 Electron 桌面应用**不会自动继承 macOS 系统代理**。代理工具默认只接管浏览器流量，终端的请求会直连出去，撞上 Anthropic 的区域限制，返回：

```
API Error: 403 {"error":{"type":"forbidden","message":"Request not allowed"}}
```

所以"浏览器能开 claude.ai"完全不能说明终端能用。必须单独让终端走代理。

## 第一步：选对节点

在代理工具里把节点切到 **支持地区**：
- 美国 / 香港 / 日本 / 新加坡 任选其一
- **绝对不要用中国大陆节点**

某个节点不稳时，换同地区别的编号，或换到另一个支持地区。

## 第二步：开启系统代理 / 全局模式

- 只打开代理 App 本身**不够**，要打开"**系统代理**"开关。
- **规则模式（Rule）** 会按域名分流，可能把 `claude.ai` / `claude.com` 走了直连，导致反复 403 或授权回调失败。
- **反复失败时，切到「全局模式 / Global」**：强制所有流量走代理节点，绕开分流规则，往往一次解决。

## 第三步：查代理端口

不同工具端口不同，常见：
- Clash / ClashX：`7890`
- 小云朵：`7892`（在「基本配置 → 端口」里能看到）

找不到就：
1. 在工具的"端口设置 / 基本配置 / 通用"里找 HTTP / Mixed 端口（**记 HTTP 那个，不是 SOCKS**）。
2. 或用脚本探测最常见的几个端口（哪个返回数字状态码就是通的）：

```bash
for p in 7890 7891 7892 1087 8080; do
  echo -n "端口 $p: "
  curl -s -o /dev/null -w "%{http_code}\n" --proxy http://127.0.0.1:$p https://api.anthropic.com/v1/models 2>/dev/null || echo "不通"
done
```

返回 401 / 200 = 该端口通（401 正常，代理通了只是没带凭证）。全是"不通" = 代理没开或没开系统代理。

## 第四步：让终端走代理

在**当前终端窗口**（端口换成实际值）：

```bash
export HTTPS_PROXY=http://127.0.0.1:7892
export HTTP_PROXY=http://127.0.0.1:7892
```

> Claude Code **只支持 HTTP/HTTPS 代理，不支持 SOCKS**。

## 第五步：当场验证

```bash
curl -s -o /dev/null -w "走代理状态码: %{http_code}\n" https://api.anthropic.com/v1/models
```

- 401 / 200 → 通了，可以去 `claude` → `/login`
- 403 → 切全局模式 / 换节点，重跑此行
- 000 / 卡住 → 端口不对，回第三步

## 永久生效（避免每次重设）

`export` 只在当前窗口有效，关窗口即失效。写进 zsh 配置永久生效：

```bash
echo 'export HTTPS_PROXY=http://127.0.0.1:7892' >> ~/.zshrc
echo 'export HTTP_PROXY=http://127.0.0.1:7892' >> ~/.zshrc
source ~/.zshrc
```

新开窗口跑 `echo $HTTPS_PROXY`，能显示出端口即成功。

> 用 bash 的用户改 `~/.bashrc`；用 fish 的改对应配置。前提仍是代理工具开着、节点正确、端口一致。

## git 推送也要走代理

`git push` 到 GitHub 同样默认不走代理。配好上面的环境变量后，git 通常能跟着走。若仍超时，可单独给 git 设代理：

```bash
git config --global http.proxy http://127.0.0.1:7892
git config --global https.proxy http://127.0.0.1:7892
```

不想全局设也可只对 github 设，或用 SSH 方式推送。
