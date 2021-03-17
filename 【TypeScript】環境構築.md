## インストール

前提としてNode.jsが必要。

[公式サイト](https://www.typescriptlang.org/)のコマンドでTypeScriptをインストールする。
```
    npm install typescript
    
    npx tsc
```
npxはローカルのnpmパッケージを実行するコマンドみたい。  
詳細はこちらに書いてある。[「npx」でローカルパッケージを手軽に実行しよう](https://qiita.com/tonkotsuboy_com/items/8227f5993769c3df533d)

## ビルドしてみる

下記フォルダ構成を作成する。
```
    project/
    |--src/
    |   |--ts/
    |   |--js/
    |--dist/
        |--ts/
        |--js/
```

HTMLとTypeScriptを書く。

HTML:
```index.HTML
<!DOCTYPE html>
<html>
  <head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8">
    <script type="text/javascript" src="js/app.js"></script>
    <title>sample</title>
  </head>
  <body>
    <div>TypeScriptの練習</div>
  </body>
</html>
```
TypeScript:
```app.ts
namespace module1 {
    export class foo { }
}

var foo = new module1.foo();
console.log(foo);
```

TypeScriptをコンパイルしてみる。
```
npx tsc src/ts/app.ts --outDir dist/ts
```

ブラウザで開いてconsole.logに`foo{}`が出力されていれば成功。

## Gulpとの連携

GulpはNode.jsを使ったタスクランナーで、ビルドみたいな定型作業を登録しておくと自動実行できる。

```
    // まずはnode.js環境を作成
    npm init
    
    // Gulpをインストール
    npm install gulp -s
    
    // TypeScriptコンパイラもインストール
    npm install gulp-typescript -s
```

gulpfileを作って、ファイル更新時にブラウザが自動更新されるようにする。

```gulpfile.js
    var gulp = require('gulp');
    var typescript = require('gulp-typescript');
    var del = require('del');

    // distフォルダを空に
    function clean_dist() {
        return del.sync(['dist/*']);
    };

    // src/tsをコンパイルしてdist/jsに展開
    function compile_ts() {
        return gulp.src(['src/ts/*.ts'])
            .pipe(typescript())
            .js
            .pipe(gulp.dest('dist/js/'));
    };

    // HTMLをdistへコピーする
    function copy_html() {
        return gulp.src(['src/*.html'])
            .pipe(gulp.dest('dist/'));
    };

    // ts,htmlが編集されたらタスクを再実行
    function watch() {
        gulp.watch('src/ts/*.ts', gulp.task(compile_ts));
        gulp.watch('src/*.html', gulp.task(copy_html));
    };

    var browserSync = require('browser-sync').create();

    // filesで指定したファイルが更新された時にリロードしてくれる
    function server() {
        browserSync.init({
            server: {
                baseDir: 'dist'
            },
            files: ['dist/*']
        });
    };

    // gulpコマンドで実行するデフォルトタスク
    gulp.task('default', gulp.series(gulp.parallel(
        clean_dist,
        compile_ts,
        copy_html,
        server,
        watch
    ), function () {
        // タスクの記述
    }));
```

```
    // gulpfile.jsで使用するパッケージをインストール
    npm install del browser-sync -s
```

gulpコマンドで実行して、ファイル変更時に自動反映されるか確認する。
```
    gulp
```


## 参考リンク
* [TypeScript超入門：とりあえず動く環境を作る](https://qiita.com/ringtail003/items/40c7e74b72ce5a371c46)
* [Gulp4の変更点と新しい書き方](https://qiita.com/manabuyasuda/items/0971dbd3729cf68f87fb)