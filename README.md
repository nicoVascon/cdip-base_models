# cdip-base_models — base computer-vision models for CDIP

The third-party computer-vision models used by the Compressed-Domain Image Processing (CDIP) projects, each modified
to work on learned-codec (JPEG AI) latent representations. Each model is its own repository, added here as a git
submodule:

| Folder | Repository | Based on | Used by |
|---|---|---|---|
| `YOLO/` | [cdip-yolo](https://github.com/nicoVascon/cdip-yolo) | Ultralytics 8.3.148 (Python package `ultralytics`) | cdip-detection (`YOLO/`), cdip-segmentation (`SAM2/`) |
| `SAM2/` | [cdip-sam2](https://github.com/nicoVascon/cdip-sam2) | YOLO-SAM 2 (bundles SAM 2, package `sam2`) | cdip-segmentation (`SAM2/`) |
| `detectron2/` | [cdip-detectron2](https://github.com/nicoVascon/cdip-detectron2) | Detectron2 (package `detectron2`) | cdip-detection (`Detectron2/`), cdip-augmentation, cdip-multiscale |

## Setup

```bash
git clone --recurse-submodules https://github.com/nicoVascon/cdip-base_models.git cdip-base_models
pip install -e cdip-base_models/YOLO                 # the CDIP ultralytics fork
pip install -e cdip-base_models/detectron2           # the CDIP Detectron2 fork (builds its C++/CUDA extension)
# SAM 2 is not installed: set CDIP_YOLO_SAM2 (or YOLO_SAM2 in cdip_paths.yaml) to cdip-base_models/SAM2
# DETECTRON2_DIR (CDIP_DETECTRON2_DIR) is the folder that contains detectron2/, i.e. cdip-base_models
```

The Detectron2 folder is lowercase `detectron2/` because the CDIP code finds an uninstalled checkout at
`DETECTRON2_DIR/detectron2`.

Each model keeps its upstream licence (Ultralytics: AGPL-3.0; SAM 2 and Detectron2: Apache-2.0). See each repository's README for the
list of CDIP modifications.
