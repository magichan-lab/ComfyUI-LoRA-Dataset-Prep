# 構成

| ファイル | 役割 |
| --- | --- |
| [`__init__.py`](../../__init__.py) | ComfyUI にノードのマッピングを公開 |
| [`nodes.py`](../../nodes.py) | 入力検証、画像列挙、VLM によるキャプション生成、画像のサイズ調整、出力 |
| [`caption_prompt.py`](../../caption_prompt.py) | 学習対象別の指示文とキャプションの整形 |
| [`review.py`](../../review.py) | 出力画像とキャプションの確認ページ生成 |
| [`requirements.txt`](../../requirements.txt) | ComfyUI Manager から導入する依存関係 |
| [`pyproject.toml`](../../pyproject.toml) | パッケージ情報と Comfy Registry のメタデータ |
| [`workflows/lora_dataset_preparation.json`](../../workflows/lora_dataset_preparation.json) | 同梱する ComfyUI ワークフロー |
| [`test_caption_prompt.py`](../../test_caption_prompt.py)、[`test_review.py`](../../test_review.py) | 指示文、ワークフロー設定、確認ページのテスト |

`LoRADatasetPrep.execute` は入力フォルダーの画像を列挙し、同名の出力ペアが揃っている画像をスキップします。処理対象では元画像からキャプションを生成した後、画像をサイズ調整して PNG とテキストを保存します。最後に処理結果の CSV と確認ページを生成します。

ノード識別子は `MagichanLab_LoRADatasetPrep`、表示名は `LoRA Dataset Prep (Batch Upscale + Caption)` です。
