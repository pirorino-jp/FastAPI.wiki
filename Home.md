NBC用ソースコード改訂履歴
* 8/8 templatesで、他ページへの遷移でlocalhost指定だったものをlocation.hostから取得する様に変更
* 8/8 route.pyで、pointtranlistがtransactionを使うと更新できないので仕方なくtransaction部分をコメントアウト。
* 8/8 route.pyで、pointtranlistが0件ヒットの場合エラーになる箇所を修正
* 8/8 main.py,db.pyで、USER,PASS,Database_endpoint,DB_NAMEをos.environから取得するように変更。Database_endpointはFargateの場合Route53の名前解決を実施。postgreSQL側設定と合わせる。