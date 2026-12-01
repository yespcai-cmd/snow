# ❄ ゆびさきスノー

スマホ（PC）のカメラにうつした手の **人差し指の先** から雪の結晶が出るWebアプリです。

- ☝ 指をたてる：雪の結晶が指先に出る
- 🖐 手をひらく：雪がたくさん出る
- ✊ にぎる：雪がとまる

手の認識は [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) をブラウザ上で動かしています。
カメラ映像は端末の外へ送信・保存されません。

## GitHub Pages で公開する手順

スマホのカメラは **https** のページでしか使えないため、GitHub Pages で公開するのが簡単です。

1. GitHubで新しいリポジトリを作る（例：`finger-snow`、Public）
2. このフォルダの `index.html` と `README.md` をアップロード（「Add file」→「Upload files」）
3. リポジトリの **Settings → Pages** を開く
4. **Source** を「Deploy from a branch」、Branch を `main` / `(root)` にして Save
5. 1〜2分後、`https://<あなたのユーザー名>.github.io/finger-snow/` で公開されます

## パソコンで試す

```
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000` を開きます（localhost はカメラが使えます）。

## 調整したいとき（index.html）

| 変えたいこと | 場所 |
| --- | --- |
| 雪の量（握る→ひらく） | `RATE_BY_COUNT`（1秒あたりの個数） |
| 雪の最大数 | `MAX_FLAKES` |
| 雪の大きさ | `spawn()` の `size` |
| 落ちる速さ | `spawn()` の `vy` |
| 背景の暗さ | `drawVideo()` の `rgba(5,12,40,.38)` |

## メモ

- 初回はモデルの読み込みに数秒かかります（ネット接続が必要です）
- 明るい場所で、手のひら全体がうつるように持つと認識が安定します
- 「📷 きりかえ」で前面/背面カメラを切りかえられます
