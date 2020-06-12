Firestoreにチャットルームを保存して、プルダウンで選択できる様にします。

[Cloud Firestore データモデル](https://firebase.google.com/docs/firestore/data-model?hl=ja)

## チャットルームドキュメント保存

チャットルームドキュメントの登録は、本StepではFirestoreコンソールから直接行います。

Firebaseコンソール左メニュー「開発」→「Databse」を選択し、「データ」タブを表示。

![スクリーンショット 2020-06-11 10 01 40](https://user-images.githubusercontent.com/3641638/84339310-20840f80-abd9-11ea-9e47-66936387ac57.png)

「コレクションを開始」をクリック。

![スクリーンショット 2020-06-11 10 02 32](https://user-images.githubusercontent.com/3641638/84339341-34c80c80-abd9-11ea-9935-cf38c0018371.png)

「コレクションID」に「rooms」と入力し、「次へ」をクリック。

![スクリーンショット 2020-06-11 10 04 30](https://user-images.githubusercontent.com/3641638/84339376-490c0980-abd9-11ea-9123-46cbbb9b7315.png)

下記を入力し、「保存」をクリック。
* ドキュメントID - test
* フィールド - name
* タイプ - string
* 値 - テスト

続けていくつかのドキュメントを追加します。

roomsコレクションの「ドキュメントを追加」をクリック。  
testと同様の構造で任意の値でroomsドキュメントを数件追加しておいて下さい。

![スクリーンショット 2020-06-11 10 13 32](https://user-images.githubusercontent.com/3641638/84339410-5a551600-abd9-11ea-9635-e0ae9fad6a23.png)

## Commit

[Step 5. Rooms](https://github.com/knightso/shiz-firebase-handson/commit/2d1047884686921645ad439499694d7356fa6d50)

[public/index.html](https://github.com/knightso/shiz-firebase-handson/commit/2d1047884686921645ad439499694d7356fa6d50#diff-528c3923d718a8860f5d8c05c3931c55)

[public/app.js](https://github.com/knightso/shiz-firebase-handson/commit/2d1047884686921645ad439499694d7356fa6d50#diff-4fb0e45f4ba6881335591c2d8331b72b)


