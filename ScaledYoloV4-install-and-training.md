Repository cloned:

https://github.com/WongKinYiu/ScaledYOLOv4

Follow the installation tutorial (NOT USED DOCKER INSTALLATION)

Install mish-cuda

Directory structure in YoloV4Scaled-Model folder:

*  YoloV4Scaled-Model
*      images (BRA-Dataset)
*          train (images)
*          val (images)
*      labels
*          train (annotations txt)
*          val (annotations txt)
*      mish-cuda
*      ScaledYOLOv4 (detector folder)
*      BRA-Dataset.yaml


Download a pretrained weight for training  

Executing training

python3 train.py --img 416 --batch 16 --epochs 351 --data '../BRA-Dataset.yaml' --cfg ./models/yolov4-csp.yaml --weights yolov4-p5_.pt --name yolov4-p5BRA  --cache