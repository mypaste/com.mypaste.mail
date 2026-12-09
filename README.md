# 来信

MyPaste extension `com.mypaste.mail` (version `1.4.7`).

这个页面也列在 ⌘K 启动器里：输入 `>` 找到「来信」即可打开。

设置窗口里只有一个邮件页：「来信」（`Ctrl+Alt+M`）读收件箱，账户管理是同一窗口里的一景。设置窗口标题带的每一格都来自 `menus`，所以账户不另开一页——标题带只留「来信」，点设置面板的「管理」、空收件箱里的「添加邮箱」，或切换邮箱弹层的「管理邮箱账户…」都进入同一景，返回或 Esc 回到收件箱并当场重读列表。这一景拥有账户列表（测试、重新授权、编辑、移除）与表单，读信页的设置面板不随添加 / 修改表单一起变长。

在设置窗口里读收件箱：直接连接 IMAP（Gmail、QQ 邮箱、163、Outlook、iCloud 或自定义服务器）。Gmail 与 Outlook 可以在浏览器里登录，不用生成密码；其他邮箱用授权码。登录结束后，账户列表上方留下一行常驻的结果，写明哪个地址已登录，账户行显示「浏览器登录 · 已授权」；浏览器没有回到 MyPaste 时，把地址栏里的回环地址粘进表单再点「完成登录」，失败时表单保持打开并给出原因，可以直接重试。左侧轨道分两组：跨邮箱的「全部邮箱」，以及当前邮箱的「收件箱」架子（来信、待读、通知、稍后、标星）。按钮按内容定宽，所以不做弹性项的一行只贴着自己的标签；两组的行因此画成两种宽度。架子那组现在也独自成一列，与上面那组一样，两组画出同一个宽度，点开一封未读的信就在点击那一刻标为已读，「来信」「待读」「通知」的计数同步更新，进入一个分类时，列表取下当时的行，整个分类停留期间都留住：读信只让上面的计数当即变化，行不会在指针下消失，点开的那一行留在原位并高亮，直到按 Esc 收起信件或换到别的分类；J K 翻阅、U 标已读、F 标星、S 稍后。⌘ 或 Ctrl 点选一行多选，⇧ 点选补齐一段，⌘A 选中当前列表，X 选中正在读的那封；列表上方出现批量栏，右键任意一行打开同一组动作——标已读、标未读、标星、放入稍后、移动到其他文件夹。移动优先用服务器的 `MOVE`，没有就 `COPY` 后只对这几封发 `UID EXPUNGE`，两种都不支持的服务器直接拒绝。在信件工具栏点「翻译」时逐段给出译文，原文分段经宿主代理发往所选的翻译服务，首选服务出错会自动改用备用；没点过的信不会发往任何地方，译文不保存。

内置五个翻译服务，设置里挑首选（`prefs.translateService`）：

- Google 翻译（`translate.googleapis.com`）与 MyMemory（`api.mymemory.translated.net`），不用配置；
- B 站 Index-Translate（`index-translate.bilibili.com`），只做中文、英文、日文三者的互译，响应是 server-sent events；
- 任何 OpenAI 兼容服务（`{地址}/v1/chat/completions`）与任何 Anthropic 兼容服务（`{地址}/v1/messages`），地址、请求路径、模型与密钥都由你在 设置 › 扩展 › 来信 里填写：地址只填协议、主机与端口，请求路径留空就用这一族默认的路径，网关把接口放在别的前缀下时填自己的路径（以 `/` 开头，不带查询或片段）。

首选服务失败时，同一次请求里依次改用 Google、MyMemory；接不了目标方向的服务（Index-Translate 之外的语言对）直接跳过，不去问。兼容服务的地址声明为 `configuredHosts`，密钥是绑定该地址的 `secret`：宿主保存密钥、只把它加到发往那一个地址的请求上，扩展运行时与页面都读不到它。授权码与登录令牌只存在扩展的私有目录里，信件正文只在打开时读取，列表缓存只存列表画得出的字段；这一版不删除、不发送邮件，对服务器的写只有切换已读标记与在文件夹之间移动。一次刷新把新到的信整批取下来，最多 100 封；列表窗口里保留所有未读的，超过 100 封的其余新信按数量写明在页面上，不悄悄跳过。列表滚到底会接着载入更早的信（`older`），每次一页，窗口最多 200 封；列表末尾写明正在载入、到底了还是没取到（可以重试），下次收取至少保留已经滚到的深度。

带自己版式的信件作为独立文档画在沙箱 frame 里：浅色外观下这份文档借用页面的纸，没带背景的信读起来就是页面的一部分，而不是压在上面的一块白板；深色外观让它留在浅色纸上，并在外观切换时重画。信件里的图片直接画在正文里：随信携带的那张按部件声明的类型编码，浏览器自己就是解码器，每张都以 `data:` URI 交给页面、与正文共用同一条回答的预算，放不下的那张只留 alt 文字；远端图片由页面按它的 `http(s)` 地址自己加载——本包因此声明 `surface.network`，宿主只放宽这一个菜单页的策略到 `img-src data: http: https:`，`javascript:`、`file:` 等别的协议一律退回 alt 文字。两面都不大于一个标记的图片——项目符号、分隔线、追踪像素，常带着懒加载占位文字当 alt——就按标记本身画，不套卡片、不带说明；页面取不到的图片在原处写明，而不是只留发件人的 alt。

正文按邮件阅读器的版式排：一行约四十四个汉字、行高把一段收在一起，正文图按自己的比例铺满一栏而不套卡片。发件人用强调画出来的结构由页面从段落读出——只由一个链接构成的一行是它的「立即报名」这类动作，整段加粗的短段落是它的小标题；单独成行的图片标记并到它引出的那一段开头，那一段按悬挂缩进挂在标记下面。图片只按发件人给的尺寸画，不因外层收缩而缩成零宽。

This repository is an independent copy extracted from the former `mypaste-code-extensions` monorepo. It contains only this extension's tracked source files. The published `.mypaste-plugin` archives and marketplace index live in [`mypaste-extensions-catalog`](https://github.com/mypaste/mypaste-extensions-catalog).

## Build

The manifest plus `panel.html` and the Go program under `src/` make the package; the runtime binary is built per platform by the publisher (`python3 scripts/build-official.py` in the extensions working repository). The archive layout is `mypaste.plugin.json`, `panel.html` and `bin/<goos>/<goarch>/mail`.

## Tests

```sh
cd src && go test ./...
```

## 致谢

IMAP 按 RFC 3501（IMAP4rev1）实现：https://www.rfc-editor.org/rfc/rfc3501 。字符集与 HTML 解析使用 golang.org/x/text 与 golang.org/x/net（BSD-3-Clause）：https://pkg.go.dev/golang.org/x/text 、https://pkg.go.dev/golang.org/x/net 。翻译只在点「翻译」时请求 Google 翻译（https://translate.google.com）、MyMemory（https://mymemory.translated.net）与 B 站 Index-Translate（https://index-translate.bilibili.com）；OpenAI / Claude 兼容服务的地址由你在设置里填写。

窗口、主题与剪贴板由 MyPaste 宿主提供：https://github.com/mypaste 。
