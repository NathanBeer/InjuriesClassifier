# Injuries Classifier

A deep-learning model that classifies wound images into three severity levels: **Minor**, **Moderate** and **Severe**. It fine-tunes a pretrained ResNet-50 in PyTorch.

University project by Nathan Beer and Tomer Bengayev.

## Results

Measured on a separate test set of 209 images that were not used for training:

| Evaluation | Accuracy |
|---|---|
| Test set | 78.0% |
| **Test set with Test-Time Augmentation (TTA)** | **81.3%** |

Per class, with TTA:

| Class | Precision | Recall | F1 |
|---|---|---|---|
| Minor | 0.94 | 0.72 | 0.81 |
| Moderate | 0.83 | 0.68 | 0.75 |
| Severe | 0.77 | 0.93 | 0.84 |

The model finds most severe wounds (93% recall). Its most common mistake is rating a minor or moderate wound as severe.

![Confusion matrix with TTA](results/confusion_matrix_tta.png)

### Sample predictions

Images are blurred for privacy. Green titles are correct predictions, red titles are mistakes.

![Sample predictions](results/sample_predictions.png)

### Training curves (second training stage)

![Training curves](results/training_curves.png)

## How it works

1. **Data:** wound images with labels from CSV files. The original labels are grouped into three severity levels, and 20% of the training data is held out for validation.
2. **Model:** ResNet-50 pretrained on ImageNet, with a new dropout and linear output layer.
3. **Training, stage 1:** Focal Loss. Only the output layer is trained at first, then the last ResNet block (`layer4`) is unfrozen.
4. **Training, stage 2:** a new output layer, cross-entropy with label smoothing, and a lower learning rate. The checkpoint with the lowest validation loss is kept.
5. **Test-Time Augmentation:** predictions are averaged over 8 randomly flipped and rotated versions of each test image.

## Repository structure

```
code/      InjuryClassifier.ipynb - full pipeline: data loading, training, evaluation
results/   Plots and sample predictions from the notebook run
```

## Running it

The notebook was written for Google Colab with a GPU.

1. Open `code/InjuryClassifier.ipynb` in Colab.
2. Put the dataset in your Google Drive under `MyDrive/Train` and `MyDrive/Test`, each with its labels CSV. The dataset is not included in this repository.
3. Run all cells in order.

Results vary slightly between runs because the validation split and TTA are random.

## Known limitations

- The model overfits: training accuracy reaches about 99%, while validation accuracy stays around 76-78%.
- The training augmentations are defined but not applied in this run. Both data subsets share one dataset object, so the validation transform overrides the training transform. Fixing this is the next step.
- This is a student project, not a medical device, and should not be used for diagnosis.

## Technologies

Python, PyTorch, torchvision, scikit-learn, pandas, Matplotlib, Google Colab
