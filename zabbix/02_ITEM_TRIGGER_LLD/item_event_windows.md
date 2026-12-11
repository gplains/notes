
---
title:ITEM_Event_Windows
---
# Windows エージェントでのイベントアイテムの考慮事項

- イベントアイテムの基本的な流れ

  アイテムの作成 (データ収集 > アイテム)

  トリガーの作成 (データ収集 > アイテム > 「トリガーの作成」)

- Windowsで「イベントIDベースで除外」を検討する場合

  正規表現(管理 > 一般設定 > 正規表現) から除外ルールを定義

## 正規表現の設定

- アイテムはApplication/Systemで最低2個欲しい

  例1: eventid_except_app

  例2: eventid_except_system

- 「すべての例外ルールに合致しなかったら成」の考え方を取る

  例: 

  - 条件式の形式: 結果が偽
  - 条件式: ^(10016|1289)$

## アイテムの設定

- タイプ:Zabbixエージェント(アクティブ)
- キー:

  ```eventlog[System,,"Warning|Error|Critical|Verbose"]```

  まず、イベント件数が多いので Info/Debugはセベリティ(深刻度)から除外する

- データ型:ログ
- タグ:
  - タグの名前
    
    ```component```
  - タグの値
    
    ```eventlog```
 
- 保存前処理

  イベントID観点の加工は難しそう(例えば1015は除外したい)

  あくまでテキスト観点(WSUSがログに入っていたら「正規表現と一致しない:WSUS」>「値を破棄」みたいな)でのログ加工は可能

## トリガーの設定

- 名前:任意
- イベント名:

  ```{ITEM.LOG.EVENTID} {ITEM.VALUE}```

  トリガー名ではなくてイベントID/イベント内容を出す場合はこんな感じで

- 条件式

  ```
  logeventid(/template/eventlog[System,,"Warning|Error|Critical|Verbose"],,"@eventid_except_system")=1
  and logseverity(/template/eventlog[System,,"Warning|Error|Critical|Verbose"])>=2
  ```

  logeventid について「すべての例外に合致しないこと」

  logseverity について 2以上であること 2:警告 4:エラー 9:重大

## SEvERITYの直書きを避けたい場合

- SEVERITY をeventlogに直書きするとどうしても長くなる
- ホスト、もしくはテンプレート自体のプロパティで「マクロ」を定義する
- テンプレートのマクロ名
  
  ```{$EVTX_SEVERITY}```
- テンプレートのマクロ本文
  
  ```Warning|Error|Critical|Verbose```

- 実際に作成する(更新された後の)EVENTLOGアイテムキー
  
  ```eventlog[System,,"{$EVTX_SEVERITY}"]```

## トリガーの正規表現の記載

前述の``` @eventid_except_system ``` は「管理」>「一般設定」>「正規表現」で定義する
- 正規表現の名前
  
  ```eventid_reigai_sys```
- 正規表現の条件式
  
  正規表現に一致しない：   ```^(15|10149|10016)$``` # ほぼ定型

  正規表現に一致しない：   ```^(200|230)$``` # 追加する場合

同様に``` @eventid_reigai_app ``` は「管理」>「一般設定」>「正規表現」で定義する
- 正規表現の名前
  
  ```eventid_reigai_app```
- 正規表現の条件式: system に同様
  
  正規表現に一致しない：   ```^(15|10149|10016)$```　# ほぼ定型
