# Quoridorn REST API
Quoridorn Web APIのドキュメントです。
`/config/server.yaml`の`webApiPathBase`の値が、各APIのパスの先頭に付与される点をご留意ください。

## Version: 1.0.0

**License:** [AGPL-3.0 License](https://www.gnu.org/licenses/agpl-3.0.html)

[Find out more about Swagger](http://swagger.io)
### Security
**token_auth**  

|apiKey|*API Key*|
|---|---|
|Name|Authentication|
|In|header|

### /v1/token/server

#### GET
##### Summary:

サーバー情報アクセス用トークンを取得する

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| serverPassword | query | サーバーパスワード（`/config/server.yaml`の`webApiPassword`の値） | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | [TokenGetResponse](#tokengetresponse) |
| 400 | Requires "serverPassword" as a property of the query.（クエリパラメータとして`serverPassword`が必要です） |  |
| 401 | Wrong server password.（サーバーパスワードが間違っています） |  |
| 500 | Verify process fatal error.（パスワード照合処理で致命的なエラーが発生しました） |  |

### /v1/token/room/{roomNo}

#### GET
##### Summary:

部屋情報アクセス用トークンを取得する

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| Authorization | header | サーバー情報アクセス用トークン（`/v1/token/server`で発行しておいたもの）<br>設定値の例) Bearer 3fa85f64-5717-4562-b3fc-2c963f66afa6 | Yes | string (Bearer) |
| roomNo | path | 部屋番号 | Yes | integer |
| roomPassword | query | 部屋パスワード | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | [TokenGetResponse](#tokengetresponse) |
| 400 | Requires "Authorization" as a property of the header.（リクエストヘッダーとして`Authorization`が必要です）<br>Requires "roomPassword" as a property of the query.（クエリパラメータとして`roomPassword`が必要です） |  |
| 401 | Invalid token.（トークンが無効です）<br>Expired token.（トークンの有効期限が切れています）<br>Different types token. Need Server Token.（サーバー情報用トークンを指定してください）<br>Wrong password.（パスワードが間違っています） |  |
| 406 | User not found.（ユーザーIDに対応するユーザー情報が存在しません） |  |
| 500 | Verify process fatal error.（パスワード照合処理で致命的なエラーが発生しました） |  |

##### Security

| Security Schema | Scopes |
| --- | --- |
| token_auth | |

### /v1/token/user/{userId}

#### GET
##### Summary:

ユーザー情報アクセス用トークンを取得する

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| Authorization | header | 部屋情報アクセス用トークン（`/v1/token/room`で発行しておいたもの）<br>設定値の例) Bearer 3fa85f64-5717-4562-b3fc-2c963f66afa6 | Yes | string (Bearer) |
| userId | path | ユーザーID | Yes | string (uuid) |
| roomNo | query | 部屋番号 | Yes | integer |
| userPassword | query | ユーザーパスワード（入室時に設定したもの） | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | [TokenGetResponse](#tokengetresponse) |
| 400 | Requires "Authorization" as a property of the header.（リクエストヘッダーとして`Authorization`が必要です）<br>Requires "userPassword" as a property of the query.（クエリパラメータとして`userPassword`が必要です） |  |
| 401 | Invalid token.（トークンが無効です）<br>Expired token.（トークンの有効期限が切れています）<br>Different token target.（トークンの対象が違います）<br>Different types token. Need Room Token.（部屋情報用トークンを指定してください）<br>Wrong password.（パスワードが間違っています） |  |
| 406 | User not found.（ユーザーIDに対応するユーザー情報が存在しません） |  |
| 500 | Verify process fatal error.（パスワード照合処理で致命的なエラーが発生しました） |  |

##### Security

| Security Schema | Scopes |
| --- | --- |
| token_auth | |

### /v1/rooms

#### GET
##### Summary:

部屋情報の一覧を取得する

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| Authorization | header | サーバー情報アクセス用トークン（`/v1/token/server`で発行しておいたもの）<br>設定値の例) Bearer 3fa85f64-5717-4562-b3fc-2c963f66afa6 | Yes | string (Bearer) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | object |
| 400 | Requires "Authorization" as a property of the header.（リクエストヘッダーとして`Authorization`が必要です） |  |
| 401 | Invalid token.（トークンが無効です）<br>Expired token.（トークンの有効期限が切れています）<br>Different types token. Need Server Token.（サーバー情報用トークンを指定してください） |  |

##### Security

| Security Schema | Scopes |
| --- | --- |
| token_auth | |

### /v1/rooms/{roomNo}

#### GET
##### Summary:

部屋情報を取得する

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| Authorization | header | 部屋情報アクセス用トークン（`/v1/token/room`で発行しておいたもの）<br>設定値の例) Bearer 3fa85f64-5717-4562-b3fc-2c963f66afa6 | Yes | string (Bearer) |
| roomNo | path | 部屋番号 | Yes | integer |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | object |
| 400 | Requires "Authorization" as a property of the header.（リクエストヘッダーとして`Authorization`が必要です） |  |
| 401 | Invalid token.（トークンが無効です）<br>Expired token.（トークンの有効期限が切れています）<br>Different token target.（トークンの対象が違います）<br>Different types token. Need Room Token.（部屋情報用トークンを指定してください） |  |
| 406 | Room not found.（部屋番号に対応する部屋情報が存在しません） |  |

##### Security

| Security Schema | Scopes |
| --- | --- |
| token_auth | |

### /v1/rooms/{roomNo}/users

#### GET
##### Summary:

ユーザー情報の一覧を取得する

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| Authorization | header | 部屋情報アクセス用トークン（`/v1/token/room`で発行しておいたもの）<br>設定値の例) Bearer 3fa85f64-5717-4562-b3fc-2c963f66afa6 | Yes | string (Bearer) |
| roomNo | path | 部屋番号 | Yes | integer |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | object |
| 400 | Requires "Authorization" as a property of the header.（リクエストヘッダーとして`Authorization`が必要です） |  |
| 401 | Invalid token.（トークンが無効です）<br>Expired token.（トークンの有効期限が切れています）<br>Different token target.（トークンの対象が違います）<br>Different types token. Need Room Token.（部屋情報用トークンを指定してください） |  |
| 406 | Room not found.（部屋番号に対応する部屋情報が存在しません）<br>User not found.（ユーザーIDに対応するユーザー情報が存在しません） |  |

