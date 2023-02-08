## YOLOV4-Darknet

./darknet detector demo data/obj.data cfg/yolov4ForBRADataset.cfg yolov4.weights test.mp4 -dont_show -ext_output


## YOLOV4-Scaled

python detect.py --conf-thres 0.4 --device 0 --weights weights/yolov4-p5.pt --source inference/video.mp4 --img-size 896

