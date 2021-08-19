
## 使うためにすること
コマンド
```
cd client
xcodegen
open client.xcworkspace
```
`client.xcodeproj`(青のプロジェクト)は外部ライブラリを無視するので、`client.xcworkspace`(白のプロジェクト)を開くようにしてください.

```
/bin/bash: pod: command not found
```

上記のエラーが発生したら,cocoapodsがインストールされていないので、
https://qiita.com/ShinokiRyosei/items/3090290cb72434852460 
このあたりの記事を参考にして、インストールしてください！
M1Macの人はffiがM1チップに対応していないらしいので以下のコマンドが必要になると思います。

```
sudo arch -x86_64 gem install ffi
```
参考文献: https://stackoverflow.com/questions/64901180/running-cocoapods-on-apple-silicon-m1




XcodeをRun.

## サーバー側
以下のコマンド

```
npm install
```

### サーバー実行

以下のコマンドを実行する

```
cd server
npm run develop
```


![](https://user-images.githubusercontent.com/35694946/128973077-d0f25003-bcba-49d2-aa6d-e45d5268c784.png)

