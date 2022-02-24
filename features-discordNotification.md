# Discord 通知

LAOPLUS から Discord で通知がほしいときにする設定です

## Discord Webhook URL

```
https://discord.com/api/webhooks/915103500952813638/qJ2Zxg03Ou2brZu1lxntvjaNqeztclGB5VmJgbHENAMzrzOSEtKqmGRSRaKXsyTKcWbT
```

のような形式の URL です。

Webhook URL の発行にはサーバーの管理者権限が必要です。もし、あなたが管理していないサーバーに通知を流したいなら、そのサーバーの管理者に発行してもらってください。

自分が管理している Discord サーバーがない場合は、新しくサーバーを作成してください。

### 手順

1. 通知を流したいテキストチャンネルを作成・選択する
2. <kbd>![image](https://user-images.githubusercontent.com/3516343/143987721-38f7a1f9-3cda-45f5-99a4-e1e485015124.png) </kbd>  
   チャンネルの編集画面を開く
3. <kbd>![image](https://user-images.githubusercontent.com/3516343/143987820-aae5c651-7e6a-4c65-9a6a-2d4692e34de5.png) </kbd>  
   **連携サービス**から**ウェブフックを作成**を選択
4. <kbd>![image](https://user-images.githubusercontent.com/3516343/143987925-5789a20e-9c39-45cc-960a-014211e504f1.png) </kbd>  
   **ウェブフック URL をコピー**を選択して、作成された Webhook URL をコピーする  
   ここで投稿に使うアイコンや名前を変更することできます。必須ではありません。
5. <kbd>![image](https://user-images.githubusercontent.com/3516343/155614876-1a150a33-978b-4be6-b142-eba872d28358.png) </kbd>  
   コピーした Webhook URL を LAOPLUS 設定画面の**Discord Webhook URL**に貼り付ける  
   通知テストボタンを押してテストができます。設定が正しく行えていればメッセージが送信されます。
  <kbd>![image](https://user-images.githubusercontent.com/3516343/155615011-f278c9b8-8bc1-486a-9f12-0742bb035bd3.png)</kbd>

