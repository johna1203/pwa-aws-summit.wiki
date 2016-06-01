* [Seller Centralにログイン](#user-content-seller-centralにログイン)
* [MWS Access Keyの確認](#user-content-mws-access-keyの確認)
* [App ID の確認](#user-content-app-id-の確認)

### Seller Centralにログイン

[https://sellercentral.amazon.co.jp](https://sellercentral.amazon.co.jp)
[[images/seller_central_login.png]]

AWSサミットで渡した、クーポンに [Seller Central](https://sellercentral.amazon.co.jp/) のログイン情報が書かれていますのでその情報を使って [Seller Central](https://sellercentral.amazon.co.jp/) へログインしてください。

## MWS Access Keyの確認

MWSのキーはみんなで共有します。
MWSのキーはSeller Centralの　インテグレーション -> MWS Access Key で確認する事ができます。

[[images/mws_keys_check.png]]

## App ID の確認
クーポンにはログイン情報と一緒に、Application: が記述されています。それが、あなたの開発用のアプリケーションです。
各アプリケーションには、App IDがあるのでそれを Seller Central での確認方法を教えます。

1. Seller Centralの HeaderメニューのSelect boxから **Amazonログイン** を選択してください。
[[images/select_login_menu.png]]

2. アプリケーション一覧から、クーポンに記述されているアプリケーション名を探すしてキーを確認する。
[[images/check_app_keys.png]]
