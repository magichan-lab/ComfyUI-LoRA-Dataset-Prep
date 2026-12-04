# ComfyUI LoRA Dataset Prep

English | [日本語](README.ja.md)

A ComfyUI custom node that prepares an image folder for LoRA training. It resizes images while preserving their aspect ratios and generates matching captions from the original images. Captions use Qwen3.5-9B by default and can focus on the subject you choose. An optional ComfyUI upscale model, such as RealESRGAN, can enlarge images.

## Install

Once available in ComfyUI Manager, search for **ComfyUI LoRA Dataset Prep** and install it. Until then, clone this repository into `ComfyUI/custom_nodes/`, run `pip install -r requirements.txt` in the Python environment used by ComfyUI, and restart ComfyUI.

To use an upscale model, place a compatible `.pth` file in `ComfyUI/models/upscale_models/`. Models are not included. The default Qwen3.5-9B model is downloaded from Hugging Face on first use. Check the model providers' licenses and terms before use.

## Prepare a dataset

1. Drag [the included workflow](workflows/lora_dataset_preparation.json) into ComfyUI.
2. Set `source_folder` to a folder of images and `output_folder` to a different folder. Relative paths use the ComfyUI process's working directory.
3. Choose a `training_focus` and replace the example `trigger_word` (`subject`) with your training term. Leave `trigger_word` empty to omit it from captions. For `training_focus=custom`, enter the required `custom_focus` instruction.
4. The workflow connects `UpscaleModelLoader` to `upscale_model`. Select an installed model. To use Lanczos resizing instead, disconnect the model and set `upscale_mode` to `lanczos`.
5. Run the queue. Open `review_index.html` in the output folder and review the images and captions before training.

`training_focus` supports `auto`, `person`, `object`, `background`, `outfit`, `item`, `pose`, `art_style`, `visual_effect`, `expression`, `camera_angle`, `composition`, `logo`, `symbol`, and `custom`. You can also add instructions with `custom_focus` for any focus.

## Inputs and outputs

The node reads JPG, PNG, WebP, BMP, and TIFF files directly inside `source_folder`. It creates a `filename.png` and `filename.txt` pair for each processed image, plus `prep_report.csv` and `review_index.html` in `output_folder`. The review page includes completed, skipped, and failed images. Click a thumbnail to open its output at full size. Source images are not changed.

`min_short_side` sets the enlargement target for the short side; `max_long_side` caps the long side. The aspect ratio is preserved and the long-side limit takes priority, so very tall or wide images may stay below the short-side target. Captions are generated from the original images before resizing or upscaling. `skip_existing` skips an image when both output files already exist. To regenerate captions after changing the focus, turn it off; back up any manually edited captions before doing so.

Images with the same base name, including names that differ only by extension or letter case, cause an error. VRAM use and processing time depend on the caption model and image size.

## Before training

Generated captions may contain errors or unwanted descriptions. Review the output and check the rights and permitted use of your source images, including images of people.
