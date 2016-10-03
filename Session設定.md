# session管理

# session設定
### MongoStore : 
| 設定項目 | 内容                              | 備考   |
|:----------|:---------------------------------|:------|
| db | vars | データベース名 |
| host | mongo | ホスト名 |
| port | 27017 | ポート番号 |
| clear_interval | 3600 | session保存期間(秒) |
### Cookie :
| 設定項目 | 内容                              | 備考   |
|:----------|:---------------------------------|:------|
| httpOnly | false              | cookieへのアクセスをhttpのみに制限 |
| maxAge | 3600000 | cookieの有効期限(ミリ秒) |

# sessionルートパス
| ルートパス | 元ファイルパス                              | 備考   |
|:----------|:---------------------------------|:------|
| / | ./routes/index | トップページ画面 |
| /login  | ./routes/login   | ログイン画面 |
| /firstlogin  | ./routes/firstlogin   | 初回ログイン画面 |
| /logout | ./routes/logout  | ログアウト |
| /account| ./routes/account | アカウント設定画面 |
| /confirmation| ./routes/confirmation | 確認画面 |
| /eventcreate| ./routes/eventcreate | イベント作成画面 |
| /eventlist| ./routes/eventlist | イベント確認画面 |

