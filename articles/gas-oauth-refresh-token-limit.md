---
title: "GAS を標準の GCP プロジェクトにつないだら承認切れが続いたので、原因と数の管理のしかたを調べた"
emoji: "🔑"
type: "tech"
topics: ["googleappsscript", "gas", "oauth", "googlecloud", "googleworkspace"]
published: true
---

Google Apps Script（GAS）は、ふつうに作ると Google Cloud（GCP）のプロジェクトを意識しません。GAS が裏で自動のプロジェクト（デフォルトのプロジェクト）を作って使うからです。

ログを Cloud コンソールで見たいなどの理由で、自分で作った GCP プロジェクト（標準のプロジェクト）に GAS をつなぐこともできます。GAS の「プロジェクトの設定」で、GCP プロジェクトの番号を入れる操作です。

複数の GAS を 1 つの標準のプロジェクトにつないで使っていたところ、承認したものがある数まで増えたあたりで、Web アプリの承認が切れるようになりました。1 本を承認し直すと、今度は別の 1 本が切れます。

原因と、どうやって数を管理するかを、Google の公式文書で調べた記録です。引用は 2026 年 12 月 2 日に読んだ英語版のページからです。

## 原因：1 つのアカウントで承認できる数には上限がある

アプリ（OAuth クライアント）を承認すると、そのクライアントとアカウントの組に「リフレッシュトークン」が発行されます。アプリは誰も操作していないときでも、このトークンを使ってアクセスし続けます。

