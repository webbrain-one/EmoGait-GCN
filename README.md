# EmoGait-GCN

EmoGait-GCN is a deep learning framework designed for emotion recognition from human gait patterns. The project implements and evaluates several graph-based and sequential neural network architectures to analyze skeleton-based motion data.

## Features

The repository provides implementations and evaluation scripts for multiple model architectures:
- **ST-GCN (Spatio-Temporal Graph Convolutional Network):** Utilizes a two-stream approach (origin and motion) to capture spatial and temporal gait features.
- **DGNN (Directed Graph Neural Network):** Employs directed graphs and incidence matrices for skeletal analysis.
- **LSTM:** A sequential baseline for gait prediction.
- **TAEW & STEP:** Integrated evaluation hooks for additional gait analysis networks.

## Installation

### Prerequisites
- Python 3.8
- CUDA 10.1 (based on the provided `environment.yml`)
- Anaconda or Miniconda

### Setup
1. **Create Environment:**
   ```bash
   conda env create -f environment.yml
   conda activate taew
   ```

2. **Download Data and Weights:**
   Run the provided shell script to fetch the required datasets and pre-trained model weights.
   ```bash
   bash download_data_weights.sh
   ```

## Usage

### Evaluation
The primary entry point for testing the models is `evaluate.py`. You can choose which model to evaluate using the command-line arguments.

**Evaluate ST-GCN:**
```bash
python evaluate.py --stgcn
```

**Evaluate DGNN:**
```bash
python evaluate.py --dgnn
```

**Evaluate LSTM:**
```bash
python evaluate.py --lstm
```

**Evaluate TAEW:**
```bash
python evaluate.py --taew
```

### LSTM Training/Evaluation
If you wish to interact with the LSTM module directly:
```bash
# To run evaluation (default)
python lstm/main.py

# To train the model
python lstm/main.py --train True --num_epoch 500
```

## Project Structure

- `evaluate.py`: Main evaluation wrapper for all supported models.
- `data.py`: Data loading and preprocessing utility for `.npz` skeletal data.
- `models/`: Contains architecture definitions.
    - `stgcn/`: Spatio-Temporal Graph Convolutional Network implementation.
    - `dgnn/`: Directed Graph Neural Network implementation.
- `lstm/`: LSTM-based baseline and utilities.
- `weights/`: Storage for pre-trained `.pt` files.
- `datasets/`: Storage for skeleton motion datasets.
