TRAINING


python -m torch.distributed.launch --nproc_per_node=8 --coco_path ../../BRA-Dataset_COCO_format --batch_size 32 --epochs 150 --pre_trained ../yolos_s_dWr.pth --init_pe_size 412 412 --mid_pe_size 412 412 --output_dir /results