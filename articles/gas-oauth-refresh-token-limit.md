---
title: "GAS の承認が何度も切れるので、Google の OAuth の上限を公式文書で調べた（備忘録）"
emoji: "🔑"
type: "tech"
topics: ["googleappsscript", "gas", "oauth", "googlecloud", "googleworkspace"]
published: false
---

Google Workspace の 1 つのアカウントで、Google Apps Script（GAS）を数十本動かしています。Web アプリとして URL を配っているものもあれば、時間主導トリガーで毎日決まった処理をしているだけのものもあります。

これらを 1 つの標準 Google Cloud プロジェクト（以下、標準プロジェクト。同意画面は「内部」）にまとめてしばらくすると、あちこちのスクリプトで承認が切れるようになりました。トリガーが「承認が必要です」で止まり、エディタで承認し直すと、今度は別のスクリプトが止まる、という具合です。

なぜ切れるのかを、Google の公式文書だけで調べました。この記事は、**公式文書に書いてあること**と**書いていないこと**を分けて残しておくための備忘録です。引用は 2026 年 12 月 2 日に読んだ英語版のページからです。

## 承認は「リフレッシュトークン」で保たれていて、その数に上限がある

OAuth では、アプリを承認するたびに、そのアプリ（OAuth クライアント）とアカウントの組に「リフレッシュトークン」が発行されます。アプリは誰も操作していないときでも、このトークンを使って、短い時間だけ使える鍵（アクセストークン）を取り直せます。GAS のトリガーが人のいないときに動けるのも同じ仕組みだと理解していますが、GAS の文書にそこまでは書かれていません。

