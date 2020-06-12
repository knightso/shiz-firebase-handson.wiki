Roomに対するメッセージの投稿・参照機能を追加します。

Firestoreのroomsコレクションにmessagesサブコレクションを追加し、そこにメッセージドキュメントを追加していきます。

## FYI

[Cloud Firestore にデータを追加する](https://firebase.google.com/docs/firestore/manage-data/add-data?hl=ja)

## メッセージドキュメントの構造

コレクション: `rooms/<room ID>/messages`  
フィールド:  
* from: 投稿者情報（入れ子オブジェクト）
  * displayName: ユーザー表示名（匿名ユーザーの場合はnull）
  * uid: ユーザーID
* text: 投稿テキスト
* createdAt: 投稿日

## Commits

[Step 6. Messages](https://github.com/knightso/shiz-firebase-handson/commit/1db929e9c8ed1e1fda2e12716bfafc4601ad411d)


