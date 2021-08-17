「こうした方がいい」「こういうのも足したい」などあれば、アバウトでも構いませんので気軽に教えて下さい :pray:

# REST API

### GET `/api/problems/random`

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

# socket.io event

どの event についても、パラメータは単独の param オブジェクトで取り扱うことにします。

## client から server

### `join-room`

| パラメータ | 説明 |
| --- | --- |
| `userId` | ユーザーID (UUID) |

## server から client

### `room-created`

| パラメータ | 説明 |
| --- | --- |
| `roomId` | 部屋ID (UUID) |

### `room-ready`

| パラメータ | 説明 |
| --- | --- |
| `roomId` | 部屋ID (UUID) |