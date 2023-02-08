## Darknet

<code>./darknet detector map data/obj.data cfg/yoloForBRADataset.cfg ../../PESOS2/yolov4-Best-CAug.weights -thresh 0.5 </code>

## YoloV4-Scaled

<code>python test.py --img 416 --conf 0.5 --batch 8 --device 0 --data BRA-Dataset.yaml --weights ../../PESOS2/best_yolov4-p5BRACAug.pt --verbose --iou-thres 0.5 </code>

## YoloV5
<code> python val.py --batch-size 16 --weights ../../PESOS2/best_v5N-CAug.pt --data ../BRA-Dataset.yaml --img 416 --conf-thres 0.5 --iou-thres 0.5 --device 0 --verbose --name ValidationV5-N-Caug </code>

## YoloR

<code> python test.py --data BRA-Dataset.yaml --img 416 --batch 32 --conf 0.5 --iou 0.5 --device 0 --cfg ../yolor_p6.cfg --weights ../../PESOS2/best_yoloRp6-CAug.pt --name yolor_p6CAug_val --verbose --names data/BRA.names  </code>

## YoloX

<code> python3 tools/eval.py -n yolox-m -c ../../PESOS2/best_YoloXM-CAug.pth -b 64 -d 1 --conf 0.5 -f ../BRA-DatasetAugExp-W-MTest.py   </code>

## YoloV7

<code> python test.py --data ../BRA-Dataset.yaml --img 416 --batch 32 --conf 0.5 --iou 0.5 --device 0 --weights ../../PESOS2/best_v7-CAug.pt --name yolov7_CAugTest </code>