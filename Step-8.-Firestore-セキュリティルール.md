アプリケーションを起動しているブラウザでJavascriptコンソールを表示して、下記スクリプトを実行してみてください。

```
firebase.firestore().collection("test").add({value: 999});
```

Firestoreコンソールの「Database」を確認すると、testコレクションにドキュメントが追加されていると思います。

この様にFirebaseはクライアント側から直接データベースにアクセス出来る為、適切に制約を付与しないとユーザーが自由にデータベースにアクセス出来てしまいます。

この制約を付与する手段がセキュリティルールです。  
Firestoreコンソール左メニュー「開発」→「Database」を選択しルールタブを開くと、セキュリティルールが確認出来ます。  
現在Step3で設定した通り30日間無条件にアクセス許可されている状態です。

## セキュリティルール

roomsドキュメントのlist、messagesドキュメントのcreate, listに「ログインしているユーザーのみ」という制約を付与します。

## Commit

[Step 8. Security Rules](https://github.com/knightso/shiz-firebase-handson/commit/b2b9af76011892efb248a7b175bbd0002601cc14)

## セキュリティルールデプロイ

ターミナルから下記コマンドを実行。

```
firebase deploy --only firestore:rules
```

Firebaseコンソールでセキュリティルールが更新されていることを確認してください。  
さらに、冒頭の不正ドキュメント追加スクリプトを再度試して見て下さい。