Google の OAuth の説明（[Using OAuth 2.0 to Access Google APIs](https://developers.google.com/identity/protocols/oauth2) の「Refresh token expiration」）には、上限が 2 つ書かれています。

1 つめは、**1 つのクライアントにつき、1 アカウント 100 個**です。

> There is currently a limit of 100 refresh tokens per Google Account per OAuth 2.0 client ID. If the limit is reached, creating a new refresh token automatically invalidates the oldest refresh token without warning.

100 個を超えると、いちばん古いトークンが**警告なしに**無効になります。

2 つめは、**すべてのクライアントを合わせた、アカウント全体の上限**です。

> There is also a larger limit on the total number of refresh tokens a user account or service account can have across all clients. Most normal users won't exceed this limit but a developer's account used to test an implementation might.

こちらは「（クライアントごとの上限より）大きい」とだけあり、数字は書かれていません。超えたときの動きは、別のページ（[Using OAuth 2.0 for Web Server Applications](https://developers.google.com/identity/protocols/oauth2/web-server)）に書かれています。

> If your application requests too many refresh tokens, it may run into these limits, in which case older refresh tokens will stop working.

最初のページの同じ節には、回避策も書かれています。

> If you need to authorize multiple programs, machines, or devices, one workaround is to limit the number of clients that you authorize per Google Account to 15 or 20.

1 アカウントで承認するクライアントを 15〜20 に抑える、というものです。続けて「Workspace の管理者なら、管理者権限のユーザーを増やして一部のクライアントをそちらで承認する」という方法も書かれていますが、今回は管理者権限を使わない前提なので、使えるのは前者だけです。

アカウント全体の上限を超えたときの動きを図にすると、こうなります。

```mermaid
flowchart LR
  A["新しいスクリプトを承認"] --> B["新しいリフレッシュトークンが発行される"]
  B --> C{"アカウント全体の上限を<br/>超えたか"}
  C -->|超えていない| D["何も起きない"]
  C -->|超えた| E["古いトークンが使えなくなる<br/>（知らせはない）"]
  E --> F["古いトークンを使っていた別のスクリプトの<br/>トリガーが承認エラーで止まる"]
```

「1 本承認し直すと別の 1 本が切れる」という症状は、この動きと矛盾しません。ただし、**私の環境で上限を超えていたことを確かめたわけではありません**。数字が公開されておらず、確かめようがありません。

もう 1 つ、推測ですが考えられる筋があります。同じ標準プロジェクトのスクリプトが 1 つの OAuth クライアントを共有しているなら、どのスクリプトを承認しても同じクライアントのトークンが増えていきます。その場合は、アカウント全体ではなく**クライアントごとの 100 個**の上限に当たり、いちばん古いトークンが警告なしに無効になる、という筋もありえます。どちらの筋なのかは、後で書く「クライアントを共有しているかどうか」で決まります。

## 承認が切れる理由は、上限のほかにもある

同じ節に、トークンが使えなくなる理由が並んでいます。上限のせいと決めつける前に、ほかの理由に当たらないかを見ておきました。

- ユーザーがアクセス権を取り消した
- 6 か月使われていない
- パスワードを変え、トークンに Gmail のスコープが入っている
- アカウントのトークンの数が上限を超えた（上の話）
- 期限付きのアクセスを許可していて、期限が切れた
- 管理者が、スコープのサービスを「制限付き」にした（エラーは `admin_policy_enforced`）
- Google Cloud の API では、管理者が設定したセッションの長さを超えた
- 同意画面が「外部」で公開ステータスが「テスト」だと、トークンは 7 日で切れる（名前・メールアドレス・プロフィールのスコープだけなら除く）

いくつかは、GAS では当てはまらないことが別のページに書かれていました。

- **パスワード変更**：Workspace のヘルプ（[Automatic OAuth 2.0 token revocation upon password change](https://knowledge.workspace.google.com/admin/apps/automatic-oauth-20-token-revocation-upon-password-change)）に「The token revocation process does not include applications built on Apps Script, even if the script accesses mail.」とあります。GAS はパスワード変更では取り消されません。
- **セッションの長さ**：GAS の承認のページ（[Authorization for Google Services](https://developers.google.com/apps-script/guides/services/authorization)）に「Apps Script does not enforce the re-authentication frequency that is configured in Google Cloud service settings.」とあります。トリガーは誰も操作していないときに動くため、という理由つきです。OAuth のページの「セッションの長さ」と同じ設定を指していると読みました。
- **「テスト」の 7 日**：同意画面が「外部」のときの話なので、「内部」の私の環境には当てはまりません。

もう 1 つ、上限とは関係なく承認が要るようになる場面があります。同じ承認のページの「Troubleshooting "Authorization required" error when running a trigger」という節です。

> Triggers must be authorized by the user who created them. If you add code that requires new permissions, you must manually run a function in the script editor once to trigger the authorization dialog.

コードを直して新しい権限が要るようになったら、エディタで一度実行して承認し直すまで、トリガーは動かないと読みました。

## 公式文書に書いていないこと

調べても見つからなかったことも残しておきます。

- **アカウント全体の上限の数字**。「（クライアントごとの上限より）大きい」としか書かれていません。
- **同じ標準プロジェクトにつないだ複数のスクリプトが、OAuth クライアントを 1 つ共有するのか、スクリプトごとに別なのか**。GAS の [Google Cloud projects](https://developers.google.com/apps-script/guides/cloud-platform-projects) のページには「Multiple script projects and other apps can share the same standard project.」とあるだけで、クライアントがどうなるかは書かれていません。この違いで、「同じプロジェクトにまとめれば承認の数が減るのか」の答えも、上に書いたどちらの上限に当たっているのかも変わります。
- **GAS のプロジェクトが、上のトークンの上限にどう数えられるか**。GAS の承認のページには「Applications that use OAuth to access Google user data, including Apps Script projects, are subject to authorization limits.」という文がありますが、リンク先（[OAuth Application Rate Limits](https://support.google.com/cloud/answer/9028764)）は、アプリが新しいユーザーを増やす速さと人数の上限の話でした。リフレッシュトークンの上限とは別のものです。

1 つめの数字は、数えても分かりません。2 つめは、自分のアカウントで次の 2 か所を見れば手がかりになりそうです（この記事を書いた時点では、まだ数えていません）。

- 実行者のアカウントで [Google アカウントのサードパーティ接続の画面](https://myaccount.google.com/connections)を開き、承認済みのアプリが何件あるか、GAS がプロジェクト名で 1 件にまとまっているか、スクリプトごとに分かれているかを見る
- Cloud コンソールで、標準プロジェクトの「API とサービス」→「認証情報」を開き、OAuth クライアント ID が何個あるかを見る。ただし、GAS が自動で作るクライアントがこの一覧に出るのかも、公式には書かれていません。0 個に見えても、それだけでは共有かどうかは決められません

なお、標準プロジェクトに切り替えると承認の画面に出る名前が変わることは、公式に書かれています。

> When Apps Script asks a user to authorize a script that uses a standard project, the Cloud project name is used to identify the script (not the script project name).

また、標準プロジェクトに切り替えたあとはデフォルトのプロジェクトには戻せません（「you can't switch back to use a default project」）。

## 承認の数を増やさずに、スクリプトを増やす

管理者権限を使わずにできる回避策として公式文書が示しているのは、「承認するクライアントの数を減らす」ことだけでした。上限を引き上げる設定や申請は、読んだ範囲には書かれていません。

そこで、URL を変えない・実行者を変えない・管理者権限を使わない、という条件のまま、承認の数を減らす作り方を考えました。ここから先は**公式に推奨されている方法ではなく、自分で考えた案**です。また、**スクリプトごとに別の OAuth クライアントとして数えられている場合に効く案**です。全スクリプトが 1 つのクライアントを共有しているなら、まとめてもクライアントの数は減りません。

```mermaid
flowchart TB
  subgraph before["いま：スクリプトごとに承認（別クライアントの場合）"]
    s1["スクリプト A"] --- t1["承認"]
    s2["スクリプト B"] --- t2["承認"]
    s3["スクリプト C"] --- t3["承認"]
    s4["…数十本"] --- t4["承認 × 数十"]
  end
  subgraph after["まとめた後"]
    w["URL を配っている既存の<br/>Web アプリはそのまま（本数分）"] --- tw["承認 × 数本"]
    box["トリガーだけの処理を<br/>まとめた 1 本"] --- tb["承認 1 回"]
  end
  before --> after
```

### Web アプリは、新しいものを 1 本の中で出し分ける

`doGet(e)` には URL のパラメータが渡ってきます（[Web Apps](https://developers.google.com/apps-script/guides/web) の「Request parameters」）。これを見て画面を出し分ければ、1 つのデプロイで複数の画面を出せます。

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

新しい画面は `…/exec?app=report` のような URL で配ります。すでに配っている URL は変えられないので、既存の Web アプリはそのまま残します。なお、1 つのデプロイにまとめると、「次のユーザーとして実行」と「アクセスできるユーザー」の設定は全部の画面で同じになります。画面ごとに変えたいものは、まとめられません。

### トリガーだけの処理は、まとめやすい

時間主導トリガーだけで動くスクリプトには配った URL がないので、1 本にまとめても困る人がいません。ただし、まとめるときは上限を確認しておきます（[Quotas for Google Services](https://developers.google.com/apps-script/guides/services/quotas)）。

- トリガーは **1 ユーザー・1 スクリプトあたり 20 個まで**
- 1 回の実行は 6 分まで
- トリガーの合計実行時間は 1 日 90 分（Workspace のアカウントは 6 時間）

同じページに「Quotas are per user and reset 24 hours after the first request.」とあり、1 日あたりの合計はユーザーごとの上限です。スクリプトを分けていても 1 本にまとめても変わりません。気にするのは、1 本あたり 20 個のトリガーのほうです。

### 共通の処理はライブラリにする

ライブラリの公式ページ（[Libraries](https://developers.google.com/apps-script/guides/libraries)）には、承認についての記述がありませんでした。書かれているのは、ライブラリと呼び出す側のスクリプトが、同じファイルやメールなどの「共有されたリソース」に触れる、ということです。ライブラリのコードは呼び出す側のスクリプトの中で動くので、承認は呼び出す側のもので足りるはずですが、**これは公式に書かれていることではありません**。

また、ベストプラクティスのページ（[Best Practices](https://developers.google.com/apps-script/guides/support/best-practices)）には「Libraries are convenient for reusing code but increase script startup time.」とあります。画面を出す Web アプリでは、ライブラリを使いすぎないほうがよさそうです。

### 使っていない承認は消しておく

公式の回避策は「承認するクライアントの数を抑える」なので、もう動かしていないスクリプトの承認は、サードパーティ接続の画面から取り消しておくのがよさそうです。取り消したスクリプトは、次に使うときにまた承認が要ります。

ただし、標準プロジェクトのスクリプトは承認の画面でプロジェクト名で表示されます。接続の一覧でもプロジェクト名の 1 件にまとまっているなら、それを取り消すと、同じプロジェクトで動いているスクリプトが全部止まるはずです。取り消す前に、一覧がどう見えているかを確かめておきます。

## 切れたことに早く気づく

承認が切れたスクリプトは、自分では知らせることができません。ただ、トリガーの失敗は Google がメールで知らせてくれます（[Installable Triggers](https://developers.google.com/apps-script/guides/triggers/installable) の「Errors in triggers」）。

> When an installable trigger fires but the function throws an exception or otherwise fails to run successfully, no error message appears on your screen. Instead, Apps Script sends an email like the following:

送り元は `noreply-apps-scripts-notifications@google.com` で、件名は「Summary of failures for Apps Script」です。同じ節に「While a trigger is active, you can only adjust the frequency of these notifications.」とあり、知らせる頻度はトリガーごとに変えられます。頻度を短くし、このメールを Gmail のフィルタで目立つようにしておけば、止まったことに早く気づけます。

## まとめ

- Google の OAuth には、クライアントごとに 1 アカウント 100 個の上限（超えると最古のトークンが警告なしに無効）と、アカウント全体の数字が公開されていない上限（超えると古いトークンが使えなくなる）がある、と公式に書かれていました
- 管理者権限を使わない公式の回避策は「1 アカウントで承認するクライアントを 15〜20 に抑える」だけでした
- 同じ標準プロジェクトの複数のスクリプトが OAuth クライアントを共有するのかは、公式文書には書かれていませんでした。自分のアカウントの接続の一覧と、Cloud コンソールの認証情報で数えるのが確かそうです
- 個人的には、新しい処理は既存のスクリプトにまとめて、承認の数を増やさない方向で進めるつもりです

調べている途中で AI にも原因を聞きましたが、返ってきた説明には、公式文書に書いてあることと、書いていない推測が混ざっていました。たとえば「トリガーは 1 本のスクリプトにいくつでも置ける」という説明は、上限表を見ると 20 個まででした。こういう話は、原文を自分で開いて確かめるのがいちばん早いと感じました。
