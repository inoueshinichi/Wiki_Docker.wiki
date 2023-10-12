# 主要なDockerコマンド

## 参考
+
+


## コンテナの扱い方

### イメージからのコンテナ起動
+ `$ docker container run <option> {image:tag} {command}`

#### コンテナ<option>
| Option | 説明 |
| :-- | :-- |
| `--name {container_name}` | コンテナ名を指定 |
| `--detach, -d` | コンテナの削除を回避して端末から抜ける(コンテナは起動したまま) |
| `--publish list {docker_port}:{host_port}, -p {docker_port}:{host_port}` | ホストからコンテナへのポートフォワーディング |
| `--interactive, -i` | 端末での対話形式を取る. 通常, `-it`でコマンドプロンプトに制御を戻す. |
| `--tty, -t` | - |
| `--rm` | コンテナを停止した際に消す. |
| `-e {key}={value}` | 環境変数の設定 |
| `--env-file {file_path}` | 環境変数を定義したファイルへのパスを指定して、環境変数を設定する. ※慣例的に`.env`というファイル名にする. |
| `--network {network}` | コンテナが所属するネットワークを指定する. |
| `--mount type=bind, source={host_directory}, target={container_directory} [, readonly]` | バインド機能を用いて指定のホストディレクトリとコンテナディレクトリを同期させる. |


### 稼働済みコンテナでのコマンド発行
+ `$ docker container exec <option> {container} {command}`

### バックグラウンドで稼働しているコンテナの端末に入る
+ `$ docker container attach {container}`

### ホストコマンドの結果をコンテナ内にリダイレクト(パイプ)させる
+ `$ docker container exec {container} bash -c "{command} <option> {|,>,<,>&,<&} {target for result}"`

### コンテナ情報の確認
+ `$ docker container ls -a`
+ `$ docker container inspect {container}`
+ `$ docker container logs -f {container}`

#### 出力フォーマットの指定
+ `$ docker container ls --format='table {{.ID}}\t{{.Names}}\t{{.Ports}}'`

### コンテナの統計情報を確認
+ `$ docker container stats --no-stream`

### コンテナの停止・起動・再起動
| コマンド | 説明 |
| :-- | :-- |
| `$ docker container stop {container}` | SIGTERM -> 10秒後SIGKILL |
| `$ docker container stop kill {container}` | 即SIGKILL |
| `$ docker container start {container}` | 停止中のコンテナを起動 |
| `$ docker container restart {container}` | コンテナの再起動 |

### 起動しているコンテナの全停止
1. 起動中のすべてのコンテナIDを取得 `$ docker container ls -q`
2. コンテナIDを指定して停止 `$ docker container stop ID1 ID2 ID3...`
+ 1+2 `$ docker container stop $(docker container ls -q)`

### コンテナの破棄
+ コンテナ名を指定して破棄 `$ docker container rm {container}`
+ 起動していないコンテナをすべて破棄(確認なし) `$ docker container prune -f`

### コンテナとホスト間のファイル転送
+ dockerの作法では, Dockerfile内部でのファイル転送以外は避ける.
+ `$ docker container cp {host:path/to/file} {container:path/to/file}`
+ `$ docker container cp {container:path/to/file} {container:path/to/file}`


## イメージの扱い方
+ イメージの実体はID. そのため同一IDのイメージを2つ以上のタグが共有している事があるので注意!
+ イメージは`git commit`と同じく差分イメージの積み上げで構築されている.
+ C(300) = A(100) + B(200)

### イメージ階層の確認
+ `$ docker image history {image:tag}`

### イメージの検索
+ `$ docker search <option> {keyword}`

#### イメージ<option>
| Option | 説明 |
| :-- | :-- |
| `--no-trunc` | |
| `--filter, -f "{key}={value}"` | 検索時のフィルタリング. e.g. `-f "is-official=true"` |


### DockerHubのレジストリタグ一覧を取得
+ `$ curl -s https://registory.hub.docker.com/[account]/repositories/[account]/tags | jq '.[].name'`

### DockerHubのレジストリからイメージのダウンロード
+ `$ docker pull {image:tag}`

### ローカルになるイメージの確認
+ `$ docker image ls`
+ `$ docker image inspect {image:tag}`

### イメージを削除(コンテナが存在しないこと)
+ コンテナが存在している(停止中含む)と消せない `$ docker image rm {image:tag}`
+ コンテナで参照されていないすべてのイメージを削除する `$ docker image prune -a`
+ ディスクスペース確保のため以外の全削除の実行はやめたほうがいい.

### コンテナのイメージ化(固める)
1. `$ docker container stop {container}`
2. `$ docker container commit {container} {image:tag}`
+ 基本的にdockerの作法ではイメージはDockerfileから作成するので、この操作は行わない.

### イメージにタグをつける
+ `$ docker image tag {before_name} {after_name}`
+ DockerHubのレジストリに登録を行う場合, {ユーザー名/イメージ名:タグ名}にする必要がある.
+ DockerHubにログインしているユーザーでなければ、権限エラーで登録に失敗する.
+ タグ名を指定しない場合、latestになる.
+ latestが最新イメージとは限らないので, タグ名は必ずつける.

