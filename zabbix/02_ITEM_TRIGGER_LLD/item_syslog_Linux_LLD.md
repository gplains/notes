
---
title:LLDでログ監視を自動生成する
---
# LLDでログ監視を自動生成する

内容は一旦ブログ記事の転記

前提として、「ZABBIX以外でログファイルを適宜保全できている」こと

ZBXではイベント発報のみで参照するため、7日とかの超短期間でのみ保持する

## まず、SEVERITYの直書きを避ける

- SEVERITY をlogrtに直書きするとどうしても長くなる
- ホスト、もしくはテンプレート自体のプロパティで「マクロ」を定義する
- テンプレートのマクロ名
  
  ```{$SYSLOG_SEVERITY}```
- テンプレートのマクロ本文
  
  ```warning|error|critical|alert|emerg```

- 実際に作成する(更新された後の)EVENTLOGアイテムキー
  
  ```logrt[/var/log/network/NWSWITCH.log,”severity=({$SYSLOG_SEVERITY})]”]```

## テンプレートに対してLLDを定義する

- 「データ収集」＞「ホスト」＞SYSLOGサーバ、の右の「ディスカバリ」
- 「ディスカバリルールの新規作成」
- ディスカバリルール: 以下てきとうに

  名前: 任意

  タイプ:Zabbixエージェント

  キー: vfs.dir.get[/var/log/network] # 重要

- LLDマクロ

  - LLDマクロ
    
    ``` {#LOGFILE}```
  - タグの値
    
    ```JSONPath; $.basename```

- フィルター

  - マクロ
    
    ```  {#LOGFILE}```
  - 条件式
    
    一致する

  - 正規表現
    
    ``` *.log$ ```
 
 つまるところ「拡張子.gz のファイルを避ける」ところがキモ

## LLDアイテムのプロトタイプを定義する

- アイテムのプロトタイプ
- 「アイテムのプロトタイプの作成」
- アイテムのプロトタイプ

  名前: <任意> {#LOGFILE} #さっきの「#LOGFILE」が入る

  タイプ: Zabbixエージェント(アクティブ) # ログ監視なら重要

  キー: ``` logrt[/var/log/network/{#LOGFILE},”severity=({$SYSLOG_SEVERITY})”] ```

  データ型: ログ

  ヒストリ: 保存期間 7日くらい
