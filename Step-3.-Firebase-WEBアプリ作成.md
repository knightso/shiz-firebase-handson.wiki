firebaseコマンドラインツールを利用してFirebase WEBアプリの雛形を生成します。
生成したアプリをFirebase Hostingにデプロイします。

## WEBアプリの開始

![スクリーンショット 2020-06-08 15 51 23](https://user-images.githubusercontent.com/3641638/84000671-0d3a2f80-a9a0-11ea-9cc6-1e63c2190572.png)

「WEB」のアプリ開始ボタンをクリック。

![スクリーンショット 2020-06-08 15 53 38](https://user-images.githubusercontent.com/3641638/84000763-3eb2fb00-a9a0-11ea-9676-d66f0cf959d7.png)

アプリのニックネーム（任意）を入力、「このアプリのFirebase Hostingも設定します」をチェックして、「アプリを登録」ボタンをクリック。

「Firebase SDKの追加」は、後の手順で自動で行われるので不要です。

「Firebase CLIのインストール」は、Cloud Shellを使用する場合は環境にインストール済なので不要です。ローカルで開発したい方は各自行ってください。

## アプリディレクトリ の作成

Cloud Shellターミナル上で作業します。

`mkdir shiz-firebase-handson` ※ディレクトリ名は任意です。

`cd shiz-firebase-handson` 

## Firebaseにログイン

`firebase login --no-localhost`  
※--no-localhostはCloud Shell上での実行に必要です。ローカルでは通常不要です。

表示された認証URLにブラウザでアクセスしてGoogle認証を行い、取得した認証コードをターミナルに入力（ペースト）します。  
「Success! Logged in as <mail address>」と表示されれば成功です。

Firebase初期化

`firebase init`

下記を選択
* Firestore
* Hosting
* Storage
* Emulators

プロジェクトを選択→「Use an existing project」→先の手順で作成済プロジェクトを選択。

以降の質問には全てデフォルト（Enter打つだけ）を設定。EmulatorsはFirestore、Hosting、Pubsubをセットアップしてください。  

「Firebase initialization complete!」と表示されればアプリ初期化完了。

## デプロイ

Firebase Hostingにアプリをデプロイします。

`firebase deploy`

ブラウザで `https://<プロジェクトID>.web.app/` でアクセスして、Welcomeページが表示されれば成功。

## ローカルサーバー

ローカルサーバーでテストします。

`firebase serve`

通常このコマンドで5000ポートのローカルサーバーが立ち上がり、ブラウザで `http://localhost:5000` でアクセスできます。

Cloud Shell上で起動した場合は、Cloud Shell右上の「ウェブでプレビュー」アイコンをクリックすると確認出来ます。5000ポートを指定するのを忘れないでください。

![スクリーンショット 2020-06-09 15 35 43](https://user-images.githubusercontent.com/3641638/84114448-52756480-aa67-11ea-9298-63b4eb260f56.png)

## Commit

firebase initで生成したプロジェクトほぼそのままです（若干コード整形かけています）。

[Step 3. Creating WEB App](https://github.com/knightso/shiz-firebase-handson/commit/344c0c4e8238ae4777ec56c15778bf2472db74ca)



