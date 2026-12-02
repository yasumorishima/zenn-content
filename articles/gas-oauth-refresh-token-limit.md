---
title: "Google アカウントで承認するクライアントを 15〜20 個に抑える：GAS の承認切れを防ぐための備忘録"
emoji: "🔑"
type: "tech"
topics: ["googleappsscript", "gas", "oauth", "googlecloud", "googleworkspace"]
published: false
---

1 つの Google アカウントで、Google Apps Script（GAS）を数十本動かしています。あるときから、あちこちのスクリプトで承認が切れるようになりました。1 本を承認し直すと、今度は別の 1 本が切れます。

原因の候補を探して Google の OAuth の公式文書を読むと、次の一文がありました。

> If you need to authorize multiple programs, machines, or devices, one workaround is to limit the number of clients that you authorize per Google Account to 15 or 20.
> （[Using OAuth 2.0 to Access Google APIs](https://developers.google.com/identity/protocols/oauth2) の「Refresh token expiration」）

**1 つの Google アカウントで承認するクライアントは 15〜20 個に抑える**、という公式の回避策です。15〜20 を超えたら必ず切れる、という上限ではありません。公開されていない上限に近づかないための目安です。1 つのアカウントでたくさんのアプリを作って試す開発者ほど、この数を意識して管理する必要があります。

この記事は、この「15〜20 個」をどう数え、どう減らし、どう増やさないかを、公式文書で確かめながらまとめた備忘録です。引用は 2026 年 12 月 2 日に読んだ英語版のページからです。

この記事では、Google アカウントの接続の画面に 1 件として出るものを「クライアント」と呼びます。

## なぜ数を抑える必要があるのか

アプリを承認すると、そのアプリ（OAuth クライアント）とアカウントの組に「リフレッシュトークン」が発行されます。アプリは誰も操作していないときでも、このトークンを使ってアクセスし続けられます。GAS の承認も同じ仕組みで数えられると考えていますが、Apps Script の文書にそこまでは書かれていません。

このトークンの数に、上限が 2 つあります。

1 つめは、**クライアントごとに 1 アカウント 100 個**です。

> There is currently a limit of 100 refresh tokens per Google Account per OAuth 2.0 client ID. If the limit is reached, creating a new refresh token automatically invalidates the oldest refresh token without warning.

2 つめは、**すべてのクライアントを合わせたアカウント全体の上限**です。

> There is also a larger limit on the total number of refresh tokens a user account or service account can have across all clients. Most normal users won't exceed this limit but a developer's account used to test an implementation might.

こちらの数字は公開されていません。ただ、「ふつうのユーザーは超えないが、開発者のアカウントは超えうる」とわざわざ書かれています。超えたときは、古いトークンから使えなくなります（[Using OAuth 2.0 for Web Server Applications](https://developers.google.com/identity/protocols/oauth2/web-server)）。

> If your application requests too many refresh tokens, it may run into these limits, in which case older refresh tokens will stop working.

```mermaid
flowchart LR
  A["新しいクライアントを承認"] --> B["リフレッシュトークンが 1 つ増える"]
  B --> C{"アカウント全体の上限を<br/>超えたか"}
  C -->|超えていない| D["何も起きない"]
  C -->|超えた| E["古いトークンから<br/>使えなくなる"]
  E --> F["前に承認したクライアントが<br/>承認エラーで止まる"]
```

「1 本承認し直すと、別の 1 本が切れる」という症状は、この動きと合っています。上限の数字が公開されていないので、どこで切れるかは分かりません。公式が挙げている回避策が、承認するクライアントを 15〜20 個に抑えることです。

同じ節には、もう 1 つ「Workspace の管理者なら、管理者権限を持つユーザーを増やし、一部のクライアントはそちらで承認する」という方法も書かれています。1 つのアカウントに承認を集めず、アカウントを分けるという考え方です。この記事では、管理者権限を使わずに 1 つのアカウントの中で数を抑える方法をまとめます。

## 1. いま何個承認しているかを数える

実行しているアカウントで [Google アカウントのサードパーティ接続の画面](https://myaccount.google.com/connections)を開くと、承認済みのクライアントが並んでいます。ここで数を数えます。

GAS では、数え方に注意が 1 つあります。

- 標準の Google Cloud プロジェクト（以下、標準プロジェクト）を使っていないスクリプトには、裏で Cloud プロジェクトが 1 つずつ作られます（「When you create an Apps Script project, it creates a default Cloud project that operates in the background.」・[Google Cloud projects](https://developers.google.com/apps-script/guides/cloud-platform-projects)）。プロジェクトが別なので、**スクリプト 1 本が 1 つのクライアントとして数えられる**と考えています（公式にそこまでは書かれていません）。
- 標準プロジェクトを使っているスクリプトは、承認の画面にプロジェクト名が出ます（「the Cloud project name is used to identify the script (not the script project name)」）。同じ標準プロジェクトにつないだ複数のスクリプトが 1 つのクライアントにまとまるのか、スクリプトごとに別なのかは、**公式文書に書かれていません**。接続の画面で、プロジェクト名の 1 件になっているか、スクリプトごとに分かれているかを見ると手がかりになります。

## 2. 使っていない承認を取り消す

数えたら、もう使っていないものを取り消します。取り消せば、そのクライアントのトークンがなくなり、アカウント全体の数も減ると考えています（減るとまでは公式に書かれていません）。

ユーザーが自分で取り消せることは、公式文書に書かれています（[Using OAuth 2.0 for Web Server Applications](https://developers.google.com/identity/protocols/oauth2/web-server) の「Token revocation」）。

> A user can revoke access by visiting Account Settings.

上の接続の画面で、クライアントを選んで取り消すだけです。取り消したスクリプトは、次に使うときにまた承認が要ります。

注意が 1 つあります。標準プロジェクトのスクリプトがプロジェクト名の 1 件にまとまって見えている場合、それを取り消すと、そのプロジェクトで動いているスクリプトが全部止まるはずです。取り消す前に、何がまとまって見えているかを確かめておきます。

## 3. 承認するクライアントを増やさない

取り消して減らしても、新しく作るたびに承認が増えれば、また上限に近づきます。ここからは、**承認するクライアントを増やさない作り方**です。公式文書の目安から自分で考えた案で、公式に推奨されている方法ではありません。

```mermaid
flowchart LR
  N["新しい処理を作りたい"] --> Q{"どこに作るか"}
  Q -->|新しいスクリプト| X["クライアントが 1 つ増える"]
  Q -->|既存のスクリプトに足す| Y["クライアントの数は<br/>変わらない"]
```

### 新しい処理は、新しいスクリプトにせず既存のスクリプトに足す

時間主導トリガーで動くだけの処理なら、既存のスクリプトに関数とトリガーを足せば、クライアントは増えません（トリガーは 1 ユーザー・1 スクリプトあたり 20 個まで・[Quotas for Google Services](https://developers.google.com/apps-script/guides/services/quotas)）。ただし、足した処理が新しい権限（スコープ）を使うときは、そのスクリプトの承認を 1 回やり直すことになります。

Web アプリなら、`doGet(e)` に渡ってくる URL のパラメータ（[Web Apps](https://developers.google.com/apps-script/guides/web) の「Request parameters」）で画面を出し分ければ、1 つのデプロイで複数の画面を出せます。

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

新しい画面は `…/exec?app=report` のような URL で配ります。すでに配っている URL は変えられないので、既存の Web アプリはそのまま残します。1 つのデプロイにまとめた画面は、「次のユーザーとして実行」と「アクセスできるユーザー」の設定が全部同じになります。設定を変えたい画面は、まとめられません。

### 同じスクリプトの承認を何度もやり直さない

同じクライアントでも、承認をやり直すたびに新しいリフレッシュトークンが発行されると考えています（100 個の上限の文が「creating a new refresh token」と書いているため）。権限が増えたときなど、やり直しが必要なとき以外は、承認をやり直さないようにしています。

## 4. 承認の台帳をつける

接続の画面で、承認済みのクライアントの数は数えられます。ただ、それぞれが何のためのものか、最後にいつ使ったかは画面に出ません。トークンが何個あるかや、上限まであといくつかも見られません。そこで、台帳で補うことにしました。

- 承認したクライアント（スクリプト）を一覧にしておく。名前・何のためか・最後に使った日
- 新しく承認する前に一覧を見て、15〜20 個を超えないかを確かめる
- 超えそうなら、新しく作るのではなく既存のスクリプトに足すか、使っていないものを取り消してから承認する
- ときどき接続の画面を開いて、一覧と数が合っているかを見る

## 公式文書に書いていないこと

読んだ範囲では、次の 5 つは見つかりませんでした。

- アカウント全体の上限の数字
- GAS の承認が、リフレッシュトークンとしてアカウント全体の上限に数えられるのか
- 同じ標準プロジェクトにつないだ複数のスクリプトが、1 つのクライアントを共有するのか、スクリプトごとに別なのか
- 承認を取り消すと、アカウント全体の数が減るのか
- 上限まであといくつかを確かめる方法

## まとめ

- Google の OAuth には、アカウント全体のリフレッシュトークンの上限があり、数字は公開されていません。開発者のアカウントは超えうると書かれていて、超えると古いものから使えなくなります
- 管理者権限を使わずにできる公式の回避策は、「1 つの Google アカウントで承認するクライアントを 15〜20 個に抑える」ことです
- そのために、接続の画面で数える・使っていないものを取り消す・新しい処理は既存のスクリプトに足して承認を増やさない・台帳で管理する、を続けることにしました
