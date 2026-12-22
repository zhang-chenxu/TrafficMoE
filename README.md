<div align="center">
<h1>TrafficMoE </h1>
<h3>Heterogeneity-aware Mixture of Experts for Encrypted Traffic Classification</h3>
</div>

## Environment Setup
- Create python environment
    - `conda create -n trafficmoe python=3.10 -y`
    - `conda activate trafficmoe`
- Install Mamba 1.1.1
    - `cd mamba-1p1p1`
    - `pip install -e .`
    
    If you encounter the following issue during installation: [Building wheel for causal-conv1d (setup.py) ... error], you can take the following steps:
    - `cd ..`
    - `unzip causal-conv1d-1.1.0.zip`
    - `cd causal-conv1d-1.1.0`
    - `CAUSAL_CONV1D_FORCE_BUILD=TRUE python -m pip install . --no-build-isolation -v`
    
    Then, proceed with the rest of the Mamba 1.1.1 installation.
    
- Install other dependent libraries
    - `pip install -r requirements.txt`

## Data Preparation
### Download our processed datasets
The dataset used in this project is publicly available. You can download the compressed dataset from [Baidu Drive](https://pan.baidu.com/s/1blCIMAKX1aNzUaklGzcv3g?pwd=ymfc) or [Google Drive](https://drive.google.com/drive/folders/18TctR37yokZeRhh_PR3OPF5iaNz9bBqi?usp=sharing).

After downloading the dataset, extract it into the 'datasets/' directory. Each finetune dataset is organized into the following structure:
```text
.
|-- train
|   |-- Category 1
|   |   |-- Sample 1
|   |   |-- Sample 2
|   |   |-- ...
|   |   `-- Sample M
|   |-- Category 2
|   |-- ...
|   `-- Catergory N
|-- test
`-- valid
```

## Run TrafficMoE
- Run pre-training:
```bash
python src/pretrain_npy.py \
    --model traffic_moe_pretrain \
    --data_path ./datasets/pretrain \
    --output_dir ./output/pretrain \
    --log_dir ./output/pretrain \
    --steps 150000 \
    --batch_size 128 \
    --lr 1e-3 \
    --warmup_epochs 1 \
    --weight_decay 0.05
 ```
 
- Run fine-tuning (including evaluation)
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
 The pre-trained checkpoint of TrafficMoE is also available from [Baidu Drive](https://pan.baidu.com/s/1blCIMAKX1aNzUaklGzcv3g?pwd=ymfc) or [Google Drive](https://drive.google.com/drive/folders/18TctR37yokZeRhh_PR3OPF5iaNz9bBqi?usp=sharing).