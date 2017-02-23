## 環境構築（途中でくじけた。。。）

興味本位でDocker使ってみた。<br>
Windows10 Pro(64bit)以上の場合は、[Docker Platform](https://www.docker.com/products/docker)で環境構築が可能な模様。<br>
それ未満は、Docker Toolboxで環境構築する必要がある。<br>
ここではDocker Toolboxで環境構築を進める。

* **Docker Toolbox**<br>
 * **ダウンロード／インストール**<br>
   [Docker Toolbox](https://www.docker.com/products/docker-toolbox)をダウンロードし、インストールする。

 * **Docker Quickstart Terminalを起動し、動作確認する。**<br>
   ターミナルに、下記コマンドを入力し、実行。「Hello from Docker.」とメッセージが表示されればOK。<br>
   `$ docker run hello-world`

* **Python + Anacondaのダウンロード／インストール**<br>
[こちら](https://www.continuum.io/blog/developer-blog/anaconda-and-docker-better-together-reproducible-data-science)の「Using Anaconda Images with Docker」を参考にした。<br>
以下、miniconda3がなんとなく嫌だったので、anaconda3の場合のコマンド。<br>
※Docker Quickstart Terminal上で入力するコマンド。
 * `$ docker pull continuumio/anaconda3`
 * `$ docker run -i -t continuumio/anaconda3 /bin/bash`
 * `$ python3 -c "print(10*20)"`
 * `$ exit`
 * `$ docker ps -a`
 * `$ docker commit コンテナID リポジトリ名:タグ名`
 * `$ docker images`
 * `$ docker run -i -t リポジトリ名:タグ名 /bin/bash`