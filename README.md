# 🎮 Review Recommendation Predictor (Flask + TF-IDF + NLP)

A Flask web application that predicts whether a game is **Recommended** or **Not Recommended**, displays a confidence score, counts words, and highlights the top TF-IDF terms influencing the prediction.

---

## **✨Features**

- **🎯 Sentiment / Recommendation Classification:** Uses a pre-trained scikit-learn `MLPClassifier` (`mlp_model.pkl`) paired with a TF-IDF vectorizer (`tfidf_vectorizer.pkl`).
- **📊 Confidence Score:** Computes class probabilities via `predict_proba` and reports the highest confidence percentage.
- **🔍 Explainability Preview:** Extracts up to 5 non-zero TF-IDF features from the submitted review.
- **🛡️ Input Validation:** Handles empty or whitespace-only submissions with a prompt message.

---

## **🚀 Setup \& Run Locally**

1. **📦 Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **▶️ Start the Flask server**
   ```bash
   python app.py
   ```

3. **🌐 Open the app**
   Navigate to `http://127.0.0.1:5000` in your browser.

---

## **⚠️ Notes**

- **Debug Mode:** `app.py` currently runs with `debug=True`; disable debug mode before any public deployment.
- **Model Security:** Because `pickle` files execute arbitrary data on load, only use trusted model artifacts.
