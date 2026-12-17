---
title: 動くだけで終らせないDocker入門!データ永続化からイメージ軽量化・公開まで
tags:
  - Docker
private: false
updated_at: '2026-12-17T22:28:40+09:00'
id: 6edb5c140fdcc0b32764
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

# 1.はじめに
Dockerとは、アプリケーションとその実行に必要な環境をコンテナにまとめる技術です。実行環境をコード化することで、環境構築の手間を省き、環境の違いを吸収し、環境を軽量化して扱うことができます。

しかし、単にコンテナを動かすだけでは、コンテナの削除でデータが消えたり、イメージが重くてデプロイに時間がかかります。それらを解決するために本記事では、Dockerのインストールからデータ永続化や軽量化、公開までを解説します。具体的にはPython(Flask)でWordPressとcode-serverをVolumeとマルチステージビルドを使って動かします。最後に、Dockerhubへのpushをします。

# 2.環境
## 検証環境
本記事のコマンドや動作は、以下の環境で確認しています。

- OS: Windows 11 + WSL2 (Ubuntu 26.04.1 LTS)
- Docker Engine: 29.10.2
- Docker Compose: v5.8.1


# 3.1 Dockerのインストール
[公式ドキュメント](https://docs.docker.com/engine/install/ubuntu/)に沿ってインストールを行います。
**GPG keyの追加**
GPG key(GNU Privacy Guard)とは、デジタル署名の検証鍵です。ここでは、ダウンロードするDockerパッケージの真正性を示します。
サーバのなりすましや中間者攻撃から通信路を保護するため、認証局(ca)を通します。
```bash
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings # rwx
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc # all +(add) read
```
(インストールあるある)
`mkdir`でなく、`install -d`を使うことでディレクトリの作成と権限付与を1つのコマンドで実行できます。

**aptにDockerリポジトリの情報を追加**
aptに公式リポジトリの情報を登録します。
```bash
# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

**Dockerパッケージのインストール**
```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Dockerの起動確認**
```bash
sudo systemctl status docker
# もしくは
sudo systemctl start docker
```

**Dockerコンテナがpullできるか確認**
```bash
sudo docker run hello-world
```

# 3.2 Docker Hubにログインする
Docker hubはddos攻撃を防ぐため、同一IPからの大量のイメージのPullをブロックしています。そのため、(Docker hub)[https://hub.docker.com/]のアカウントを作成して下さい。
その後、cliからログインして下さい。
```bash
sudo docker login 
```
Login succeededと出力されれば完了です。
# 3.3 WEBサーバ(Nginx)を構築する
dockerコマンドを用いてnginxコンテナを立ててみます。
コンテナで立てたnginxにhttpアクセスするために`-p`オプションを用いてポートフォワードを行います。
今回はWSL上でコンテナを立てているので、ホストPC内のポートはWSL側で(WSL2の機能でWindows側の8080とつながっているらしい)です。
```bash
# sudo docker run -p ホストPC内のポート:コンテナのポート　イメージ名
sudo docker run -p 8080:80 nginx
```
以下のように、ホストPC内で`http://localhost:8080`で表示されます。
![alt text](https://raw.githubusercontent.com/konitann/qiita-content/main/public/show-nginx.png)
立ち上げたコンテナは`Ctrl + C`で終了できます。
# 3.4 WordPressを構築する
Wordpressはサイトを構築できるCMSと呼ばれるアプリケーションです。CMSとは、Contents Management SystemでHTMLやCSSなどを知らずにWEBサイトを構築し、公開できます。今回はWordpressにログインするためのidやpassword、サイト情報をDBに保存するためにMySQLのコンテナも作成します。
WordpressとMySQLのコンテナをつなぐためにコンテナ用のネットワークを作成します。
```bash
sudo docker network create <network名(wp-net等)>
```
## 3.4.1 MySQLの構築
Nginxの起動と違うところは、-dでバックグラウンド実行、--nameでコンテナに名前を設定します。wordpress側からコンテナ名を指定する際に、自動生成された名前になるためです。-eで環境変数を、--networkでnetworkに紐づけています。
```bash
sudo docker run -d --name mysql --network <network名> \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wordpress \
  -e MYSQL_PASSWORD=wordpress \
  mysql/mysql-server
```
## 3.4.1 Wordpressの構築
Wordpressの構築をします。WordpressのMySQLに対するユーザ名やパスワードホスト名を追加して下さい。
```bash
sudo docker run -d --network wp-net \
  -e WORDPRESS_DB_HOST=mysql \
  -e WORDPRESS_DB_USER=wordpress \
  -e WORDPRESS_DB_PASSWORD=wordpress \
  -p 8081:80 \
  wordpress
```
ホストPCで8081にアクセスして下さい。ポートは同じでもよいですが、8080が既存のコンテナに割り当てられていたり、ブラウザのキャッシュが残っていたりする可能性があるので、注意して下さい。

Wordpressの初期設定画面が表示されるので、ログインすると、Wordpressが使えます。パスワードを忘れた場合はMySQLのコンテナ内に入ってMySQLを更新するか、コンテナを削除してやり直す必要があります。

## 3.5 Volumeを用いたデータの永続化
### 3.5.1 データ永続化していない際の問題
先ほどのコンテナの状態を確認します。そしてmysqlコンテナを終了(kill)して削除(rm)します。killだけだと、`docker ps -a`で確認でき、止めただけです。
```bash
docker ps
CONTAINER ID   IMAGE                COMMAND                  CREATED          STATUS                    PORTS                                     NAMES
1b09a112152d   wordpress            "docker-entrypoint.s…"   7 seconds ago    Up 6 seconds              0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   dazzling_blackwell
600a6729432a   mysql/mysql-server   "/entrypoint.sh mysq…"   36 seconds ago   Up 34 seconds (healthy)   3306/tcp, 33060-33061/tcp                 mysql
```
```bash
docker kill mysql
docker rm 600a6729432a
```
再度3.4.1のMysqlの構築をして、8081にアクセスしても、初期設定を求められます。コンテナの削除でデータが消えてしまうためです。
### 3.5.2 Volumeを用いたデータの永続化
先ほど作成したディレクトリをVolumeとして共有するオプションは`-v`です。相対パスでなく、絶対パスを使用します。カレントディレクトリに`wordpress/db`と`wordpress/app`のディレクトリを作成します。このディレクトリをコンテナに共有します。
![alt text](https://raw.githubusercontent.com/konitann/qiita-content/main/public/docker-wordpress.jpeg)
MySQLの構築
```bash
sudo docker run -d --name mysql --network wp-net \
-v /home/user/flask-project/wordpress/db:/var/lib/mysql \
-e MYSQL_DATABASE=wordpress \
-e MYSQL_USER=wordpress \
-e MYSQL_PASSWORD=wordpress \
mysql/mysql-server
```
Wordpressの構築
```bash
$ sudo docker run -d --network wp-net \
-v /home/user/flask-project/wordpress/app/app:/var/www/html \
-e WORDPRESS_DB_HOST=mysql \
-e WORDPRESS_DB_USER=wordpress \
-e WORDPRESS_DB_PASSWORD=wordpress \
-p 8081:80 \
wordpress
```
そして、ホストPCの8081にアクセス → 初期設定 → mysqlコンテナのkill & rm → volume option 付でmysqlコンテナを起動して再度アクセスしてみます。今回は初期設定が求められずに、設定した内容が保存されています。ホストPCのdbディレクトリ内にMySQLのidbファイルが入っているのが確認できます。ちなみに、app内にはphpが入っていることを確認できます。

# 3.6 docker composeを用いた構築
docker composeは複数のコンテナを連携させたアプリケーションをまとめて管理、デプロイすることができるツールです。`docker-compose.yaml`にコンテナ(service)、network,volume等の設定を記述できます。
- 複数のコンテナの設定をdocker-compose.yamlで管理
- docker composeコマンドで複数のコンテナの起動・停止を管理
これらによって、開発環境の統一や再現性をもたせます。コンテナ間の起動順も記述できます。
ネットワークは自動で構築されます。以下が今までのdockerコマンドを`docker-compose.yaml`に落とし込んだものです。
```bash
services:
  mysql:
    image: mysql/mysql-server
    volumes:
      - ./db:/var/lib/mysql
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
  app:
    image: wordpress
    volumes:
      - ./app:/var/www/html
    environment:
      WORDPRESS_DB_HOST: mysql
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
    ports:
      - 8082:80
```
起動はdocker composeコマンドで一発でできます。
```bash
sudo docker compose up
```
その後、ホストPCの8082にアクセスできます。
## 3.6.1 docker compose コマンド
**コンテナをバックグラウンドで実行**
```bash
docker compose up -d
[+] up 2/2
 ✔ Container wordpress-mysql-1 Started                                                                                             0.5s
 ✔ Container wordpress-app-1   Started 
```
**コンテナの一覧**
起動しているコンテナの一覧が見えます。停止しているコンテナは`-a`を使います。
```bash
docker compose ps
NAME                IMAGE                COMMAND                  SERVICE   CREATED          STATUS                             PORTS
wordpress-app-1     wordpress            "docker-entrypoint.s…"   app       2 days ago       Up 19 seconds                      0.0.0.0:8082->80/tcp, [::]:8082->80/tcp
wordpress-mysql-1   mysql/mysql-server   "/entrypoint.sh mysq…"   mysql     41 minutes ago   Up 20 seconds (health: starting)   3306/tcp, 33060-33061/tcp
```
**コンテナの停止と削除**
起動時には自動構築されたネットワークも消されているのが確認できます。stopとrmを同時に行えるのがdownコマンドです。
```bash
docker compose down
[+] down 3/3
 ✔ Container wordpress-mysql-1 Removed                                                                                             1.1s
 ✔ Container wordpress-app-1   Removed                                                                                             1.5s
 ✔ Network wordpress_default   Removed
```

**コンテナのログ表示**
コンテナ名を指定しなければ、composeファイルで起動しているコンテナのログが表示されます。`-f`を追加すると、リアルタイムで出力されます。
```bash
docker compose logs mysql
mysql-1  | [Entrypoint] MySQL Docker Image 8.0.32-1.2.11-server
mysql-1  | [Entrypoint] Starting MySQL 8.0.32-1.2.11-server
mysql-1  | 2026-12-17T12:55:27.375539Z 0 [Warning] [MY-011068] [Server] The syntax '--skip-host-cache' is deprecated and will be removed in a future release. Please use SET GLOBAL host_cache_size=0 instead.
mysql-1  | 2026-12-17T12:55:27.380410Z 0 [System] [MY-010116] [Server] /usr/sbin/mysqld (mysqld 8.0.32) starting as process 1
mysql-1  | 2026-12-17T12:55:27.398472Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
mysql-1  | 2026-12-17T12:55:27.772278Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
mysql-1  | 2026-12-17T12:55:28.221210Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
mysql-1  | 2026-12-17T12:55:28.221356Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
mysql-1  | 2026-12-17T12:55:28.271766Z 0 [System] [MY-011323] [Server] X Plugin ready for connections. Bind-address: '::' port: 33060, socket: /var/run/mysqld/mysqlx.sock
mysql-1  | 2026-12-17T12:55:28.272377Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.0.32'  socket: '/var/lib/mysql/mysql.sock'  port: 3306  MySQL Community Server - GPL.
```
**コンテナ内でコマンドを実行**
`exec`で引数に渡すコマンドをコンテナの中で実行することができます。`id`コマンドでユーザ情報や、`bash`コマンドでデバッグに用いることができます。(bashが無い時はsh,ash,自分でコンテナイメージを作成等)DB操作などを用いることができます。コンテナ内に入るので、コンテナが起動していないと実行できません。

```bash
$ sudo docker compose exec mysql bash
\# ls /var/lib/mysql/wordpress
\# mysql -u wordpress -pwordpress
mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| performance_schema |
| wordpress          |
+--------------------+
3 rows in set (0.01 sec)
```
間違った表現なので、怒られそうですが、SSHで接続している感覚に近いです。(コンテナは1プロセスなので、SSHサーバをインストールしなければSSH接続できないためです。)

# 3.7 Dockerfileで独自イメージを作成
これまではDockerhubにある既にあるイメージをpullして起動していました。
今回は自分でイメージを作成します。これを用いて開発環境を作ります。
## 3.7.1 DockerfileでNginxを作成
自分でNginx WEBサーバのイメージを作成します。以下のようになります。
![alt text](https://raw.githubusercontent.com/konitann/qiita-content/main/public/dockerfile-nginx.jpeg)
イメージのもとになるDockerfileを作ります。
```bash
# ベースとなるイメージを指定します
FROM ubuntu:latest

# パッケージのインストールを行います
RUN apt-get update -y
RUN apt-get install -y nginx

# アプリケーションで利用するポートを指定します
EXPOSE 80

# イメージにインストールしたアプリケーション（今回はNginx）を起動するコマンドを指定します
CMD ["/usr/sbin/nginx", "-g", "daemon off;"]
```
イメージをtest-web:1でビルドします。:1でタグ付けをしています。
```bash
sudo docker build -t test-web:1 .
```
ビルドしたイメージを使用してコンテナを起動します。
```bash
sudo docker run -d -p 8085:80 test-web:1
```
ブラウザで8085にアクセスできるか確認します。
次に、WEBページを作成します。(index.html)
```bash
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>Dockerfileテスト</title>
</head>
<body>
Build docker image!!
好きなコメントを記述
</body>
</html>
```
次に、WEBサーバの設定ファイルを作成します。`code homepage.conf` コンテナ内の`/usr/share/nginx/html/`をWEBページとして公開しています。
```bash
pid /var/run/nginx.pid;

events {
    worker_connections 3;
}

http {
    server {
        root /usr/share/nginx/html/;
    }
}

```
先ほど作成したhtmlファイル、設定ファイルをコンテナ内にコピーするために、Dockerfileのパッケージインストールの後に追加します。
```bash
COPY ./index.html /usr/share/nginx/html/
COPY ./homepage.conf /etc/nginx/nginx.conf
```
イメージをbuild + 起動します。
```bash
sudo docker build -t test-web:2 # キャッシュが使われる
sudo docker run -d -p 8085:80 test-web:2
```
自分で作成したHTMLファイルが表示されるのが確認できます。

## 3.7.2 DockerfileでPython(Flaskフレームワーク)のアプリを作成
自分でPython環境のイメージを作成します。`Dockerfile`を用いて行います。Flaskは軽量なアプリケーション向きのPythonのフレームワークです。
事前に`index.py`を作成しておきます。
```bash
from flask import Flask
app = Flask(__name__)

@app.route("/",methods=['GET'])
def index():
    return "<h1>任意のコメントを記述してください</h1>"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080, debug=True)

```
以下を目指します。
![alt text](https://raw.githubusercontent.com/konitann/qiita-content/main/public/dockerfile-flask.jpeg)
### 3.7.2.1 Dockerfileの作成(Python)
```bash
# OS(bullseys)などベースとなるイメージの指定
FROM python:3.11-bullseye
# パッケージのインストール
RUN pip install Flask
# 作成したファイルをコンテナ内にコピー
WORKDIR /app
COPY . .
# アプリケーションで利用するポート指定
EXPOSE 8080
# イメージにインストールしたアプリで起動するコマンド
CMD ["python", "index.py"]

```
コンテナをイメージ名を指定してbuildします。
```bash
docker build -t flask-app .
```
作成したイメージは`docker images`で確認できます。今までpullしてきたイメージも確認できます。
```bash
docker run --rm -it -p 8080:8080 flask-app
```
その後、8080番にアクセスします。

# トラブルシューティング
## Dockerの動作確認で動かない場合
WSL2やコンテナ環境の場合、軽量化のために`systemd`が`false`になっている事があります。`System has not been booted with systemd as init system (PID 1). Cant operate`というエラーが出たら、`etc/wsl.conf`のbootセクションに`systemd=true`を追加して下さい。その後WSLの再起動もして下さい。
## Dockerイメージのpullができない

pullできず、失敗した場合はcurlできるか、DNS(`/etc/resolv.conf`)の設定を確認し、public DNSを使いましょう。
```bash
echo -e "nameserver 8.8.8.8\nnameserver 1.1.1.1" | sudo tee /etc/resolv.conf
```

