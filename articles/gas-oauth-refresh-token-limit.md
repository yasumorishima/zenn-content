---
title: "GAS の承認切れが続いたので、Google の OAuth の上限を公式文書で調べた"
emoji: "🔑"
type: "tech"
topics: ["googleappsscript", "gas", "oauth", "googlecloud", "googleworkspace"]
published: false
---

1 つの Google アカウントで、複数の Google Apps Script（GAS）を、1 つの標準の Google Cloud プロジェクト（以下、標準プロジェクト）につないで動かしています。その中の Web アプリで、承認が切れるようになりました。1 本を承認し直すと、今度は別の 1 本が切れます。

同じアカウントには、標準プロジェクトにつないでいない GAS もたくさんあります。こちらでは承認切れは起きていません。

原因を Google の公式文書で調べた記録です。引用は 2026 年 12 月 2 日に読んだ英語版のページからです。

## Google の OAuth の文書に書いてあること

アプリを承認すると、そのアプリ（OAuth クライアント）とアカウントの組に「リフレッシュトークン」が発行されます。アプリは誰も操作していないときでも、このトークンを使ってアクセスし続けられます。OAuth クライアントは、Google Cloud プロジェクトの中で作られるものです。

[Using OAuth 2.0 to Access Google APIs](https://developers.google.com/identity/protocols/oauth2) の「Refresh token expiration」には、このトークンの数の上限が 2 つ書かれています。

1 つめは、**クライアントごとに 1 アカウント 100 個**です。

> There is currently a limit of 100 refresh tokens per Google Account per OAuth 2.0 client ID. If the limit is reached, creating a new refresh token automatically invalidates the oldest refresh token without warning.

2 つめは、**すべてのクライアントを合わせたアカウント全体の上限**です。数字は公開されていません。

> There is also a larger limit on the total number of refresh tokens a user account or service account can have across all clients. Most normal users won't exceed this limit but a developer's account used to test an implementation might.

全体の上限を超えたときは、古いトークンから使えなくなります（[Using OAuth 2.0 for Web Server Applications](https://developers.google.com/identity/protocols/oauth2/web-server)）。

> If your application requests too many refresh tokens, it may run into these limits, in which case older refresh tokens will stop working.

```mermaid
flowchart LR
  A["新しいクライアントを承認"] --> B["リフレッシュトークンが 1 つ増える"]
  B --> C{"アカウント全体の上限を<br/>超えたか"}
  C -->|超えていない| D["何も起きない"]
  C -->|超えた| E["古いトークンから<br/>使えなくなる"]
  E --> F["前に承認したクライアントが<br/>承認エラーで止まる"]
```

回避策として、次の一文があります。

> If you need to authorize multiple programs, machines, or devices, one workaround is to limit the number of clients that you authorize per Google Account to 15 or 20.

1 つの Google アカウントで承認する OAuth クライアントを 15〜20 個に抑える、というものです。15〜20 を超えたら必ず切れる、という上限ではありません。同じ節には「Workspace の管理者なら、管理者権限を持つユーザーを増やし、一部のクライアントはそちらで承認する」という方法も書かれています。

## Apps Script の文書に書いてあること

[Google Cloud projects](https://developers.google.com/apps-script/guides/cloud-platform-projects) に、標準プロジェクトについて次のことが書かれています。

- 標準プロジェクトにつないでいない GAS には、裏で Cloud プロジェクトが作られる（「When you create an Apps Script project, it creates a default Cloud project that operates in the background.」）
- 複数の GAS が、同じ標準プロジェクトを使える（「Multiple script projects and other apps can share the same standard project.」）
- 標準プロジェクトの GAS を承認するとき、画面にはスクリプト名でなくプロジェクト名が出る（「the Cloud project name is used to identify the script (not the script project name)」）
- 標準プロジェクトへ切り替えると、承認のやり直しが要ることがある（「Switching later can cause complications, like requiring your users to re-authorize.」）
- 標準プロジェクトへ切り替えたあと、元のプロジェクトには戻せない（「you can't switch back to use a default project」）

## 公式文書に書いていないこと

読んだ範囲では、次のことは見つかりませんでした。

- GAS の承認が、上の OAuth の上限にどう数えられるか。標準プロジェクトにつないだ GAS も、つないでいない GAS も、どちらも書かれていません
- 同じ標準プロジェクトにつないだ複数の GAS が、1 つの OAuth クライアントを共有するのか、スクリプトごとに別なのか
- アカウント全体の上限の数字と、上限まであといくつかを確かめる方法

## 今回の件で言えること

- 「1 本承認し直すと、別の 1 本が切れる」という症状は、OAuth の上限の説明と矛盾しません。ただ、標準プロジェクトの GAS の承認切れがこの上限によるものだと示す公式の記述はありません。原因の候補の 1 つ、というところまでです
- 標準プロジェクトにつないでいない GAS は、15〜20 本よりずっと多く使っていても承認が切れていません。15〜20 個の目安を、GAS 全部にそのまま当てはめることはできません
- 確かめる手がかりは、[Google アカウントのサードパーティ接続の画面](https://myaccount.google.com/connections)です。承認済みのクライアントが並ぶので、標準プロジェクトの GAS がプロジェクト名の 1 件にまとまっているのか、スクリプトごとに分かれているのかを見ます

## まとめ

- Google の OAuth には、クライアントごと（100 個）とアカウント全体（数字は非公開）のリフレッシュトークンの上限があり、回避策として「1 つのアカウントで承認する OAuth クライアントを 15〜20 個に抑える」と書かれていました
- Apps Script の文書には、GAS の承認がこの上限にどう数えられるかは書かれていませんでした
- 標準プロジェクトの Web アプリで起きた承認切れの原因は、公式文書だけでは確定できませんでした
