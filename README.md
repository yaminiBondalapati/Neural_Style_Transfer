# Neural Style Transfer (PyTorch)

This project applies neural style transfer using a pretrained VGG19 model in PyTorch. It combines a **content image** (photo) and a **style image** (artwork) to create a stylized result.

## Setup

```bash
pip install torch torchvision matplotlib pillow
```

## Usage

1. Put your images here:

```text
images/content.jpg   # content (e.g., Shinchan photo)
images/style.jpg     # style (e.g., painting)
```

2. Run:

```bash
python main.py
```

3. The output is saved as:

```text
output_stylized.png
```