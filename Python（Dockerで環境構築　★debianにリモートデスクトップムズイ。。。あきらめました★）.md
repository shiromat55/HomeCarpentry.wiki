## Python（Dockerで環境構築）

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
※「Docker Quickstart Terminal」上で入力するコマンド。<br>

 * **イメージファイルのダウンロード**<br>
   `$ docker pull continuumio/anaconda3`
 * **イメージの実行**<br>
   （runは実は、作成／実行の意味らしい。。。イメージがなければダウンロードし、あればそのまま起動。つまり、最初の手順のpullは割愛しても良い。)<br>
   `$ docker run -i -t continuumio/anaconda3 /bin/bash`
 * **コンテナから一時的に抜ける。**<br>
   `[Ctrl] + [p]キー` 続けて `[Ctrl] + [q]キー` を押下。
 * **稼働コンテナの一覧を表示してみる。**<br>
   ※-aオプションは、起動中、停止中も含めて全てのコンテナを表示する。次手順で起動中コンテナにアタッチするため、出力結果にあるCONTAINER IDを控えておく。<br>
   `$ docker ps -a`
 * **コンテナにアタッチ**<br>
   `$ docker attach [CONTAINER ID]`
 * **アタッチしたコンテナで動作しているOSのバージョンを確認してみる。**<br>
   `# cat /etc/debian_version`
 * **アタッチしたコンテナでpythonを実行してみる。**<br>
   `# python3 -c "print(10*20)"`
 * **GUIを入れてみる。**<br>
   [こちら](https://sites.google.com/site/desktopdebian/type)から好きなのを選ぶ。<br>
   以下、上記ページから自分のセンスで選んだやつ。<br>
   `apt-get install task-cinnamon-desktop`
 * **コンテナを終了する。**<br>
   `# exit`

* **トラブルシューティング**
 * 再起動しないのだが。。。
   [こちら](https://www.manabii.info/2015/05/solved-cannot-reboot-debian-jessie.html)がヒントになる？

----

未整理。。。。。




■docker run オプション
	
	●--name：コンテナ名を指定するオプション
		
		例) $ docker run --name shiromat55/debian8.5_python3.5_desktop:1.0
		
	●-p：ホストとコンテナのポートマッピング
		
		例）$ -p 3389:3389
		
	
	★リモートデスクトッププロトコルをインストール(Xfce)
		
		■参考
			http://qiita.com/oniipon/items/4fe3ba65d64d6eed231c
			https://www.hiroom2.com/2015/06/13/xrdp%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%96%B9%E6%B3%95/
			https://www.hiroom2.com/2015/06/01/xfce%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%96%B9%E6%B3%95/#sec-2
		apt-get --purge remove -y `dpkg --get-selections | grep gnome | cut -f 1`
		apt-get -f install -y
		apt-get --purge remove -y `dpkg --get-selections | grep deinstall | cut -f 1`
		apt-get -f install -y
		apt-get install -y xfce4 xfce4-goodies lightdm
		apt-get install -y sudo network-manager
		systemctl enable lightdm.service
		
	★Xfceへ接続
		
		echo "xfce4-session" > ~/.xsession
		
		apt-get --purge remove xscreensaver
		
	★ポート転送して起動
		
		
		docker run --name debian_python -p 3389:3389 -it shiromat55/debian8.5_python3.5_desktop:1.0 /bin/bash