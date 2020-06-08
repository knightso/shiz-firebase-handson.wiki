[Firebaseコンソール](https://console.firebase.google.com/)

![スクリーンショット 2020-06-08 14 43 56](https://user-images.githubusercontent.com/3641638/83996267-a6fcdf00-a996-11ea-8866-3f92da3b7eaa.png)

「プロジェクトを作成」をクリック。

プロジェクト名を設定、Firebaseの規約に同意して「続行」をクリック。
（プロジェクトIDも編集出来ます。プロジェクトIDはURLの一部になるのであまり長くしないことをオススメします）

Googleアナリティクスは本ハンズオンでは使わないですが、特に有効にしておいても構いません。

![スクリーンショット 2020-06-08 15 51 23](https://user-images.githubusercontent.com/3641638/84000671-0d3a2f80-a9a0-11ea-9cc6-1e63c2190572.png)

「WEB」のアプリ開始ボタンをクリック。

![スクリーンショット 2020-06-08 15 53 38](https://user-images.githubusercontent.com/3641638/84000763-3eb2fb00-a9a0-11ea-9676-d66f0cf959d7.png)

アプリのニックネーム（任意）を入力、「このアプリのFirebase Hostingも設定します」をチェックして、「アプリを登録」ボタンをクリック。

「Firebase SDKの追加」は、後の手順で自動で行われるので不要です。

「Firebase CLIのインストール」は、Cloud Shellを使用する場合は環境にインストール済なので不要です。ローカルで開発したい方は各自行ってください。

Firebaseにログイン

`firebase login --no-localhost`
※Cloud Shellの場合は--no-localhostが必要です。

Firebase初期化

`firebase init`

下記を選択
* Firestore
* Hosting
* Storage
* Emulators

プロジェクトを選択→「Use an existing project」→先の手順で作成済プロジェクトを選択










