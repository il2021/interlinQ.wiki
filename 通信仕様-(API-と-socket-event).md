「こうした方がいい」「こういうのも足したい」などあれば、アバウトでも構いませんので気軽に教えて下さい :pray:

* 型は、特に書いていなければ string です。
* 動作確認を終えた endpoint/event には ✅ をつけています。

# REST API

### ~GET `/api/problems/random`~ (非推奨にします)

#### リクエスト

| パラメータ | 説明 |
| --- | --- |
| `n` (optional): number | 問題数。デフォルトは5 |

#### レスポンス

次のようなオブジェクトの配列。

| パラメータ | 説明 |
| --- | --- |
| `question` | 問題 |
| `answer` | 解答 |
| `answerInKana` | 解答をひらがなに正規化したもの |

### GET `/api/problems/next` (製作中)

指定された部屋における次の問題を返します。サーバー側がランダムに決定しますが、どのクライアントから叩いても、部屋の状況が同じなら同じ問題が返ってきます。与えられた roomId の部屋が閉じていれば、`{ available: false }` が返ります。

#### リクエスト

| パラメータ | 説明 |
| --- | --- |
| `roomId` | 部屋ID |

#### レスポンス

| パラメータ | 説明 |
| --- | --- |
| `available`: boolean | 部屋が存在するか |
| `question` | 問題 |
| `answer` | 解答 |
| `answerInKana` | 解答をひらがなに正規化したもの |

# socket.io event

どの event についても、パラメータは単独の param オブジェクトで取り扱うことにします。

## client から server

### ✅ `join-room`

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

## server から client

### ✅ `room-created`

| パラメータ | 説明 |
| --- | --- |
| `roomId` | 部屋ID |

### `room-updated`

| パラメータ | 説明 |
| --- | --- |
| `roomId` | 部屋ID |
| `memberNames`: string[] | 参加者の名前の配列 |

### ✅ `room-ready`

| パラメータ | 説明 |
| --- | --- |
| `roomId` | 部屋ID (UUID) |
| `memberNames`: string[] | 参加者の名前の配列 **←追加します** |

### `answer-blocked`

| パラメータ | 説明 |
| --- | --- |
| `answeringUserName` | 解答している人のユーザー名 |

### ~`answer-unblocked`~ `problem-answered` と同等なので、削除しました。

### `problem-answered`

"solved" ではないことに注意してください。誤答もこのイベントで送られます。`submit-answer` を echo するイメージです。

| パラメータ | 説明 |
| --- | --- |
| `userName` | ユーザー名 |
| `isCorrect`: boolean | 正答か誤答か |

### `room-closed`

| パラメータ | 説明 |
| --- | --- |
| `succeeded`: boolean | 正常に終了したか |
| `winnerName` | 勝者のユーザー名 |

