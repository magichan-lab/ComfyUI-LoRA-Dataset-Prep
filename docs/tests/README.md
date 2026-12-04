# テスト

リポジトリのルートで次を実行します。

```bash
python3 -m unittest discover -v
```

[`test_caption_prompt.py`](../../test_caption_prompt.py) は学習対象別の指示文、キャプションの整形、同梱ワークフローの接続と初期値を確認します。[`test_review.py`](../../test_review.py) は確認ページの表示、HTML のエスケープ、欠けた出力ペアの扱いを確認します。

画像の一括処理、VLM の読み込み、アップスケールモデルとの連携は、このユニットテストには含まれていません。公開前には ComfyUI 上で同梱ワークフローを実行して確認します。
