---
title: "GAS を標準の GCP プロジェクトにつないだら承認切れが続いたので、公式文書で原因を調べた"
emoji: "🔑"
type: "tech"
topics: ["googleappsscript", "gas", "oauth", "googlecloud", "googleworkspace"]
published: true
---

Google Apps Script（GAS）は、ふつうに作ると Google Cloud（GCP）のプロジェクトを意識しません。GAS が裏で自動のプロジェクト（デフォルトのプロジェクト）を作って使うからです。

ログを Cloud コンソールで見たいなどの理由で、自分で作った GCP プロジェクト（標準のプロジェクト）に GAS をつなぐこともできます。GAS の「プロジェクトの設定」で、GCP プロジェクトの番号を入れる操作です。

複数の GAS を、1 つの標準のプロジェクトに順につないだところ、つないだ GAS の Web アプリで承認が切れるようになりました。1 本を承認し直すと、今度は別の 1 本が切れます。標準のプロジェクトにつないでいない GAS では、承認切れは起きていません。

原因を Google の公式文書で調べた記録です。引用は 2026 年 12 月 2 日に読んだ英語版のページからです。

## 標準のプロジェクトへつなぐと、そのプロジェクトの既存の承認もやり直しになる

GAS の公式文書 [Google Cloud projects](https://developers.google.com/apps-script/guides/cloud-platform-projects) の「Effects of switching to a different standard Cloud project」に、GAS をデフォルトのプロジェクトから、または別の標準のプロジェクトへ切り替えたとき（「If you switch your script from a default project or to a different standard project」）に起きることが書かれています。

> All users who have previously authorized the script must re-authorize. In most cases, all users who have previously authorized apps associated with the new project must also re-authorize.

1 つめの文は、つないだ GAS 自身の承認がやり直しになる、ということです。

2 つめの文は、**つなぎ先のプロジェクトにすでに結びついているアプリを承認していた人も、多くの場合やり直しになる**、ということです。

これを今回の手順に当てはめると、次のようになります。

```mermaid
flowchart TB
  A["GAS 1 を標準のプロジェクトへつなぐ"] --> A2["GAS 1 を承認し直す"]
  A2 --> B["GAS 2 を同じプロジェクトへつなぐ"]
  B --> B2["GAS 2 の承認がやり直し<br/>＋ 多くの場合 GAS 1 もやり直し"]
  B2 --> C["GAS 3 を同じプロジェクトへつなぐ"]
  C --> C2["GAS 3 の承認がやり直し<br/>＋ 多くの場合 GAS 1・2 もやり直し"]
```

1 本ずつつないでいくと、つなぐたびに、すでにつないだ GAS の承認も多くの場合やり直しになる、と読めます。つないでいる途中で承認切れが続いたことは、これで説明できます。

ただ、「1 本を承認し直すと、別の 1 本が切れる」ことまでは、この公式の記述には書かれていません。こちらに近いのは、次の節の開発者フォーラムの報告です。

同じ節には、次のことも書かれています。

> You can't switch a script back to a default project. Apps Script deletes default projects after you set the script to use a standard project.

標準のプロジェクトへつないだ GAS は、デフォルトのプロジェクトには戻せません。

## 同じ GCP プロジェクトのクライアントは、トークンが連動するという報告

承認に使われる OAuth クライアントについて、Google の [OAuth 2.0 Policies](https://developers.google.com/identity/protocols/oauth2/policies) には次のように書かれています。

> If you use Apps Script, OAuth clients are automatically created on your behalf, and you are still subject to the policies on this page.

GAS では、OAuth クライアントは自分で作らなくても自動で作られます。標準のプロジェクトにつないだ GAS が、そのプロジェクトの中でクライアントを 1 つ共有するのか、GAS ごとに別なのかは、読んだ範囲の公式文書には書かれていませんでした。

公式文書ではありませんが、Google の開発者フォーラムに、今回の症状に近い報告がありました。

https://discuss.google.dev/t/multiple-oauth-clients-in-the-same-google-cloud-project-revoking-each-others-token/293608

2025 年 12 月の投稿「Multiple OAuth clients in the same Google Cloud project revoking each other's token」です。

- 投稿者は、GAS で作った Gmail アドオンを GCP プロジェクトにつないでいました。そのプロジェクトには OAuth クライアントが 2 つありました。1 つは GAS 用に自動で作られたもの（「the auto generated client to be used by the App Script project」）、もう 1 つは自社のサーバーが使うものです
- サーバー側のトークンを取り消すと、GAS 側のトークンも無効になりました
- 直せたのは、GCP プロジェクトを 2 つに分け、それぞれに OAuth クライアントと同意画面を持たせたときだけだった、とのことです

これへの回答（回答者に Google の社員の印は見当たりませんでした）は、次のとおりです。

> Yes, this is expected when multiple OAuth clients in the same Cloud project share the same OAuth consent screen and scopes for the same Google account. Tokens are tied to the user’s grant for that project, not strictly to the individual client ID, so revoking one grant will invalidate all tokens issued under that consent for the user.

同じ Cloud プロジェクトで、同じ同意画面とスコープを使うクライアントは、トークンがクライアントごとではなく、そのプロジェクトへの承認に結びつく、という説明です。切り離したいなら、同意画面を分ける、つまりプロジェクトを分けるのがふつうのやり方だ、とも書かれています。

今回は、複数の GAS を 1 つの標準のプロジェクトにつなぎ、同意画面も 1 つです。この回答のとおりなら、1 本の承認のし直しが同じプロジェクトのほかの GAS のトークンに響くことはありえます。ただし、公式文書では確かめられていません。

## Google の OAuth 全体の上限（参考）

Google の OAuth の説明 [Using OAuth 2.0 to Access Google APIs](https://developers.google.com/identity/protocols/oauth2) の「Refresh token expiration」には、リフレッシュトークンの数に上限があることも書かれています。クライアントごとに 1 アカウント 100 個で、ほかにアカウント全体の上限があります（数字は書かれていません）。回避策として「1 つのアカウントで承認するクライアントを 15〜20 個に抑える」とあります。

> If you need to authorize multiple programs, machines, or devices, one workaround is to limit the number of clients that you authorize per Google Account to 15 or 20.

これは OAuth 全体の話で、GAS の文書には出てきません。デフォルトのプロジェクトの GAS が 15〜20 本より多くても承認は切れていないので、今回の原因としては、上の「標準のプロジェクトへつなぐと既存の承認もやり直しになる」のほうが直接当てはまると考えています。

## 今回の件で分かったこと

- 標準のプロジェクトへ GAS をつなぐと、その GAS の承認はやり直しになります。多くの場合、そのプロジェクトにすでにつないだ GAS の承認もやり直しになります（公式文書の記述）
- 複数の GAS を 1 本ずつ同じプロジェクトへつなぐと、つなぐたびに、多くの場合、前につないだ GAS の承認もやり直しになる、と読みました。あとから同じプロジェクトに GAS を足したときも同じです
- 同じプロジェクトの OAuth クライアントは、トークンがプロジェクトへの承認に結びついて連動する、という報告が開発者フォーラムにあります。切り離すならプロジェクトを分ける、という回答でした（公式文書ではありません）
- つないだ GAS は、デフォルトのプロジェクトには戻せません（公式文書の記述）
