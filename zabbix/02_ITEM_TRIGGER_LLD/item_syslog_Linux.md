
---
title:Linuxのログを監視する
---


## まず、アクセス権を見なおす

- ログ監視対象のホストで zabbix_agent(2)をどう動かすかを考える
  
  ログ集約サーバの場合は zabbix_agent のサービス自体をroot で動かすことも考える

  普通のLinuxゲスト(特にテンプレート)なら、setfaclとか駆使してもいいかも
- Zabbix_agent(2)をroot権限で実行する場合
  
  ```
  # systemdの設定を変更する
  systemctl edit zabbix-agent2.service

  ♯ 実際に記載する内容(4行目以降に追記)
  [Service]
  User=root
  Group=root
  ```
- ACL を定義する場合

  ```
  # まず /var/log/messages と /var/log 
  setfacl -m g:zabbix:r /var/log/messages
  setfacl -m g:zabbix:rx /var/log

  # NW機器とかで多数ファイルがある場合
  setfacl -R  -m g:zabbix:rX /var/log/network
  setfacl -R -d -m g:zabbix:rX /var/log/network

  # /usr/local/someapp/var/log にもアイテムがある場合
  setfacl -m g:zabbix:r /usr/local/someapp/var/log/someapp.loca
  setfacl -m g:zabbix:rx /usr/local/someapp/var/log

  # 特定フォルダの場合、さらにSELINUXの設定も要る
  semanage fcontext -a -t var_log_t '/usr/local/someapp/var/log(/.*)?'
  restorecon -Rv /usr/local/someapp/var/log
  ls -Z /usr/local/someapp/var/log
  ```

- 脱線:journal を参照する場合
  ```
  usermod -aG systemd-journal zabbix
  ```


## まず、SEVERITYの直書きを避ける

- SEVERITY をlogrtに直書きするとどうしても長くなる
- ホスト、もしくはテンプレート自体のプロパティで「マクロ」を定義する
- テンプレートのマクロ名
  
  ```{$SYSLOG_SEVERITY}```
- テンプレートのマクロ本文
  
  ```warning|error|critical|alert|emerg```

- 実際に作成する(更新された後の)EVENTLOGアイテムキー
  
  ```logrt[/var/log/syslog,”severity=({$SYSLOG_SEVERITY})]”]```

##ログ監視を定義する

- 「データ収集」＞「ホスト」＞SYSLOGサーバ
- アイテム

  名前: <任意> 

  タイプ: Zabbixエージェント(アクティブ) # ログ監視なら重要

  キー: ``` logrt[/var/log/syslog,”severity=({$SYSLOG_SEVERITY})”] ```

  ※RFHELだとsyslogじゃなくてmessages

  データ型: ログ

  ヒストリ: 保存期間 7日くらい
