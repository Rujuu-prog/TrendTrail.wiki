# 機能
メールアドレスとパスワードでログインできるようにする
※今後に段階認証なども対応したい

# DB
Userテーブル
|列|型|詳細|
|--|--|--|
|id|string|uuid|
|name|string|ユーザー名|
|email|string|メールアドレス|
|password|string|hash化されたパスワード|

