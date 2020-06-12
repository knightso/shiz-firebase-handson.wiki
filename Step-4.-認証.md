[Firebase Authentication](https://firebase.google.com/docs/auth?hl=ja) を利用してWEBアプリに認証を組み込みます。

Firebase Authenticationには大きく分けて `FirebaseUI Auth` と `Firebase SDK Authentication` が用意されていますが、今回はより手順が簡単そうな `FirebaseUI Auth` を利用します。

https://github.com/firebase/firebaseui-web

## 準備

Firebaseコンソール左メニューから「開発」→「Authentiation」を選択、「Sign-in method」タブを開きます。

ログインプロバイダから利用したいものを有効にします。

![スクリーンショット 2020-06-12 16 47 58](https://user-images.githubusercontent.com/3641638/84478621-99b05f00-accc-11ea-96d8-762aa6bcfd6c.png)

本ハンズオンでは下記を有効にしておきます。

* メール/パスワード
* Google
* 匿名

## アプリ修正

[Step 4. Authentication](https://github.com/knightso/shiz-firebase-handson/commit/d4aac6871b899070017e3c34aa0ad243af9bbc53)

### public/index.html

[diff](https://github.com/knightso/shiz-firebase-handson/commit/d4aac6871b899070017e3c34aa0ad243af9bbc53#diff-528c3923d718a8860f5d8c05c3931c55)

### public/auth.js

[diff](https://github.com/knightso/shiz-firebase-handson/commit/d4aac6871b899070017e3c34aa0ad243af9bbc53#diff-5df76799768e8d1793c7ac971e42f653)

## 注意：Cloud Shell上ローカルサーバーでのテスト

認証を含むアプリをCloud Shell上ローカルサーバーでテストをする際は、下記手順が必要になります。

Firebaseコンソール左メニュー「開発」→「Authentication」を選択、「Sign-in method」タブを選択。

「承認済みドメイン」に、Cloud Shellから起動したウェブプレビューURLのドメインを追加。  
（例： 5000-dot-12345678-dot-devshell.appspot.com）

![スクリーンショット 2020-06-11 9 27 35](https://user-images.githubusercontent.com/3641638/84331699-da718080-abc5-11ea-8f32-770256a437ee.png)

