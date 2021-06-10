
# sacluster

さくらのクラウドを利用したクラスタ構築に特化したクラスタ構築時にユーザの手間を軽減するスクリプトシステム <br>__（現在はクラスタ構築の機能のみ公開中）__

<br>

# Features

ユーザーがクラスタ構築のためのパラメータを指定するとSaclusterはAPIを生成し、実行します。<br>
設定はテンプレート化されるため、同じ構造のクラスタを構築する際はパラメータを再度指定する必要はありません。

### saclusterのメリット
- 少数のパラメータで簡単にクラスタ構築が可能
- 構築の際、画面に向き合う必要がない
- 何度も同じ設定を行う必要がない

### saclusterの主な機能
- クラスタ構築　（公開済）
- クラスタ起動 （7/15_公開予定）
- クラスタ停止 （7/15_公開予定）
- クラスタ削除 (7/15_公開予定)
- クラスタ変更 (7/15_公開予定)

<br>

# DEMO

### saclusterのデモ動画

<br>

![名称未設定](https://user-images.githubusercontent.com/32956197/121409560-9f528a80-c99c-11eb-9967-7e092c406f56.gif)

<br>

# Requirement

saclusterを動かすのに必要なライブラリなど

* OS: macOS Big Sur、macOS Catalina
* Python 3.7.7
* pip 20.1.1 

自動インストールされるpythonパッケージ
* json 0.1.1
* json schema 3.2.0
* requests 2.23.0
* pandas 1.0.3


<br>

# Usage

__プロトタイプの実行方法__

```bash
git clone https://github.com/hpc-team2020/sacluster.git
# pythonパッケージの自動インストール
pip install Mockup-0.0.1.tar.gz
# クラスタ構築
python lib/command/command_pro.py [オプション]
```

<br>

__オプション一覧__


| オプション | パラメータの有無 | パラメータ（有の場合） | 説明 |
| ------------- | ------------- | ------------- | ------------- |
| -i  | 有 | 読み込みconfigファイルのディレクトリ | configファイルを sacluster/config/config.json 以外のファイルを読み込む |
| -d | 有 | configファイル出力のためのディレクトリ | configファイルを sacluster/config 以外のディレクトリに出力する |
| -p | 無 | - | configファイルを sacluster/config 以外のディレクトリに出力する際、親ディレクトリを作成する |
| -o | 無 | - | 標準ファイル出力を行う |
| -v | 無 | - | dedugレベル以上のログ出力を行う |
| -a | 無 | - | クラスタ作成後、自動起動を行う |
| -dryrun | 無 | - | 試運転モード(API を仕様しない処理のみ実行) |

<br>

# Author

* 作成者： Sho Tsukiyama（＠ShoTsukiyama）, Keigo Takahira（@k-takahi）, Saki Masui（＠saki0311）
* 所属： Kyushu Institute of Technology
* E-mail:sakura.hpc2020@gmail.com　（担当：益井）

* About us: https://qiita.com/hpc2020

<br>

# License

sacluster is under [Appach2.0 license](https://www.apache.org/licenses/LICENSE-2.0).
