GitClone repository 

https://github.com/WongKinYiu/yolor


Follow the installation tutorial !

Directory structure in YoloV5-Model folder:
*     BRA-Dataset  
*     YoloR-Model
*       yolor (detector folder)
*       BRA-Dataset.yaml (copy for yolor)


Download pretrained weights: CSP, p6, CSP-X or other.

Command for train:

python3 train.py --batch-size 32 --img 416 416 --data BRA-Dataset.yaml --cfg cfg/yolor_csp.cfg --weights yolor_csp.pt --device 0 --name yolor_cspBRA --hyp hyp.scratch.1280.yaml --epochs 351