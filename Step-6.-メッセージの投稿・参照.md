本StepではRoomに対するメッセージの投稿・参照機能を追加します。

Firestoreのroomsコレクションにmessagesサブコレクションを追加し、そこにメッセージドキュメントを追加していきます。

メッセージドキュメントの構造は下記の通りです。

コレクション: `rooms/<room ID>/messages`  
フィールド:  
* from: 投稿者情報（入れ子オブジェクト）
  * displayName: ユーザー表示名（匿名ユーザーの場合はnull）
  * uid: ユーザーID
* text: 投稿テキスト
* createdAt: 投稿日

## アプリ修正



## FYI


