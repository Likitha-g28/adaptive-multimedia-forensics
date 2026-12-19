# Adaptive Multi-Agent Multimedia Forensics (Colab edition)

Classifies images and videos as **authentic / human_manipulated / ai_generated**, with Grad-CAM localization,
a per-frame video timeline and a written report. Runs entirely on Google Colab + Google Drive. No Kaggle.

## Run it
1. Upload `mmforensics_colab.zip` to Google Drive: `MyDrive/mmforensics_data/code/`.
2. (Optional) add your own real clips; the notebook already builds all three video classes from Hugging Face.
3. Open `notebooks/colab_pipeline.ipynb` in Colab (GPU runtime) and run the cells top to bottom.

Everything is saved on Drive (checkpoints, dataset tar caches, fixed train/val splits). Training is resumable.
The notebook starts clean: old checkpoints/caches are moved to `_archive_<time>/` and never read.

## Data (see `configs/data_sources.yaml`)
| Source | Classes | Fetched from |
|---|---|---|
| CASIA v2 (optional) | authentic (Au), human_manipulated (Tp) | a Drive folder you supply via `--casia_root` (no verified non-Kaggle host for the images was found) |
| Synthetic manipulations | human_manipulated (splice, copy-move, inpaint, retouch) with exact masks | generated from your authentic images (`--synth_tamper`) |
| 140k Real and Fake Faces | authentic, ai_generated (StyleGAN) | Hugging Face mirror, or a Drive folder |
| AI-generated vs real images | authentic, ai_generated | Hugging Face repo, or a Drive folder |
| **OpenFake (2025)** | authentic, ai_generated (Flux, SD3.5, Midjourney v6/v7, DALL-E 3, Imagen) | `ComplexDataLab/OpenFake`, streamed |
| **LipSync-A** (video) | authentic (real clips) + human_manipulated (lip-sync forgeries of those clips) | `AnsonShe/LipSync-A`, selected files only (CC BY-NC-SA) |
| **TalkingHeadBench** (video) | ai_generated (LivePortrait, Hallo, Hallo2, AniPortrait, EmoPortrait) | `4lexmn/TalkingHeadBench`, selected clips only |
| Your own clips (video, optional) | authentic / human_manipulated | Drive folders you fill |

Run `python prepare_image_data.py --check` first to confirm each Hugging Face source is reachable.

## Video design
- Every clip is re-encoded to one format (256x256, 25 fps, mp4v, first 5 s) at training AND inference, so resolution/codec can't be a shortcut.
- A few frames per clip are added to the image dataset so the image agent sees video-codec artifacts. Frames of one video, and clips sharing a face identity, always stay on the same side of the train/val split.
- The video tab works as soon as the image agent exists (per-frame scoring, timeline, Grad-CAM on the most suspicious frames). A trained temporal head is blended in when available.

## Files
- `prepare_image_data.py`, `prepare_video_data.py`: dataset building (+ `manifest.csv`, Drive tar caches)
- `train_image.py`, `train_video.py`: resumable training (AMP, fixed grouped/stratified split, robustness augmentation)
- `diagnose_image.py`: per-source accuracy + JPEG/resize/blur robustness
- `inference_pipeline.py`, `app_gradio.py`: analysis + demo (image and video tabs)
- `eval_image.py`: confusion matrix, Grad-CAM grid, optional CASIA mask IoU (validation split only)
- `train_audio.py`, `train_fusion.py`: optional; untrained agents are never used at inference

## Limitations
- Video classes come from different datasets (LipSync-A real/forged, TalkingHeadBench generated); some dataset shortcuts can remain.
- Without real CASIA data, `human_manipulated` is synthetic (programmatic edits); expect weaker generalization to real-world edits. Add CASIA or other real edited images if you can.
- Class labels correlate with source; use `diagnose_image.py` to expose shortcuts.