### DockerHubレジストリへの登録
1. `$ docker login`
2. `$ docker image push {image:tag}`

### 端末で何もしないコマンド
+ `$ tail -f /dev/null`
+ コンテナを起動する際のコマンドとして使用することで、コンテナが自動で落ちるのを防ぐ手段として有効.
+ `$ docker container run --name {container} -d -p {head_port}:{tail_port} {image:tag} tail -f /dev/null`

### Dockerリモートホストへの接続
+ `$ docker -H ssh://{user_name}@{host_name} {docker_command}`


## Dockerネットワークの扱い方
+ Dockerネットワークの基本は, NAT
+ Dockerが提供するデフォルトのNAT用ネットワークは, bridge(ゲートウェイ)と呼ぶ.
+ bridgeは、コンテナの名前解決ができない. bridgeは、L2通信(MACアドレスによるARP解決)
+ コンテナのrunコマンド実行時に接続するネットワークを指定しないと、bridgeが選択される.
+ host(ネットワーク)は, ホストマシンのネットワークをそのまま使用する.
+ Dockerは仮想マシンと異なりホストとカーネルを共有し、リソースをコンテナ機能単位で分離している.
+ hostに属するコンテナのIPアドレスは、ホストネットワークのIPアドレスと同じになる. ポート番号も共有になる. e.g. ホストがポート80番を利用していたらコンテナで80ポートを利用できない.
+ host(ネットワーク)の利用は非推奨.
+ コンテナのIPアドレスは起動時に自動割当てになるので、ホスト名と名前解決によるコンテナ間の通信を行う.
+ 基本的にbridge(デフォルト)は使用しない.
+ コンテナのホスト名の解決は、各コンテナ自身にDNSが用意されているので、コンテナは自分自身に対して名前解決をリクエストする.(内部ではホストPCの名前解決を経由する)

### ネットワークの確認
+ `$ docker network ls`

### ポートの確認
+ `$ docker container port {container}`

### ネットワークの作成
+ `$ docker network create {network}`

### ネットワークの詳細確認
+ `$ docker network inspect {network}`

### ネットワークの削除
+ `$ docker network rm {network}`

### 使用されていないすべてのネットワークを削除
+ `$ docker network prune -f`

### 動的にネットワークへの接続を変更する
+ `$ docker network connect {network} {container}`
+ `$ docker network disconnect {network} {container}`

### コンテナのDNSサーバー設定の確認
+ `$ docker container exec {container} cat /etc/resolv.conf`
+ 他コンテナの名前解決(ホスト名)
+ `$ docker container exec {container} nslookup {container that you want to resolve} 127.0.0.1`

## コンテナのデータ永続化
+ イメージから展開されたコンテナに加えられた変更は、コンテナが破棄されると失われる(データの揮発性).
+ ロギングによる指定ファイルへの書き込みは、標準出力(stdout)と標準エラー出力(stderr).
+ 本番環境(本番Dockerホスト)でコンテナを稼働させた際に、発生したバグの原因究明と確認が大変そう.(Dockerを使わないともっと大変)

### 標準の出力させたログの確認
+ `$ docker container logs {container}`
+ コンテナは、Dockerホストの`/var/lib/docker/container/{container-ID}/{container-ID}-json.log`に保存される.

## データの永続化方法
1. そもそも大事なデータの管理にコンテナを使用しない. (DBだけ、普通のVMを使う)
2. コンテナとして動くOSが外部ストレージ(NFS, Samba, iSCSI)上に直接データを配置する.
3. Dockerの永続化手法(BindまたはVolume)を使用する.
+ 大規模で複雑な構成は, 1または2を推奨.

### Bindによるデータ永続化
+ Dockerホストの指定ディレクトリをコンテナファイルシステムにマウントする.
+ docker container run のオプション
+ `--mount type=bind, source={host_directory}, target={container_directory} [, readonly]`
+ `{container_directory}`が存在しない場合、自動生成される.

### Volumeによるデータ永続化
+ ユーザーがホスト側でデータを操作しないデータベースなどの用途に適している.
+ はじめにコンテナ用Volume(名前空間)をホスト側で生成(構成)する.
+ イメージの設定でコンテナがVolumeを利用できるように設定する.
+ Volumeを指定しない場合, 「Volume名がIDのものを新規作成して、それをマウントする」という挙動をするので、毎回コンテナ起動時に異なるVolumeが作成されるので、必ず明示的にVolume名を指定すべき.
+ `$ docker volume create {volume}`
+ `$ docker volume stop {volume}`
+ `$ docker volume ls`
+ `$ docker volume inspect {volume}`
+ `$ docker volume rm {volume}`
+ `$ docker volume prune [-f]`

#### コンテナ起動時のVolume指定オプション
+ `--mount type={volume}, target={container_directory}`