Google の OAuth の説明 [Using OAuth 2.0 to Access Google APIs](https://developers.google.com/identity/protocols/oauth2) の「Refresh token expiration」に、このトークンの数の上限が書かれています。

クライアントごとには、1 アカウント 100 個までです。

> There is currently a limit of 100 refresh tokens per Google Account per OAuth 2.0 client ID. If the limit is reached, creating a new refresh token automatically invalidates the oldest refresh token without warning.

それとは別に、すべてのクライアントを合わせたアカウント全体の上限があります。数字は書かれていません。ふつうのユーザーは超えないが、開発者のアカウントは超えうる、と書かれています。

> There is also a larger limit on the total number of refresh tokens a user account or service account can have across all clients. Most normal users won't exceed this limit but a developer's account used to test an implementation might.

上限を超えると、古いトークンから使えなくなります（[Using OAuth 2.0 for Web Server Applications](https://developers.google.com/identity/protocols/oauth2/web-server)）。

> If your application requests too many refresh tokens, it may run into these limits, in which case older refresh tokens will stop working.

```mermaid
flowchart LR
  A["新しく承認する"] --> B["リフレッシュトークンが 1 つ増える"]
  B --> C{"上限を超えたか"}
  C -->|超えていない| D["何も起きない"]
  C -->|超えた| E["古いトークンから<br/>使えなくなる"]
  E --> F["前に承認した GAS が<br/>承認エラーで止まる"]
```

「1 本を承認し直すと、別の 1 本が切れる」のは、この動きで説明できます。承認し直した 1 本のトークンが増え、押し出された古いトークンの GAS が止まります。

そして、対策として書かれているのは次の一文です。

> If you need to authorize multiple programs, machines, or devices, one workaround is to limit the number of clients that you authorize per Google Account to 15 or 20.

**1 つの Google アカウントで承認するクライアントを 15〜20 個に抑える。** 上限そのものを引き上げる方法は書かれていないので、数を抑えるしかありません。

同じ節には、もう 1 つ「Workspace の管理者なら、管理者権限を持つユーザーを増やし、一部のクライアントはそちらで承認する」とも書かれています。承認を別のアカウントに分ける方法ですが、管理者権限が要ります。

## 標準のプロジェクトにつなぐと、承認の数が増えやすい

GAS では、OAuth クライアントは自動で作られます（[OAuth 2.0 Policies](https://developers.google.com/identity/protocols/oauth2/policies)）。

> If you use Apps Script, OAuth clients are automatically created on your behalf, and you are still subject to the policies on this page.

そして、標準のプロジェクトへ GAS をつなぐと、承認のやり直しが起きます。GAS の公式文書 [Google Cloud projects](https://developers.google.com/apps-script/guides/cloud-platform-projects) の「Effects of switching to a different standard Cloud project」には、次のように書かれています。

> All users who have previously authorized the script must re-authorize. In most cases, all users who have previously authorized apps associated with the new project must also re-authorize.

つないだ GAS 自身に加えて、多くの場合、そのプロジェクトにすでにつないだ GAS も承認のやり直しになります。1 本ずつつなぐたびに承認し直すことになり、そのたびにトークンが増えていきます。

また、Google の開発者フォーラムに、同じ GCP プロジェクトのクライアントについての報告があります（公式文書ではありません）。

https://discuss.google.dev/t/multiple-oauth-clients-in-the-same-google-cloud-project-revoking-each-others-token/293608

2025 年 12 月の投稿です。GAS で作った Gmail アドオンの GCP プロジェクトに、GAS 用に自動で作られたクライアント（「the auto generated client to be used by the App Script project」）と、自社のサーバー用のクライアントの 2 つがありました。サーバー側のトークンを取り消すと、GAS 側のトークンも無効になった、という報告です。回答（回答者に Google の社員の印は見当たりませんでした）は次のとおりです。

> Yes, this is expected when multiple OAuth clients in the same Cloud project share the same OAuth consent screen and scopes for the same Google account. Tokens are tied to the user’s grant for that project, not strictly to the individual client ID, so revoking one grant will invalidate all tokens issued under that consent for the user.

同じプロジェクト・同じ同意画面のクライアントは、トークンがプロジェクトへの承認に結びついて連動する、切り離すならプロジェクトを分ける、という説明です。標準のプロジェクトに GAS をまとめると、1 本の承認がほかの GAS に響きやすいことになります。

## 承認するクライアントの数を管理する

ここからが本題です。15〜20 個に抑えるために、どう数え、どう減らし、どう増やさないかです。公式文書に書かれていることと、そこから自分で決めたことを分けて書きます。

### 1. 数える

公式に書かれている確認先は、Google アカウントの接続の画面です。ユーザーはここで承認を見て取り消せます（[Using OAuth 2.0 for Web Server Applications](https://developers.google.com/identity/protocols/oauth2/web-server) の「Token revocation」：「A user can revoke access by visiting Account Settings.」）。

- [サードパーティ接続の画面](https://myaccount.google.com/connections)を開き、承認済みのクライアントを数える
- 標準のプロジェクトにつないだ GAS は、承認の画面でプロジェクト名で表示される（「the Cloud project name is used to identify the script (not the script project name)」）。接続の画面で、プロジェクト名の 1 件にまとまっているか、GAS ごとに分かれているかも見る
- 標準のプロジェクト側は、Cloud コンソールの「API とサービス」→「認証情報」で OAuth クライアントを数える（上のフォーラムの投稿では、GAS 用に自動で作られたクライアントがプロジェクトの中にありました）

### 2. 減らす

- 使っていないクライアントの承認を、接続の画面から取り消す。取り消したものは、次に使うときにまた承認が要る
- 標準のプロジェクトの GAS がプロジェクト名の 1 件にまとまって見えるなら、それを取り消すと同じプロジェクトの GAS が全部止まるはずなので、取り消す前に何がまとまっているかを確かめる

### 3. 増やさない

- 新しい処理は、新しい GAS を作らずに既存の GAS に足す。時間主導トリガーで動くだけの処理なら、既存の GAS に関数とトリガーを足せばよい（トリガーは 1 ユーザー・1 スクリプトあたり 20 個まで・[Quotas for Google Services](https://developers.google.com/apps-script/guides/services/quotas)）
- Web アプリは、`doGet(e)` に渡ってくる URL のパラメータ（[Web Apps](https://developers.google.com/apps-script/guides/web) の「Request parameters」）で画面を出し分ければ、1 つのデプロイで複数の画面を出せる

```javascript
function doGet(e) {
  // エディタから実行すると e が渡らないので、無いときも動くようにしておく
  const app = (e && e.parameter && e.parameter.app) || 'top';
  switch (app) {
    case 'report': return HtmlService.createHtmlOutputFromFile('report');
    case 'form':   return HtmlService.createHtmlOutputFromFile('form');
    default:       return HtmlService.createHtmlOutputFromFile('top');
  }
}
```

  新しい画面は `…/exec?app=report` のような URL で配る。すでに配っている URL は変えられないので、既存の Web アプリはそのまま残す。1 つのデプロイにまとめた画面は、「次のユーザーとして実行」と「アクセスできるユーザー」の設定が全部同じになる

- 標準のプロジェクトに GAS を足すと、既存の GAS も多くの場合承認のやり直しになる（上の公式文書）。足すなら、まとめて足して、まとめて承認し直す
- 必要のない承認のやり直しをしない。100 個の上限の文が「creating a new refresh token」と書いているので、承認するたびにトークンが 1 つ増えると読んでいる

### 4. 台帳で管理する

接続の画面では、何のためのクライアントか、最後にいつ使ったか、上限まであといくつかは分かりません。そこで、自分で一覧をつけることにしました。

- 承認したクライアント（GAS）を一覧にする。名前・何のためか・最後に使った日
- 新しく承認する前に一覧を見て、15〜20 個を超えないかを確かめる
- 超えそうなら、新しく作らずに既存の GAS に足すか、使っていないものを取り消してから承認する
- ときどき接続の画面を開き、一覧と数が合っているかを見る

## 公式文書に書いていないこと

- アカウント全体の上限の数字と、上限まであといくつかを確かめる方法
- 同じ標準のプロジェクトにつないだ複数の GAS が、1 つの OAuth クライアントを共有するのか、GAS ごとに別なのか

## まとめ

- Google の OAuth では、1 つのアカウントで持てるリフレッシュトークンの数に上限があり、超えると古いものから使えなくなります。承認し直すと別の GAS が切れるのは、この動きです
- 公式の対策は「1 つの Google アカウントで承認するクライアントを 15〜20 個に抑える」ことで、上限を引き上げる方法は書かれていません
- 標準のプロジェクトにつなぐと承認のやり直しが起き、同じプロジェクトのクライアントは連動するという報告もあるので、数が増えやすく、影響も広がりやすくなります
- 数える・減らす・増やさない・台帳で管理する、の 4 つで 15〜20 個に抑えることにしました
