[Firebase Authentication](https://firebase.google.com/docs/auth?hl=ja) を利用してWEBアプリに認証を組み込みます。

Firebase Authenticationには大きく分けて `FirebaseUI Auth` と `Firebase SDK Authentication` が用意されていますが、今回はより手順が簡単そうな `FirebaseUI Auth` を利用します。

https://github.com/firebase/firebaseui-web

## 準備

Firebaseコンソール左メニューから「開発」→「Authentiation」を選択、「Sign-in method」タブを開きます。

ログインプロバイダから利用したいものを有効にします。

![スクリーンショット 2020-06-10 15 39 23](https://user-images.githubusercontent.com/3641638/84235674-3807bd80-ab31-11ea-8dd6-4c1d68854bcf.png)

本ハンズオンでは下記を有効にしておきます。

* メール/パスワード
* Google

## アプリ修正

[commit:Step 4. Authentication](https://github.com/knightso/shiz-firebase-handson/commit/bbbe4bb6d76ab3e80064c08149d13323692b4990)

### public/index.html

[diff](https://github.com/knightso/shiz-firebase-handson/commit/bbbe4bb6d76ab3e80064c08149d13323692b4990#diff-528c3923d718a8860f5d8c05c3931c55)