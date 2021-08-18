「こうした方がいい」「こういうのも足したい」などあれば、アバウトでも構いませんので気軽に教えて下さい :pray:

型は、特に書いていなければ string です。

# REST API

### GET `/api/problems/next`

指定された部屋における次の問題を返します。サーバー側がランダムに決定しますが、どのクライアントから叩いても、部屋の状況が同じなら同じ問題が返ってきます。与えられた roomId の部屋が閉じていれば、`{ available: false }` が返ります。

#### リクエスト

| パラメータ | 説明 |
| --- | --- |
| `roomId` | 部屋ID |

#### レスポンス

| パラメータ | 説明 |
| --- | --- |
| `available`: boolean | 部屋が存在するか |
| `id` | 問題ID |
| `question` | 問題 |
| `answer` | 解答 |
| `answerInKana` | 解答をひらがなに正規化したもの |

# socket.io event

どの event についても、パラメータは単独の param オブジェクトで取り扱うことにします。

## client から server

### `join-room`

| パラメータ | 説明 |
| --- | --- |
| `userId` | ユーザーID (アプリを起動した時に作成する、アプリを消すまで変わらないUUID) |
| `userName` | ユーザー名 **←追加します** |

### `start-answer`

| パラメータ | 説明 |
| --- | --- |
| `userId` | ユーザーID |
| `roomId` | 部屋ID (サーバーが与えるUUID) |

### `submit-answer`

| パラメータ | 説明 |
| --- | --- |
| `userId` | ユーザーID |
| `roomId` | 部屋ID |
| `isCorrect`: boolean | 正答か誤答か |

### `close-room`

部屋を削除します。部屋の参加者には `room-closed` を返します。

| パラメータ | 説明 |
| --- | --- |
| `roomId` | 部屋ID |

## server から client

### `room-created`

| パラメータ | 説明 |
| --- | --- |
| `roomId` | 部屋ID |

### ⚠️ ~`room-updated`~ うまく動いていません

現状1部屋2人なので、`room-ready` で代用できます。

| パラメータ | 説明 |
| --- | --- |
| `roomId` | 部屋ID |
| `memberNames`: string[] | 参加者の名前の配列 |

### `room-ready`

| パラメータ | 説明 |
| --- | --- |
| `roomId` | 部屋ID (UUID) |
| `memberNames`: string[] | 参加者の名前の配列 **←追加します** |

### `answer-blocked`

`start-answer` を送ってきたユーザーには送りません。

| パラメータ | 説明 |
| --- | --- |
| `answeringUserName` | 解答している人のユーザー名 |

### `problem-answered`

"solved" ではないことに注意してください。誤答もこのイベントで送られます。`submit-answer` を他の人に echo するイメージです。`submit-answer` を送ったクライアントには送りません。

| パラメータ | 説明 |
| --- | --- |
| `userName` | ユーザー名 |
| `isCorrect`: boolean | 正答か誤答か |

### `problem-closed`

現在の問題が終了した時に送られてきます。これがなくてもクライアント側で判断することもできますが、2人とも誤答したときなど、やや処理が面倒になると思うので、これを使うと楽できるかと思います。(誰かが正解した時にも送信されます。)

### `room-closed`

| パラメータ | 説明 |
| --- | --- |
| `succeeded`: boolean | 正常に終了したか |
| `winnerName` | 勝者のユーザー名 |

