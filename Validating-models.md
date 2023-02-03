## Darknet

<code>./darknet detector map data/obj.data cfg/yoloForBRADataset.cfg ../../PESOS2/yolov4-Best-CAug.weights -thresh 0.5 </code>

## YoloV4-Scaled

<code>python test.py --img 416 --conf 0.001 --batch 8 --device 0 --data BRA-Dataset.yaml --weights ../../PESOS2/best_yolov4-p5BRACAug.pt --verbose --iou-thres 0.5 </code>

## YoloV5

