* `sshd`
  - クライアントとのSSHインタラクション用
  - `AuthorizationKeysCommand` 経由で公開鍵情報を取得する点を除き，基本的にはただのSSHサーバ
    - `openssh-server`
    - `git` (`git-shell` が必要）
    - `AuthorizationKeysCommand` 用のコマンド（後で作る）
  - リポジトリのデータは `/data` にマウントする

* `postgres`
  - DB
  - 今は公開鍵情報のみ