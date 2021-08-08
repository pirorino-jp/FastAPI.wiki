# 1. 動作メモ
## AWS Fargateでの動作を想定
## docker imageは pirorino/nbcfastapi に存在。そちらのディレクトリ構成は、/app/NBC/にmain.pyを配置、users等のフォルダはその配下に展開
### 例）
###  /app/NBC/main.py
###  /app/NBC/users/router.py　などなど

# 2. ECR/ECSの説明
## ECRにイメージを登録し、ECSにクラスタ/サービス/タスク定義/コンテナ/タスクを設定し、動かす。
## dockerコンテナはタスク定義の中に設定を包含し、サービスのタスク設定でどのタスク定義を使うか選ぶという事。
## コンテナの配置ネットワークはサービスにて指定する。FargateはAWSVPCを選択する。
## 今回FastapiとPostgreSQLを使用するが、どちらも同じAWSPC、サブネットに配置している。（正しいかはわからない）
## internetからアクセスされるFastapiはDNS名で接続することになるが、ロードバランサ経由でアクセスしなければならない。
## ロードバランサは当然inとoutがある。outはターゲットグループとして指定し、当然Fastapiとなる。portも定義が必要。
## 当然security groupの設定がLB、Fastapi、PostgreSQLそれぞれに存在する。
## ECRはイメージを管理しているだけであり、ほとんどいじることはない。
## タスク定義の中に存在するコンテナを定義する際、環境変数の設定がある。これがfastapiでdb.py,main.pyで実行しているos.environに受け渡される。

# 3. Fargate設定のメモ
## VPCにロードバランサーを作成する。EC2->ロードバランサー。セキュリティグループは専用、アクセスログはS3への出力を設定する
## Fastapiからpostgresへの名前解決の為に、postgresはRoute53でホストゾーン、ドメイン名を設定。プライベートにすること。
## 注意：PostgresであってもPublicIPをENABLEDにしないと立ち上がらない（エラーになる）
## タスク定義ではサービスの検出の統合の有効化　が重要、これが名前解決できるようにするためにDNSに自動登録するよという事。
## LB用のコンテナも作る必要がある
## LBのDNS名をFastAPIにパラメータとして与える必要あり


# 4. NBC用ソースコード改訂履歴
* 8/8 templatesで、他ページへの遷移でlocalhost指定だったものをlocation.hostから取得する様に変更
* 8/8 route.pyで、pointtranlistがtransactionを使うと更新できないので仕方なくtransaction部分をコメントアウト。
* 8/8 route.pyで、pointtranlistが0件ヒットの場合エラーになる箇所を修正
* 8/8 main.py,db.pyで、USER,PASS,Database_endpoint,DB_NAMEをos.environから取得するように変更。Database_endpointはFargateの場合Route53の名前解決を実施。postgreSQL側設定と合わせる。