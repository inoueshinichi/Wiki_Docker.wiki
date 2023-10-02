# 主要なDockerコマンド

## 参考
+
+


## コンテナの扱い方

### イメージからのコンテナ起動
+ `$ docker container run <option> {image:tag} {command}`

#### <option>
| Option | 説明 |
| :-- | :-- |
| `--name {container_name}` | コンテナ名を指定 |
| `--detach, -d` | コンテナの削除を回避して端末から抜ける(コンテナは起動したまま) |
| `--publish list {docker_port}:{host_port}, -p {docker_port}:{host_port}` | ホストからコンテナへのポートフォワーディング |

