
Command for training model with BRA-Dataset

The dataset must have in COCO Format.

python3 tools/train.py -f ./exps/example/custom/BRA-DatasetExp-W-L.py -d 1 -b 64 --fp16 -o -c yolox_l.pth