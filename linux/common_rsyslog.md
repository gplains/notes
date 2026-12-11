---
title:rsyslog
---

# rsyslogの簡単な理解

あくまで設計するときのアンチョコ


### Ubuntuの場合

- インストール
  
  標準でインストール済み


### CentOSの場合

- インストール
  
  標準でインストール済み

### 実際

- 設定ファイル
  
  /etc/rsyslog.conf 
  
  /etc/rsyslog.d/***.conf

  /etc/rsyslog.d/somepolicy.conf 

  ```
  # プロセスで比較する
  :programname , isequal , "dhcpd" /path/to
  # 正規表現で比較する
  :msg , regex , "condition.sample" /path/to2
  ```

- 流れ

  ```
  # 設定変更
  sudo vi /etc/rsyslog.conf
  # コンフィグチェック
  sudo rsyslogd -N 1
  # 設定反映
  sudo systemctl restart rsyslog 
  ```

- デフォルトで 5/14udp はlistenしていない

  →rsyslog.conf で有効にする

- デフォルトで facility/severity はログ出力されない

  ```
  /etc/rsyslog.d/00-template.conf
  module(load="imudp")
  input(type="imudp" port="514")
  template(
    name="RhelLikeFmt"
    type="string"
    string="%TIMESTAMP:::date-rfc3164% %HOSTNAME% facility=%syslogfacility-text% severity=%syslogseverity-text% tag=%syslogtag% %msg%\n"
  )
  ```

  facility/severity つきの書式はtemplate を指定する必要がある

  ```
  /etc/rsyslog.d/50-default.conf
  # syslog に対してfacility/severity を付ける書き方
  *.*;auth,authpriv.none          -/var/log/syslog;RhelLikeFmt
  ```

- rainerscript で、なるべく local0 に届く前に分岐する

  具体的には？```$IncludeConfig /etc/rsyslog.d/*.conf```が定義されているので

  /etc/rsyslog.d/ 配下に設定ファイルを置いてやる   

- NW機器ログで特定のイベントを落とす場合の書き方

  ZABBIX運用と関連するが、rsyslog側でネットワーク機器のログをフィルタ出来る場合はrsyslog.conf 側で先にドロップ(stop)してしまう

  ```
  /etc/rsyslog.d/23-nvr510.conf
  if ($fromhost-ip == "<NVR510のIPアドレス>") then {
    # SSDP (UDP 1900 / ff02::c) の REJECT ログを破棄
    if ($msg contains "1900" and $msg contains "ff02::c") then stop
    # その他のログをファイルへ出力して処理終了
    action(
        type="omfile"
        file="/var/log/network/nvr510.log"
       template="RhelLikeFmt"
        sync="off"
    )
    stop
  }
  ```

