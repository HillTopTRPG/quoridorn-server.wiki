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

### /v1/token

#### GET
##### Summary:

サーバー情報アクセス用トークンを取得する

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| Authorization | header | サーバーパスワード（`/config/server.yaml`の`webApiPassword`の値） | Yes | string (serverPassword) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | [TokenGetResponse](#tokengetresponse) |
| 400 | パラメータが不足しています |  |
| 401 | サーバーパスワードが違います `Wrong server password.` |  |
| 500 | パスワード照合処理で致命的なエラーが発生しています `Verify process fatal error.` |  |

### /v1/rooms/{roomNo}/token

#### GET
##### Summary:

部屋情報アクセス用トークンを取得する

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| Authorization | header | {token}: サーバー情報アクセス用トークン（`/v1/token`で発行しておいたもの）<br> {roomPassword}: 部屋に入室した際に入力したユーザーパスワード<br> 設定値の例) Bearer 3fa85f64-5717-4562-b3fc-2c963f66afa6/your room password | Yes | string (Bearer {token}/{roomPassword}) |
| roomNo | path | 部屋番号 | Yes | integer |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | [TokenGetResponse](#tokengetresponse) |
| 400 | パラメータが不足しています |  |
| 401 | トークンが無効です `Invalid token.`<br> トークンが有効期限切れです `Expired token.`<br> トークンの種類が違います（サーバー情報用トークンを指定してください） `Different types token. Need server Token.`<br> パスワードが違います `Wrong password.` |  |
| 406 | 部屋番号に対応する部屋情報が存在しません `Room not found.` |  |
| 500 | パスワード照合処理で致命的なエラーが発生しています `Verify process fatal error.` |  |

##### Security

| Security Schema | Scopes |
| --- | --- |
| token_auth | |

### /v1/rooms/{roomNo}/users/{userId}/token

#### GET
##### Summary:

ユーザー情報アクセス用トークンを取得する

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| Authorization | header | {token}: 部屋情報アクセス用トークン（`/v1/rooms/{roomNo}/token`で発行しておいたもの）<br> {userPassword}: 部屋に入室した際に入力したユーザーパスワード<br> 設定値の例) Bearer 3fa85f64-5717-4562-b3fc-2c963f66afa6/your user password | Yes | string (Bearer {token}/{userPassword}) |
| roomNo | path | 部屋番号 | Yes | integer |
| userId | path | ユーザーID | Yes | string (uuid) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | [TokenGetResponse](#tokengetresponse) |
| 400 | パラメータが不足しています |  |
| 401 | トークンが無効です `Invalid token.`<br> トークンが有効期限切れです `Expired token.`<br> トークンの対象が違います `Different token target.`<br> トークンの種類が違います（部屋情報用トークンを指定してください） `Different types token. Need room Token.`<br> パスワードが違います `Wrong password.` |  |
| 406 | ユーザーIDに対応するユーザー情報が存在しません `User not found.` |  |
| 500 | パスワード照合処理で致命的なエラーが発生しています `Verify process fatal error.` |  |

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
| Authorization | header | {token}: サーバー情報アクセス用トークン（`/v1/token`で発行しておいたもの）<br> 設定値の例) Bearer 3fa85f64-5717-4562-b3fc-2c963f66afa6 | Yes | string (Bearer {token}) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | object |
| 400 | パラメータが不足しています |  |
| 401 | トークンが無効です `Invalid token.`<br> トークンが有効期限切れです `Expired token.`<br> トークンの種類が違います（サーバー情報用トークンを指定してください） `Different types token. Need server Token.` |  |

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
| Authorization | header | {token}: 部屋情報アクセス用トークン（`/v1/rooms/{roomNo}/token`で発行しておいたもの）<br> 設定値の例) Bearer 3fa85f64-5717-4562-b3fc-2c963f66afa6 | Yes | string (Bearer {token}) |
| roomNo | path | 部屋番号 | Yes | integer |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | object |
| 400 | パラメータが不足しています |  |
| 401 | トークンが無効です `Invalid token.`<br> トークンが有効期限切れです `Expired token.`<br> トークンの対象が違います `Different token target.`<br> トークンの種類が違います（部屋情報用トークンを指定してください） `Different types token. Need room Token.` |  |
| 406 | 部屋番号に対応する部屋情報が存在しません `Room not found.` |  |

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
| Authorization | header | {token}: 部屋情報アクセス用トークン（`/v1/rooms/{roomNo}/token`で発行しておいたもの）<br> 設定値の例) Bearer 3fa85f64-5717-4562-b3fc-2c963f66afa6 | Yes | string (Bearer {token}) |
| roomNo | path | 部屋番号 | Yes | integer |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | object |
| 400 | パラメータが不足しています |  |
| 401 | トークンが無効です `Invalid token.`<br> トークンが有効期限切れです `Expired token.`<br> トークンの対象が違います `Different token target.`<br> トークンの種類が違います（部屋情報用トークンを指定してください） `Different types token. Need room Token.` |  |
| 406 | 部屋番号に対応する部屋情報が存在しません `Room not found.` |  |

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
| Authorization | header | {token}: ユーザー情報アクセス用トークン（`/v1/rooms/{roomNo}/users/{userId}/token`で発行しておいたもの）<br> 設定値の例) Bearer 3fa85f64-5717-4562-b3fc-2c963f66afa6 | Yes | string (Bearer {token}) |
| roomNo | path | 部屋番号 | Yes | integer |
| userId | path | ユーザーID | Yes | string (uuid) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | object |
| 400 | パラメータが不足しています |  |
| 401 | トークンが無効です `Invalid token.`<br> トークンが有効期限切れです `Expired token.`<br> トークンの対象が違います `Different token target.`<br> トークンの種類が違います（ユーザー情報用トークンを指定してください） `Different types token. Need user Token.` |  |
| 406 | 部屋番号に対応する部屋情報が存在しません `Room not found.`<br> ユーザーIDに対応するユーザー情報が存在しません `User not found.` |  |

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
| Authorization | header | {token}: 部屋情報アクセス用トークン（`/v1/rooms/{roomNo}/token`で発行しておいたもの）<br> 設定値の例) Bearer 3fa85f64-5717-4562-b3fc-2c963f66afa6 | Yes | string (Bearer {token}) |
| roomNo | path | 部屋番号 | Yes | integer |
| body | body |  | No | [ChatPostRequestBody](#chatpostrequestbody) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | 成功 | object |
| 400 | パラメータが不足しています |  |
| 401 | トークンが無効です `Invalid token.`<br> トークンが有効期限切れです `Expired token.`<br> トークンの対象が違います `Different token target.`<br> トークンの種類が違います（部屋情報用トークンを指定してください） `Different types token. Need room Token.` |  |
| 406 | 部屋番号に対応する部屋情報が存在しません `Room not found.`<br> ユーザーIDに対応するユーザー情報が存在しません `User not found.` |  |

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
| userId | string (uuid) |  | Yes |
| text | string |  | Yes |