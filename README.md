# 来信

MyPaste extension `com.mypaste.mail` (version `1.1.10`).

在设置窗口里读收件箱：直接连接 IMAP（Gmail、QQ 邮箱、163、Outlook、iCloud 或自定义服务器）。Gmail 与 Outlook 可以在浏览器里登录，不用生成密码；其他邮箱用授权码。按来信、待读、通知、稍后、标星分类阅读，J K 翻阅、U 标已读、F 标星、S 稍后。在信件工具栏点「翻译」时逐段给出译文，原文分段经宿主代理发往 Google 翻译或 MyMemory，首选服务出错会自动改用另一个；没点过的信不会发往任何地方，译文不保存。授权码与登录令牌只存在扩展的私有目录里，信件正文只在打开时读取，列表缓存只存列表画得出的字段；这一版只读，不删除、移动或发送邮件。

This repository is an independent copy extracted from the former `mypaste-code-extensions` monorepo. It contains only this extension's tracked source files. The published `.mypaste-plugin` archives and marketplace index live in [`mypaste-extensions-catalog`](https://github.com/mypaste/mypaste-extensions-catalog).

## Build

The manifest plus `panel.html` and the Go program under `src/` make the package; the runtime binary is built per platform by the publisher (`python3 scripts/build-official.py` in the extensions working repository). The archive layout is `mypaste.plugin.json`, `panel.html` and `bin/<goos>/<goarch>/mail`.

## Tests

```sh
cd src && go test ./...
```
