# ROS2 環境の構築手順
このマニュアルでは、ROS2（Robot Operating System 2）環境をDockerコンテナを使用して構築する方法を説明します。以下の手順では、UbuntuがインストールされたリモートサーバーにTera Termを使って接続し、DockerコンテナをビルドしてROS2環境をセットアップします。

## 1. Tera Termのインストール  
Tera Termは、SSHを使用してリモートサーバーに接続するためのターミナルエミュレータです。（Windowsのみでしか使えない。）以下のアイコンをタッチするとインストール画面に切り替わります。

[<img width="256" height="256" alt="teraterm_256x256" src="https://github.com/user-attachments/assets/cf705c45-5e68-461e-b880-37c462fbf9fc" />](https://forest.watch.impress.co.jp/library/software/utf8teraterm/)

## 2. SSH接続
サーバーにSSH接続してターミナル操作を行います。以下の手順でTera Termを使用します。
#### 2.1 IPアドレスを入力
「Host」欄にサーバーのIPアドレス（例: 192.168.100.232）を入力します。

<img width="415" height="220" alt="demo1" src="https://github.com/user-attachments/assets/2ce4ab76-b400-4b8c-8910-362b6dd3bc97" />

#### 2.2 ユーザー名とパスワードを入力
ユーザー名を入力するプロンプトが表示されたら、サーバーのユーザー名とパスワードを入力します。

<img width="528" height="389" alt="demo2" src="https://github.com/user-attachments/assets/17d571e4-0e99-4c6d-a1d9-3c9ae7f9f173" />

#### 2.3 接続の確認
認証が成功すると、ターミナル画面が開き、以下のようにコマンド入力が可能になります。

<img width="810" height="483" alt="demo3" src="https://github.com/user-attachments/assets/d0a8e058-0f38-4d24-9780-852a6a26a9e9" />

## 3. Dockerfileのビルドとコンテナの起動
以下のコマンドをターミナルで実行し、ROS2環境を構築します。

#### 3.1 リポジトリのクローン
ROS2用のDockerfileを含むリポジトリをクローンします。
```
git clone https://github.com/KBKN-Autonomous-Robotics-Lab/orange_ros2_docker.git
```

#### 3.2 ディレクトリに移動
クローンしたリポジトリのディレクトリに移動します。
```
cd orange_ros2_docker
```

#### 3.3  Dockerイメージのビルド
Dockerfileを使用してDockerイメージをビルドします。この処理はPCの性能やネットワーク環境により30分～1時間程度かかる場合があります。
```
bash build.sh
```

#### 3.4 コンテナの実行
ビルドしたDockerイメージを使用してコンテナを起動します。
```
bash livox_runLite.sh
```

#### 3.5 動作確認
ローカルPCのブラウザで`IPアドレス+ポート番号6080`にアクセスし、ROS2環境が正しく動作しているか確認します。  

（例: http://192.168.100.232:6080/ ）

## トラブルシューティング
以下のコマンドを使用して、Dockerコンテナの状態を確認したり、再起動したりできます。
#### 1. 動作中のコンテナを確認
現在稼働しているDockerコンテナを一覧表示します。
```
docker ps
```

#### 2. すべてのコンテナを確認
停止中のコンテナも含めて一覧表示します。
``` 
docker ps -a
```

#### 3. コンテナの再起動
コンテナが停止している場合、以下のコマンドで再起動できます。
``` 
docker restart <コンテナID>
```
コンテナIDは`docker ps -a`で確認してください。
