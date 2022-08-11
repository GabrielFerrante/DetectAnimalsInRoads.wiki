Repository cloned:

https://github.com/ultralytics/yolov5

Follow the installation tutorial !

Directory structure in YoloV5-Model folder:

> * YoloV5-Model
> *     images (BRA-Dataset)
> *         train (images)
> *         val (images)
> *     labels
> *         train (annotations txt)
> *         val (annotations txt)

> *     yolov5 (detector folder)
> *     BRA-Dataset.yaml


Download pretrained weights: Nano ,Small, Medium, Large, eXtra

Training command:

python3 train.py --img 416 --batch 16 --epochs 351 --data ../BRA-Dataset.yaml --weights yolov5s.pt