##### Security

| Security Schema | Scopes |
| --- | --- |
| token_auth | |

### /v1/rooms/{roomNo}/users/{userId}

#### GET
##### Summary:

ユーザー情報を取得する

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| Authorization | header | ユーザー情報アクセス用トークン（`/v1/token/user`で発行しておいたもの）<br>設定値の例) Bearer 3fa85f64-5717-4562-b3fc-2c963f66afa6 | Yes | string (Bearer) |
| roomNo | path | 部屋番号 | Yes | integer |
| userId | path | ユーザーID | Yes | string (uuid) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | object |
| 400 | Requires "Authorization" as a property of the header.（リクエストヘッダーとして`Authorization`が必要です） |  |
| 401 | Invalid token.（トークンが無効です）<br>Expired token.（トークンの有効期限が切れています）<br>Different token target.（トークンの対象が違います）<br>Different types token. Need User Token.（ユーザー情報用トークンを指定してください） |  |
| 406 | Room not found.（部屋番号に対応する部屋情報が存在しません）<br>User not found.（ユーザーIDに対応するユーザー情報が存在しません） |  |

##### Security

| Security Schema | Scopes |
| --- | --- |
| token_auth | |

### /v1/rooms/{roomNo}/chat

#### POST
##### Summary:

チャット発言を登録する

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| Authorization | header | 部屋情報アクセス用トークン（`/v1/token/room`で発行しておいたもの）<br>設定値の例) Bearer 3fa85f64-5717-4562-b3fc-2c963f66afa6 | Yes | string (Bearer) |
| roomNo | path | 部屋番号 | Yes | integer |
| body | body |  | No | [ChatPostRequestBody](#chatpostrequestbody) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | object |
| 400 | Requires "Authorization" as a property of the header.（リクエストヘッダーとして`Authorization`が必要です） |  |
| 401 | Invalid token.（トークンが無効です）<br>Expired token.（トークンの有効期限が切れています）<br>Different token target.（トークンの対象が違います）<br>Different types token. Need Room Token.（部屋情報用トークンを指定してください） |  |
| 406 | Room not found.（部屋番号に対応する部屋情報が存在しません）<br>User not found.（ユーザーIDに対応するユーザー情報が存在しません） |  |

##### Security

| Security Schema | Scopes |
| --- | --- |
| token_auth | |

### Models


#### TokenGetResponse

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| result | boolean |  | No |
| token | string (uuid) |  | No |
| expires | dateTime | トークンの有効期限（`/config/server.yaml`の`webApiTokenExpires`の項目が有効期間の指定） | No |

#### RoomInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| roomNo | integer |  | No |
| name | string |  | No |

#### UserInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| userId | string (uuid) |  | No |
| name | string |  | No |

#### ChatPostRequestBody

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| userId | string (uuid) |  | No |
| text | string |  | No |