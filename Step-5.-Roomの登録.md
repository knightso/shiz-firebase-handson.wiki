Firestoreにチャットルームを保存して、プルダウンで選択できる様にします。

## チャットルームドキュメント保存

チャットルームドキュメントの登録は、本StepではFirestoreコンソールから直接行います。

Firebaseコンソール左メニュー「開発」→「Databse」を選択し、「データ」タブを表示。

「コレクションを開始」をクリック。

「コレクションID」に「rooms」と入力し、「次へ」をクリック。

下記を入力し、「保存」をクリック。
* ドキュメントID - test
* フィールド - name
* タイプ - string
* 値 - テスト

続けていくつかのドキュメントを追加します。

roomsコレクションの「ドキュメントを追加」をクリック。  
testと同様の構造で任意の値でroomsドキュメントを数件追加しておいて下さい。

## アプリ修正

### public/index.html

注：firebase initで生成されたindex.htmlのscriptタグを一部修正する必要があります。

`<script defer src="/__/firebase/7.15.0/firebase-database.js"></script>`  
↓  
`<script defer src="/__/firebase/7.15.0/firebase-firestore.js"></script>`




## FYI

[Cloud Firestore データモデル](https://firebase.google.com/docs/firestore/data-model?hl=ja)

