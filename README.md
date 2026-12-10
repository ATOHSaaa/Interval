# Interval

**立ち止まりたい人のための執筆エディタです。**

直近10秒間の入力ペースに上限（30回）を設けた、ブラウザだけで動くテキストエディタです。サーバーへの送信や保存機能はありません。

## 公開URL

| URL | 状態 |
|-----|------|
| [https://atohsaaa.github.io/Interval/](https://atohsaaa.github.io/Interval/) | 公開中（GitHub Pages、`main` ブランチ `/`、HTTP 200 を確認） |

カスタムドメイン（`cname`）は GitHub Pages 設定上なし。`interval.atohs.me` や `atohs.me/Interval/` は応答 404 のため未掲載。

## 主な機能

- **入力ペースの制限** — 直近10秒間の `input` イベントが30回に達すると、ゲージが上限表示になり、テキストエリアへの入力が一時停止します。30回未満に戻るまで待つと再開します。
- **負荷ゲージ** — 画面上部に、直近10秒間の入力回数（0〜30）とバーで現在の負荷を表示します。
- **ミニマルな執筆UI** — 和紙風の背景色と、テキストエリア中心のレイアウトです。

### フォントについて

CSS では `font-family: "Sawarabi Mincho", "Hiragino Mincho ProN", serif` と指定されていますが、`index.html` 内に Web フォント（Google Fonts 等）の読み込みはありません。そのため **Sawarabi Mincho は通常読み込まれず**、環境に応じて **Hiragino Mincho ProN**（macOS / iOS など）や **ブラウザの `serif` フォールバック** が使われます。

## 使い方

1. テキストエリアに文章を入力します。
2. 画面上部の「10秒間の負荷」で、直近10秒の入力回数を確認します。
3. 30回に達すると「言葉が溢れました。少し待ってください」と表示され、入力が止まります。直近10秒の入力回数が30未満に戻ると、再び入力できます。

**カウントの仕様（実装どおり）:** キー入力・貼り付け・削除など、テキストエリアで `input` イベントが発生するたびに1回カウントします（文字数ではありません）。1回の貼り付けで複数文字が入っても、イベントが1回ならカウントも1です。

入力内容はブラウザ上のメモリにのみ存在し、ページを閉じると失われます。

## ローカルでの動かし方

ビルド手順や `package.json` はありません。`index.html` をブラウザで開くか、静的ファイルサーバーで配信してください。

```bash
git clone https://github.com/ATOHSaaa/Interval.git
cd Interval
```

**ファイルを直接開く例（macOS）:**

```bash
open index.html
```

**簡易HTTPサーバーの例（Python 3）:**

```bash
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000/` を開きます。

## 使っている技術

- HTML5
- CSS（カスタムプロパティ、Flexbox）
- JavaScript（フレームワークなし、単一 HTML ファイルにスタイルとスクリプトを内包）

## 作者

伊藤祥太（あとーす）

- Web: [https://atohs.me](https://atohs.me)
- X: [@atohsaaa](https://x.com/atohsaaa)