# ComfyUI LoRA Dataset Prep

[English](README.md) | 日本語

ComfyUI で画像フォルダーから LoRA 学習用の画像と同名のキャプションを一括生成するカスタムノードです。縦横比を保って画像サイズを調整し、元画像からキャプションを作成します。キャプションには既定で Qwen3.5-9B を使い、学習対象に合わせて記述の重点を選べます。必要に応じて RealESRGAN などの ComfyUI アップスケールモデルも利用できます。

## インストール

ComfyUI Manager で公開された後は、**ComfyUI LoRA Dataset Prep** を検索してインストールできます。公開前は、このリポジトリを `ComfyUI/custom_nodes/` にクローンし、ComfyUI と同じ Python 環境で `pip install -r requirements.txt` を実行してください。その後 ComfyUI を再起動します。

アップスケールモデルを使う場合は、対応する `.pth` ファイルを `ComfyUI/models/upscale_models/` に配置してください。モデル本体は同梱していません。既定の Qwen3.5-9B は初回利用時に Hugging Face からダウンロードされます。各モデルのライセンスと利用条件を確認してください。

## データセットを作る

1. [同梱ワークフロー](workflows/lora_dataset_preparation.json)を ComfyUI の画面へドラッグして読み込みます。
2. `source_folder` に画像フォルダー、`output_folder` に別の出力フォルダーを指定します。相対パスは ComfyUI プロセスの作業ディレクトリを基準にします。
3. `training_focus` で学習対象を選び、`trigger_word` の例示値 `subject` を学習用の語句に変更します。キャプションに語句を付けない場合は空欄にします。`training_focus=custom` を選んだ場合は、必須の `custom_focus` を入力します。
4. 同梱ワークフローでは `UpscaleModelLoader` が `upscale_model` に接続されています。インストール済みのモデルを選んでください。Lanczos でサイズ変更する場合はモデルの接続を外し、`upscale_mode` を `lanczos` にします。
5. Queue を実行します。出力フォルダーの `review_index.html` を開き、学習前に画像とキャプションを確認してください。

`training_focus` には `auto`、`person`、`object`、`background`、`outfit`、`item`、`pose`、`art_style`、`visual_effect`、`expression`、`camera_angle`、`composition`、`logo`、`symbol`、`custom` を指定できます。どの対象でも `custom_focus` で指示を追加できます。

## 入力と出力

`source_folder` 直下の JPG、PNG、WebP、BMP、TIFF を読み込みます。処理した画像ごとに `ファイル名.png` と `ファイル名.txt` のペアを作り、`output_folder` に `prep_report.csv` と `review_index.html` も出力します。確認用一覧には作成済み、スキップ済み、処理失敗の画像を表示します。サムネイルをクリックすると出力画像を元のサイズで開けます。元画像は変更しません。

`min_short_side` は短辺の拡大目標、`max_long_side` は長辺の上限です。縦横比を保ち、長辺の上限を優先するため、極端な縦長・横長画像では短辺が目標に達しないことがあります。キャプションはサイズ変更やアップスケール前の元画像から作成します。`skip_existing` が有効な場合、画像とキャプションの両方が既にある画像をスキップします。学習対象を変えてキャプションを作り直す場合は無効にしてください。手作業で編集したキャプションがある場合は、上書き前に退避してください。

拡張子や大文字小文字だけが異なる同名の入力画像があるとエラーになります。VRAM 使用量と処理時間はキャプションモデルと画像サイズによって変わります。

## 学習前の確認

自動生成されたキャプションには誤記や不要な描写が含まれる場合があります。出力を確認し、人物画像を含め、元画像の権利と利用可能な範囲も確認してください。
