<div align="center">

# ScribbleDen

[English](README.md) · **日本語**

**1つのキャンバスに、みんなで描く。**

1つのHTMLファイルで動く共有お絵描きボード。部屋を開いてコードを共有すれば、友達と同じキャンバスにリアルタイムで描けます。接続はP2Pです。

he4dman個人のサイドプロジェクトです。アカウント不要、インストール不要。
ファイルを開けば遊べます。

[![Version](https://img.shields.io/badge/version-v1.6-blue)](https://github.com/he4dman/ScribbleDen/releases/tag/v1.6)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://he4dman.github.io/ScribbleDen/)

### [オンラインで試す](https://he4dman.github.io/ScribbleDen/) &nbsp;·&nbsp; [リリースをダウンロード](https://github.com/he4dman/ScribbleDen/releases/latest)

![ScribbleDen](docs/screenshots/scribbleden.png)

</div>

## ハイライト

- **共有キャンバス**: 部屋の全員が同じボードに、ライブで描きます
- **部屋コードとパスワード**: 参加は6文字のコード、パスワードは任意
- **ツール**: 色、カスタムカラー、消しゴム、元に戻す、ダークボード、PNG保存
- **ホスト管理**: ホストが部屋と描画を管理できます

## 新着情報

- **改名と移転**: このゲームは旧来の束から引退し、ScribbleDenとして個人の
  単体リポジトリに移りました。名前と更新チェック先以外、ゲーム自体は
  変わっていません。同じブラウザなら旧版の保存データも引き継がれます。

## はじめ方

### 方法1: オンラインで遊ぶ

[ライブデモ](https://he4dman.github.io/ScribbleDen/)を開いて遊んでください。

### 方法2: ダウンロードしてローカルで遊ぶ

[最新リリース](https://github.com/he4dman/ScribbleDen/releases/latest)から
`ScribbleDen.html`をダウンロードし、モダンブラウザで開いてください。
ファイルは自己完結型で、ソロプレイとローカルプレイはオフラインで動きます。

## 仕組みとプライバシー

オンラインルームはP2Pで、PeerJSシグナリングを使ってブラウザ同士を直接
つなぎます。ゲームサーバーもアカウントもありません。部屋コードを
一緒に遊ぶ相手に共有してください。

- **オンラインルームはインターネット接続が必要です**。シグナリング接続のためです。
  ソロプレイとローカルプレイは完全オフラインで動きます。
- **部屋の他のプレイヤーにはあなたのIPアドレスが見えます**。直接つなぐ
  P2P接続では常にそうなります。コードは信頼できる相手にだけ共有してください。
- **部屋はホストのブラウザが動かしています**。ホストが抜けると部屋は終わります。

どこにもアップロードされません。保存データはあなたの端末のブラウザ内に残ります。

## 既知の制限

- オンラインルームはPeerJSシグナリングのためインターネット接続が必要です
- 実機2台でのオンライン利用はまだ未検証です
- 保存した描画はブラウザ内にあります。サイトデータを消すと描画も消えます

## ライセンス

MIT。[LICENSE](LICENSE)を見てください。内蔵ライブラリはそれぞれのライセンスに従います。
