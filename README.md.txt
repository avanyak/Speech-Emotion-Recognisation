# 🎭 Speech Emotion Recognition using Deep Learning

This project detects **human emotions from voice recordings** using a deep learning model trained on the [Toronto Emotional Speech Set (TESS)](https://www.kaggle.com/datasets/ejlok1/toronto-emotional-speech-set-tess?resource=download).  

---

## 📂 Dataset
**TESS Dataset**  
Contains 2800 audio samples spoken by two female actors expressing 7 emotions:
- Angry  
- Disgust  
- Fear  
- Happy  
- Neutral  
- Pleasant Surprise  
- Sad  

🔗 [Download Dataset from Kaggle](https://www.kaggle.com/datasets/ejlok1/toronto-emotional-speech-set-tess?resource=download)

---

## ⚙️ Project Workflow
1. **Data Preprocessing**
   - Loaded `.wav` files from the dataset.
   - Extracted MFCC features using `librosa`.

2. **Model Building**
   - Used a CNN (Convolutional Neural Network) for emotion classification.
   - Trained the model on extracted MFCC features.

3. **Model Evaluation**
   - Tracked training and validation loss.
   - Visualized performance across epochs.

4. **Real-Time Testing**
   - Recorded your own audio using the microphone.
   - Preprocessed and predicted emotion using the trained model.

---

## 🧩 Requirements
Install dependencies using:
```bash
pip install numpy pandas librosa tensorflow scikit-learn matplotlib sounddevice scipy
