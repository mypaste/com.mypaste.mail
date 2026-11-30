# 来信

MyPaste extension `com.mypaste.mail` (version `1.1.15`).

在设置窗口里读收件箱：直接连接 IMAP（Gmail、QQ 邮箱、163、Outlook、iCloud 或自定义服务器）。Gmail 与 Outlook 可以在浏览器里登录，不用生成密码；其他邮箱用授权码。按来信、待读、通知、稍后、标星分类阅读，J K 翻阅、U 标已读、F 标星、S 稍后。在信件工具栏点「翻译」时逐段给出译文，原文分段经宿主代理发往所选的翻译服务，首选服务出错会自动改用备用；没点过的信不会发往任何地方，译文不保存。

内置五个翻译服务，设置里挑首选（`prefs.translateService`）：

- Google 翻译（`translate.googleapis.com`）与 MyMemory（`api.mymemory.translated.net`），不用配置；
- B 站 Index-Translate（`index-translate.bilibili.com`），只做中文、英文、日文三者的互译，响应是 server-sent events；
- 任何 OpenAI 兼容服务（`{地址}/v1/chat/completions`）与任何 Anthropic 兼容服务（`{地址}/v1/messages`），地址、请求路径、模型与密钥都由你在 设置 › 扩展 › 来信 里填写：地址只填协议、主机与端口，请求路径留空就用这一族默认的路径，网关把接口放在别的前缀下时填自己的路径（以 `/` 开头，不带查询或片段）。

首选服务失败时，同一次请求里依次改用 Google、MyMemory；接不了目标方向的服务（Index-Translate 之外的语言对）直接跳过，不去问。兼容服务的地址声明为 `configuredHosts`，密钥是绑定该地址的 `secret`：宿主保存密钥、只把它加到发往那一个地址的请求上，扩展运行时与页面都读不到它。授权码与登录令牌只存在扩展的私有目录里，信件正文只在打开时读取，列表缓存只存列表画得出的字段；这一版只读，不删除、移动或发送邮件。

信件里的图片直接画在正文里：随信携带的那张按部件声明的类型编码，浏览器自己就是解码器，每张都以 `data:` URI 交给页面、与正文共用同一条回答的预算，放不下的那张只留 alt 文字；远端图片由页面按它的 `http(s)` 地址自己加载——本包因此声明 `surface.network`，宿主只放宽这一个菜单页的策略到 `img-src data: http: https:`，`javascript:`、`file:` 等别的协议一律退回 alt 文字。两面都不大于一个标记的图片——项目符号、分隔线、追踪像素，常带着懒加载占位文字当 alt——就按标记本身画，不套卡片、不带说明；页面取不到的图片在原处写明，而不是只留发件人的 alt。

This repository is an independent copy extracted from the former `mypaste-code-extensions` monorepo. It contains only this extension's tracked source files. The published `.mypaste-plugin` archives and marketplace index live in [`mypaste-extensions-catalog`](https://github.com/mypaste/mypaste-extensions-catalog).

## Build

The manifest plus `panel.html` and the Go program under `src/` make the package; the runtime binary is built per platform by the publisher (`python3 scripts/build-official.py` in the extensions working repository). The archive layout is `mypaste.plugin.json`, `panel.html` and `bin/<goos>/<goarch>/mail`.

## Tests

```sh
cd src && go test ./...
```
