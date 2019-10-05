## user.email
github.comからブラウザを使ってコミットログを確認する際、user.emailの設定をしておかないと自分のGitHubアカウントと紐付けられて表示されない。

```
git config user.email "<GitHubに登録したメールアドレス>"
```

#### メールアドレスを公開したくない場合
上の設定では、例えばgit cloneしてコミットログを見れば、誰でもメールアドレスが見られてしまう。
GitHubでは、メールアドレスをプライベートにする機能がある。

1. SettingsのEmailsから`Keep my email addresses private`にチェックを入れる。

2. user.emailを設定して、コミット時に付加されるメールアドレスをusers.noreply.github.comのものにする。

use `<ランダムな数字>+<user id>@users.noreply.github.com` と書かれていると思うのでこれを使う。

```
git config user.email "<上のアドレス>"
```