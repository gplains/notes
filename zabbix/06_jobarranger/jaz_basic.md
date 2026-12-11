---
title:JAZ_BASIC
---
# Job Arranger for Zabbix の基本

とりあえず構築しただけのアレ

## 環境

2026.10時点では地味に渋い

- RHEL 8/9

  および互換ディストリ

- ZABBIX 7系

  安全考えると 7.0 LTSかな

- PGSQLの場合 17系"まで"

  18系はあかんのか(といいつつ家のPGSQL18 + TigerDataでは普通に動いているが)

## 通信プロトコルとポート

- クライアント>サーバ

  10061/TCP (をサーバに設定)

- サーバ >クライアント

  10055>TCP (をクライアントに設定)

## インストール(サーバ)

- 公式サイトを参照

  https://www.jobarranger.info/jpn/jaz/6.manual/index.html

  なんていうか癖があるUI、実際にはこのあたり

  https://www.jobarranger.info/jpn/jaz/6.manual/index.html?tgt=/7.0/1.Install/1.JobArrangerServer/02.install.html

- 既に導入済みのときアップグレード (7.0.x -> 7.3.x )もある模様

  https://www.jobarranger.info/jpn/jaz/6.manual/index.html?tgt=/0.upgrade/9987.ver_6.0.0-7.0.0-6.2.X,7.2.X.html

  みたところインプレースアップグレードはできない模様

## インストール(クライアント)

- 公式サイトを参照(前述)

- 設定ファイルはZabbixに似た書式

  vi /etc/jobarranger/jobarg_agentd.conf

  すごく悩ましいのが実行ユーザ

  AllowRoot=1　# root権限で実行(cron を root で実行する感じ)


## ジョブの動作

- JP1同様に「実行したいスクリプト」をコマンド欄にだだ書きできる

  この場合一個だけ問題があるとすると、トラブルシューティングの際に「実サーバにシェルないんですけど」になること

  (おそらく、実行用の一時ファイルがどこかにあるはずなんだが...)

  生でだだがきすると後で見なおした時悲しくなるので推奨しない

- cronjob や systemd.service 同様シェルスクリプトの呼び出しも可能

  実行時引数が柔軟に設定できるので、これをシェルスクリプトの引数に使うのは十分あり