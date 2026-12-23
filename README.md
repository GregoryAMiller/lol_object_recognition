# Champion detection from synthetic images

Hand-labeling game footage is slow. This project generates its own training images instead: it renders 3D League of Legends champions in Blender, places them on game map images, and fine-tunes YOLOv8 to find and name them.

![Predictions on generated validation images](docs/predictions.jpg)

## Results

YOLOv8s, fine-tuned for 40 epochs at 640 px on 381 generated images covering seven champions (70% train, 15% validation, 15% test):

| Metric (validation) | Score |
| --- | --- |
| Precision | 0.94 |
| Recall | 0.91 |
| mAP50 | 0.91 |
| mAP50-95 | 0.63 |

**These scores are on synthetic images only.** Training and validation images were generated the same way and split at random, so the scores do not show how well the model works on real gameplay. Measuring that needs a hand-labeled set of real frames.

## How it works

1. **Collect models:** download champion models and keep a list of champions and skins (`scripts/champion_3dmodels_collection`).
2. **Render:** step through each model's animations in Blender and render it from three camera angles on a transparent background (`scripts/image_generation/stage1_images`).
3. **Label the renders:** draw a small set of boxes in a desktop tool, fine-tune a helper YOLO model on them, and use it to label the rest (`scripts/label_model_files`, `scripts/blank_image_labeling`).
4. **Composite:** augment the champions, place several on each map image with a limit on overlap, and write the YOLO labels (`scripts/image_generation/final_images`).
5. **Train and check:** split the data, fine-tune YOLOv8 and view its predictions (`scripts/final_model`).

## Setup

Python 3.10. Install the packages with `pip install -r requirements.txt`. Run each script from its own folder, in the order above.

Game models, map images and trained weights are not included.

## Notes

An early version of the multi-camera rendering came from a collaborator, unsupervised-machine.

League of Legends and its characters belong to Riot Games. This is a personal project that Riot Games does not endorse.
