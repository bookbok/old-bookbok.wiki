## 問題

npmを利用してinstallしたりupgradeしたりする際にpermission deniedと表示されてしまう

## 原因

npmのディレクトリ権限がコマンド実行したユーザーと権限が違うため
(root権限のディレクトリになっているため、vagrantユーザーでは正常にアクセスできない)

## 解決策

1. `$ npm config get prefix`の実行結果が`/usr/local`で、その中に`lib/node_modules, bin, share`などのディレクトリがあることを確認する。
2. 各ディレクトリの権限を自分に変更するため、`sudo chown -R $(whoami) $(npm config get prefix)/{lib/node_modules,bin,share}`を実行する。

以上の工程で解決できる。