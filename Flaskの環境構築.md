Pythonの開発環境はSpyderなどが標準でついていますが、クライアント側との連携を考慮してVSCodeで開発できるようにします。  
VSCodeが無い場合は、下記リンクからインストールしてください。
* [インストール手順（Windows版）](https://qiita.com/psychoroid/items/7d85ae6bade4a67aedb1)
* [インストーラの入手場所](https://code.visualstudio.com/)

# 仮想環境を作成

VSCodeのメニュー[Terminal]->[new Terminal]より統合ターミナルを開き、仮想環境を作成します。  
（Pythonは3.5以上）
```
py -m venv <仮想環境名>
```

`Ctrl`+`Shift`+`P`でコマンドパレットを開き、`Python: Select interpreter`コマンドを実行して仮想環境を選択します。

# Flaskのインストール

ターミナルで仮想環境に入り、パッケージのインストールができる状態にします。  
Flaskは、flaskパッケージをインストールすれば動作します。
```
pip install flask
```

# 動作確認

app.pyを作成し、最小構成で起動確認します。   
（起動ファイル名は環境変数「FLASK_APP」により指定されているようです。） 
```app.py
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello, World!'
```

`flask run`で表示されたURLに「Hello, World!」と表示されれば構築完了です。

# 参考リンク

* [VS CodeとFlaskによるWebアプリ開発「最初の一歩」](https://www.atmarkit.co.jp/ait/articles/1807/24/news024.html)
* [Installation — Flask Documentation](https://flask.palletsprojects.com/en/1.1.x/installation/)
* [Quickstart — Flask Documentation](https://flask.palletsprojects.com/en/1.1.x/quickstart/)