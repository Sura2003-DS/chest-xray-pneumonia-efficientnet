<p align="center">
  <img src="Cover/Cover.png" width="120%">
</p>

# 🫁 Pneumonia Detection from Chest X-Ray Images (EfficientNetB0)

A deep learning model that classifies chest X-ray images as **Pneumonia** or **Normal** using transfer learning with EfficientNetB0 (TensorFlow/Keras). This is a learning project, not a medical device.

## 📊 Dataset
- Source: [Chest X-Ray Images (Pneumonia) on Kaggle](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
- 5,856 images in total: 5,216 for training, 16 for validation (the dataset's own `val` folder) and 624 for testing (234 Normal, 390 Pneumonia).
- The dataset is not in this repo because of its size. Download it from Kaggle.

## 🧠 Model
- **EfficientNetB0** pretrained on ImageNet, with the convolutional base frozen
- Data augmentation (horizontal flip, small rotation and zoom) and EfficientNet preprocessing built into the model
- GlobalAveragePooling2D, Dropout (0.3), then a softmax layer with 2 classes
- Adam (learning rate 1e-3), batch size 16, 224×224 images, up to 20 epochs with early stopping on validation loss (patience 3, best weights restored)

## 📈 Results (test set of 624 images)
- Accuracy: **88%**, balanced accuracy: **85%**, ROC-AUC: **0.95**

| Class | Precision | Recall | F1 | Images |
|---|---|---|---|---|
| Normal | 0.91 | 0.75 | 0.82 | 234 |
| Pneumonia | 0.86 | 0.95 | 0.91 | 390 |

The model finds about 95% of the pneumonia cases, but it also flags about 1 in 4 normal X-rays as pneumonia.

![Accuracy](results/Accuracy.png).
![Loss](results/loss.png)
![Confusion matrix](results/confusion_matrix.png)
![ROC curve](results/roc_curve.png)
![Sample predictions](results/sample_predictions.png)

## 🛠 Tech Used
TensorFlow/Keras, tf.data, scikit-learn, Matplotlib, Seaborn

## 🚀 Run it
The notebook was written for Google Colab.
1. Download the dataset from Kaggle and upload the zip file to your Google Drive.
2. Open `notebooks/Chest_Xray_Pneumonia_EfficientNet.ipynb` in Colab.
3. In the first code cell, set `zip_path` to the location of your zip file. The notebook expects `train`, `val` and `test` folders inside.
4. Run all cells.

## 📁 Project Structure
- `notebooks/`: the notebook with data loading, training and evaluation
- `results/`: accuracy and loss curves, confusion matrix, ROC curve, sample predictions
- `Cover/`: cover image
- `requirements.txt`: Python packages

## ⚠️ Limits
- The validation set has only 16 images, so early stopping and model selection are not reliable.
- The base model is frozen with no fine-tuning, and no class weights are used, which is probably why Normal recall is lower.
- Only one dataset was used, with no external validation.
- This is for learning only and must not be used for medical decisions.

## 🔭 Next steps
Fine-tune the top layers, use class weights, and add Grad-CAM to show which image regions drive the prediction.

## 👤 Author
Surabhi H R · [LinkedIn](https://www.linkedin.com/in/surabhihr/)
