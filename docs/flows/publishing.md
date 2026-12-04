# Comfy Registry への公開

リポジトリは [magichan-lab/ComfyUI-LoRA-Dataset-Prep](https://github.com/magichan-lab/ComfyUI-LoRA-Dataset-Prep) です。ノード識別子は `MagichanLab_LoRADatasetPrep`、表示名は `LoRA Dataset Prep (Batch Upscale + Caption)`、同梱ワークフローは `lora_dataset_preparation.json` です。

1. [Comfy Registry](https://registry.comfy.org/) で Publisher を作成し、[`pyproject.toml`](../../pyproject.toml) の `PublisherId` を実際の ID に変更します。
2. Registry の公開用 API キーを作成し、[公式の公開手順](https://docs.comfy.org/registry/publishing)に従って `comfy node publish` または GitHub Actions で公開します。現在のバージョンは `pyproject.toml` の `1.0.0RC1` です。
3. 公開後、ComfyUI Manager から検索・インストールできることと、同梱ワークフローが読み込めることを確認します。

Registry は ComfyUI Manager の検索・インストール基盤です。Manager の文書には従来の `custom-node-list.json` への PR 方式も記載されていますが、新規公開では Registry の手順を優先します。
