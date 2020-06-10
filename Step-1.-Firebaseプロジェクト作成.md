Firebaseコンソールに移動。
https://console.firebase.google.com/

## プロジェクト作成

![スクリーンショット 2020-06-08 14 43 56](https://user-images.githubusercontent.com/3641638/83996267-a6fcdf00-a996-11ea-8866-3f92da3b7eaa.png)

「プロジェクトを作成」をクリック。

プロジェクト名を設定、Firebaseの規約に同意して「続行」をクリック。  
（プロジェクトIDも編集出来ます。プロジェクトIDはURLの一部になるのであまり長くしないことをオススメします）

Googleアナリティクスは本ハンズオンでは使わないですが、特に有効にしておいても構いません。

## Firestore初期化

左メニュー「開発」→「Database」を選択。

![スクリーンショット 2020-06-09 4 58 44](https://user-images.githubusercontent.com/3641638/84093334-e5e17200-aa34-11ea-9dc4-4601e0866481.png)

「データベースの作成」をクリック。

「テストモードで開始」を選択し、「次へ」をクリック。  
**※30日間誰でも読み書き可能となるので注意**

「Cloud Firestoreのロケーション」に「asia-northeast1（東京）」を選択し、「完了」をクリック。

## Storage初期化

左メニュー「開発」→「Storage」をクリック。

![スクリーンショット 2020-06-09 9 50 42](https://user-images.githubusercontent.com/3641638/84094040-c9463980-aa36-11ea-9336-487410978d8e.png)

「始める」をクリック。

セキュリティルール、ロケーションを確認後、「完了」をクリック。  
※ロケーションはFirestoreで初期化済の為asia-northeast1で変更負荷となっているはず
