## 概要
MVC フレームワークへの理解を深めるために、Laravel 等の既存フレームワークを使わずに、PHP のフルスクラッチで簡易フォーラムサイトを作成してみました。  
以下のUdemy講座を参考に、機能をアレンジする形でサイトを作成してみました。  
* Object Oriented PHP & MVC  
https://www.udemy.com/course/object-oriented-php-mvc/

## フレームワークの概要
#### ・ディレクトリ構成
![ディレクトリ構成](https://user-images.githubusercontent.com/82363855/118658809-b253be00-b827-11eb-93cb-38e1f6e45654.png)

ルートディレクトリは、「.htaccess」ファイル、「public」「app」ディレクトリ、から構成されます。
  
**1.「.htaccess」ファイル**  
「http://test.kohosoda.com/path」で受け取った URL を「http://test.kohosoda.com/public/path」と書き換えます。  
これによって、必ず public 以下のディレクリにアクセスさせます。

**2.「public」ディレクトリ**  
まず、public ディレクトリ内の .htaccess によって、「http://test.kohosoda.com/public/path」と受け取った URL を「http://test.kohosoda.com/public/index.php?path」と書き換えます。(実際には「index.php?[controller名]/[method名]/[パラメータ]」という形式となります)  
これによって、全てのアクセスが public ディレクトリ内の index.php に集められます。また、URLパスをクエリパラメータとして受け取るようにします。  
index.php 内では「require_once」コマンドを利用して、実際には「/app/bootstrap.php」を読み込みます。

**3.「app」ディレクトリ**  
アプリを構成するためのメインのディレクトリです。具体的には、以下のような各ディレクトリに分かれています。

* config ディレクトリ  
DB接続用のパラメータやアプリのルートパス等の設定情報を保存するために利用します。

* controllers ディレクトリ  
Controller を保管するディレクトリです。

* helpers ディレクトリ  
繰り返して使う機能をヘルパー関数として用意します。

* libraries ディレクトリ    
フレームワークのコアとなるプログラムが配置されるディレクトリです。
特に、Core.php ファイルでは、「index.php?[controller名]/[method名]/[パラメータ]」というURLを処理して、指定された「Controller」の「Method」を実行するという機能を実装しています。
その他にも、Controller.php (Controller の親クラス) と Database.php (Model が利用するDB接続用のクラス) を用意しています。

* models ディレクトリ  
Model を保管するディレクトリです。

* views ディレクトリ  
ユーザーに対して見た目を返すための、HTMLファイルを保管するディレクトリです。