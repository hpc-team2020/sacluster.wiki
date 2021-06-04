# sacluster

クラスタ構築に特化したクラスタ構築時にユーザの手間を軽減するスクリプトシステム


# DEMO

"sacluster"の魅力が直感的に伝えわるデモ動画や図解を載せる

# Features

"sacluster"のセールスポイントや差別化などを説明する

# Requirement

"sacluster"を動かすのに必要なライブラリなどを列挙する

* OS: macOS Big Sur、macOS Catalina
* Python 3.7.7
* pip 20.1.1 

自動インストールされるpythonパッケージ
* json 0.1.1
* json schema 3.2.0
* requests 2.23.0
* pandas 1.0.3

# Usage

プロトタイプの実行方法

```bash
git clone https://github.com/hpc-team2020/sacluster.git
# pythonパッケージの自動インストール
pip install Mockup-0.0.1.tar.gz
# クラスタ構築
python lib/command/command_pro.py [オプション]
```

<br>
オプション一覧


| オプション | パラメータの有無 | パラメータ（有の場合） | 説明 |
| ------------- | ------------- | ------------- | ------------- |
| -i  | 有 | 読み込みconfigファイルのディレクトリ | configファイルを sacluster/config/config.json 以外のファイルを読み込む |
| -d | 有 | configファイル出力のためのディレクトリ | configファイルを sacluster/config 以外のディレクトリに出力する |
| -p | 無 | - | configファイルを sacluster/config 以外のディレクトリに出力する際、親ディレクトリを作成する |
| -o | 無 | - | 標準ファイル出力を行う |
| -v | 無 | - | dedugレベル以上のログ出力を行う |
| -a | 無 | - | クラスタ作成後、自動起動を行う |
| -dryrun | 無 | - | 試運転モード(API を仕様しない処理のみ実行) |


# Author

* 作成者： Sho Tsukiyama（＠ShoTsukiyama）, Keigo Takahira（@k-takahi）, Saki Masui（＠saki0311）
* 所属： Kyushu Institute of Technology
* E-mail:sakura.hpc2020@gmail.com

* About us: https://qiita.com/hpc2020

# License

"sacluster" is under [Appach2.0 license](https://ja.wikipedia.org/wiki/Apache_License).
