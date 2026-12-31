# TensorFlowers, working copy

The repository where we developed our deep learning project: a classifier that recognises five kinds of flowers. The final version, with the slides and the results, is [TensorFlowers](https://github.com/Perro2110/TensorFlowers).

The classes are daisy, dandelion, rose, sunflower and tulip.

## Contents

| File | What it is |
|---|---|
| [`dataset_analisys.ipynb`](dataset_analisys.ipynb) | a look at the dataset |
| [`notebook.ipynb`](notebook.ipynb) | first attempt: a convolutional network |
| [`notebook2.ipynb`](notebook2.ipynb) | second attempt: the same idea with a configurable number of layers |
| [`notebook3_fine_tuning.ipynb`](notebook3_fine_tuning.ipynb) | fine-tuning of a pretrained ResNet-50 |
| [`tries.txt`](tries.txt) | the architectures we tried, with their accuracy |

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

And, as tradition wants, a bouquet: 🌸🌼🌻🌺🌷🌹💐
