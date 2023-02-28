## YOLOV4-Darknet

<code>./darknet detector demo data/obj.data cfg/yolov4ForBRADataset.cfg yolov4.weights test.mp4 -dont_show -ext_output</code>


## YOLOV4-Scaled

<code>python detect.py --conf-thres 0.4 --device 0 --weights weights/yolov4-p5.pt --source inference/video.mp4 --img-size 416 </code>

## YOLOV5

<code>python detect.py --weights ../best_v5N-CAug.pt  --source Anta2-Resized.mp4 --device cpu --imgsz 640</code>

## YOLOR

<code>python detect.py --source images/horses.jpg --weights yolor_d6.pt --conf 0.25 --img-size 640 --device cpu --names data/BRA.names --cfg cfg/yolor_p6.cfg</code>

## YOLOX

<code>python tools/demo.py image -n yolox-s -c /path/to/your/yolox_s.pth --path assets/dog.jpg --conf 0.25 --nms 0.45 --tsize 640 --save_result --device [cpu/gpu]  </code>

## YOLOV7

<code>python detect.py --weights yolov7.pt --conf 0.5 --img-size 416 --source yourvideo.mp4  </code> 