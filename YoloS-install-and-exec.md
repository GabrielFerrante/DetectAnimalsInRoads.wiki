TRAINING


python -m torch.distributed.launch \
    --nproc_per_node=1 \
    --use_env main.py \
    --coco_path /../../BRA-Dataset_COCO_format
    --batch_size 32 \
    --lr 2.5e-5 \
    --epochs 175 \
    --backbone_name small_dWr \
    --pre_trained ../yolos_s_dWr.pth
    --eval_size 412 \
    --init_pe_size 412 412 \
    --mid_pe_size 412 412 \
    --output_dir /output/path/box_model