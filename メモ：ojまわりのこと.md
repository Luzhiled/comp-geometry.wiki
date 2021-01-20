＠ぼく

## テストの実行

`./` で `oj-verify run`

### local で別の config file(local.toml) を使ってテストを回す場合

`oj-verify --config-file ./.verify-helper/local.toml run`

## ドキュメント生成

`./` で `oj-verify docs`

## ローカルでの生成されたドキュメントの確認

`./.verify-helper/markdown` 下で `bundle exec jekyll serve` 実行、[ここ](http://localhost:4000) から確認
