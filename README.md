# TrafficMoE: Heterogeneity-aware Mixture of Experts for Encrypted Traffic Classification

[![Pytorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/)


This is the official PyTorch implementation for the paper: **TrafficMoE: Heterogeneity-aware Mixture of Experts for Encrypted Traffic Classification**.


Create a virtual environment and install the required packages:
```bash
conda create -n trafficmoe python=3.9 -y
conda activate trafficmoe
pip install torch torchvision torchaudio
pip install timm tensorboard numpy
```
📂 Data Preparation
```bash
## 📂 Data Preparation

The dataset used in this project is publicly available. You can download the compressed dataset  from the following links:


* [Google Drive (谷歌云盘)](https://drive.google.com/drive/folders/18TctR37yokZeRhh_PR3OPF5iaNz9bBqi?usp=drive_link)

After downloading the dataset, extract it into the `ddos_datasets/flow_image/` directory. The folder structure should look exactly like this:

```text

dataset/finetune
├── train/
│   ├── class_0/
│   │   ├── sample1.npy
│   │   └── sample2.npy
│   └── class_1/
├── valid/
│   └── ...
└── test/
    └── ...
```

🚀 Training Pipeline
The training process of TrafficMoE consists of two stages: Pre-training and Fine-tuning.

Stage 1: Pre-training
In this stage, the model is trained in a self-supervised manner to reconstruct masked packet patches.

```bash
python src/pretrain_npy.py \
    --model traffic_moe_pretrain \
    --data_path ./datasets/pretrain \
    --output_dir ./output/pretrain \
    --steps 150000 \
    --batch_size 128 \
    --lr 1e-3 \
    --warmup_epochs 1 \
    --weight_decay 0.05 \
    --no_amp
 ```
Stage 2: Fine-tuning
After pre-training, fine-tune the model with a classification head on your specific traffic dataset. We load the pre-trained weights using the --finetune argument.


```bash
python src/fine-tune_npy.py \
    --model traffic_moe_classifier \
    --finetune ./output/pretrain/checkpoint-step150000.pth \
    --data_path ./datasets/finetune/ISCXTor2016 \
    --output_dir ./output/finetune/ISCXTor2016 \
    --epochs 120 \
    --batch_size 64 \
    --lr 2.5e-4 \
    --warmup_epochs 5 \
    --nb_classes 8 \
    --device cuda
 ```