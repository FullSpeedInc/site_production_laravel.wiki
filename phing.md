### 設定ファイル

build.xml

### 実行コマンド

```
$ vendor/bin/phing build
```

### やること

1. php-cs-fixerでコードスタイルを合わせる

2. syntaxCheckでステージングにあがっているphpファイルに構文エラーがないかチェック  
実行ファイルは__syntaxCheck__

(3. phpunit実行)