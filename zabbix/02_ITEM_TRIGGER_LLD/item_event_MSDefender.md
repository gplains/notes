
---
title:ITEM_Event_MSDefender
---
# Windows エージェントでDefenderイベントを検知する

- イベントアイテムの基本的な流れ

  アイテムの作成 (データ収集 > アイテム)

  トリガーの作成 (データ収集 > アイテム > 「トリガーの作成」)

- Windowsで「イベントIDベースで除外」を検討する場合

  正規表現(管理 > 一般設定 > 正規表現) から除外ルールを定義

## アイテムの設定

- 名前: ``` DEFENDER_LOG ```
- タイプ:Zabbixエージェント(アクティブ)
- キー:

  ```eventlog["Microsoft-Windows-Windows Defender/Operational",,,,"@defender_LOG"]```

- データ型:ログ

- タグ:
  - タグの名前
    
    ```component```
  - タグの値
    
    ```eventlog```
 
- 保存前処理

  イベントID観点の加工は難しそう


## トリガーの設定

- 名前:任意
- イベント名:

  ```{HOST.NAME} Microsoft.Defenderでマルウェアを検知```

  ダッシュボードに表示させたいイベント名

- 条件式

  ```
  logeventid(/template/eventlog["Microsoft-Windows-Windows Defender/Operational",,,,"@defender_LOG"])=1
  and 
  logseverity(/template/eventlog["Microsoft-Windows-Windows Defender/Operational",,,,"@defender_LOG"])>=2
  ```

  logeventid について「すべての例外に合致しないこと」

  logseverity について 2以上であること 2:警告 4:エラー 9:重大

- 正常イベントの生成: しない

- 障害イベント生成モード: 複数

- 手動クローズを許可: はい

- タグ:
  - タグの名前
    
    ```category```
  - タグの値
    
    ```malware```
 
## アクションの設定

たぶんここがややこしい

- 名前:任意
- 実行条件:

  - タイプ
    
    タグの値

  - タグの名前
    
    ```category```
  - オペレータ
    
    等しい

  - タグの値
    
    ```malware```


- 実行内容>ユーザーにメッセージを送信

  - ユーザーに送信
    
    ``` 任意のユーザー(もしくはユーザーグループ) ```

  - 送信メディアタイプ
    
    ```Email```
  - メッセージのカスタマイズ
    
    はい

  - 件名
    
    ```[ALERT]マルウェアを検知しました {HOST.NAME}```

  - メッセージ
    
    ```
    Microsoft Defenderがマルウェアを検知しました
    ホスト: {HOST.NAME}
    トリガ: {TRIGGER.NAME}
    イベントID: {EVENT.ID}
    日次: {EVENT.DATE} {EVENT.TIME}
    {ITEM.LASTVALUE1}
    ```

逆に、マルウェア検知用通知先と普段の疎通試験通知先が異なる場合は、疎通試験用通知先へのアクションを無効化する必要がある

- 名前:任意
- 実行条件:

  - タイプ
    
    タグの値

  - タグの名前
    
    ```category```
  - オペレータ
    
    等しくない

  - タグの値
    
    ```malware```


おおっと、「通知」>「メディアタイプ」>「Email」で以下も確認のこと
- メッセージフォーマット

  プレーンテキスト

## トリガーの正規表現の記載

前述の``` @eventid_except_system ``` は「管理」>「一般設定」>「正規表現」で定義する
- 正規表現の名前
  
  ```defender_LOG```
- 正規表現の条件式
  
  正規表現に一致する：   ```^(1116|1117|1118|1119|5007)$``` # ほぼ定型
