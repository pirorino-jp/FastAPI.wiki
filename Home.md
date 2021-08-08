NBC用ソースコード
* 8/8 templatesで、他ページへの遷移でlocalhost指定だったものをlocation.hostから取得する様に変更
* 8/8 main.py,db.pyで、USER,PASS,Database_endpoint,DB_NAMEをos.environから取得するように変更。Database_endpointはFargateの場合Route53の名前解決を実施。postgreSQL側設定と合わせる。