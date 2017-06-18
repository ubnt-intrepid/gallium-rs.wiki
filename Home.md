Welcome to the git-server wiki!

# Philosophy
このプロジェクトは、以下の機能を実装したGitリポジトリのホスティングサービス
を構築し、その有用性を検証することを目的とする。
* OStatus/ActivityPub によるインスタンス間の連携
* 分散型のSNS向けプロトコルによる、複数種のサービスの連携

## Why for "distributed SNS"
* Qiitadon や Mathtodon の登場  
  Qiitadon自体はMastodonにコードハイライティングを付与したものに過ぎない。
  リポジトリ自体を共有可能にしてみれば面白いのでは？

## 当面の課題
* そもそもWebサービス構築に関する知識に乏しいので、実装する機能は吟味しつつ最小限に留める
  - Git 本体が提供している機能（`git http-backend`など）を積極的に使用する
    + CGI をIronで動かす方法
* "Rustで実装されたGitホスティングサービス"という点を重視したい。ありふれた発想なのですでに完成された実装があるのかもしれないが…
* フロント側はどうするの