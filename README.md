# Weather Classification using PyTorch 🌦️

Image classification model that identifies 11 weather conditions 
using a custom CNN built with PyTorch.

## Weather Categories
rime, glaze, dew, frost, rainbow, fogsmog, 
sandstorm, rain, lightning, hail, snow

## Dataset
- Source: Kaggle — Weather Dataset
- Total images: 6,862
- Split: 80% training, 20% testing

## Model Architecture
- 3 Convolutional layers
- MaxPooling after each conv layer
- 2 Fully connected layers
- Dropout (0.5) for regularization

## Results
| | Accuracy |
|---|---|
| Training | 96.14% |
| Testing | 73.93% |

## Finding
Model showed overfitting — 22% gap between 
training and test accuracy.
Next version will implement data augmentation to fix this.

## Tech Stack
- Python
- PyTorch
- Google Colab
- Kaggle Dataset

## How To Run
1. Open notebook in Google Colab
2. Run all cells in order
3. Training takes approximately 5-10 minutes with GPU
