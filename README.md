# 🎤 Speech Emotion Recognition (SER)

This project focuses on **Speech Emotion Recognition (SER)** using deep learning techniques. The model takes audio input, processes it into features, and classifies emotions such as **happy, sad, angry, fear, disgust, neutral, and surprise**.  

I achieved an **accuracy of 97.25%**, making this model highly effective for real-world emotion recognition tasks.

---

## 📂 Dataset
- Multiple open-source speech datasets were combined and preprocessed.  
- Audio files were converted into **MFCC (Mel-Frequency Cepstral Coefficients)** features for training.  
- Data split: **80% training, 20% testing**.  

---

## 🛠️ Tech Stack
- **Language**: Python  
- **Libraries**:  
  - `librosa` (feature extraction)  
  - `numpy`, `pandas` (data handling)  
  - `matplotlib`, `seaborn` (visualization)  
  - `scikit-learn` (data preprocessing)  
  - `tensorflow/keras` (deep learning)  

---

## 🧑‍💻 Model Architecture
- Input: MFCC features (40 coefficients)  
- Layers:  
  - 2D CNN layers  
  - Batch Normalization  
  - Dropout (to avoid overfitting)  
  - Dense layers  
- Activation: ReLU & Softmax  
- Optimizer: Adam  
- Loss: Categorical Crossentropy  
