
## 使うためにすること
コマンド
```
cd client
xcodegen
open client.xcworkspace
```
以下のエラーが発生したら,cocoapodsがインストールされていないので、
https://qiita.com/ShinokiRyosei/items/3090290cb72434852460 
このあたりの記事を参考にして、インストールしてください！

```
/bin/bash: pod: command not found
```

XcodeをRun.

## サーバー側
以下のコマンド

```
npm install socket.io
```

### jsファイル
websocket_server.js

以下のコマンドを実行する

```
node websocket_server.js
```


![](https://user-images.githubusercontent.com/35694946/128973077-d0f25003-bcba-49d2-aa6d-e45d5268c784.png)

