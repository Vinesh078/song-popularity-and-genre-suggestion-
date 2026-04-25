# Song Popularity & Genre Suggestion System 🎵

A machine learning-based recommendation and genre prediction system designed to analyze musical features and suggest similar tracks or predict song categories. This project leverages Natural Language Processing (NLP) and similarity metrics to provide an interactive music discovery experience.

## 🚀 Overview
The system uses the Spotify dataset to identify patterns in song attributes. By applying **TF-IDF Vectorization**, the engine calculates the similarity between tracks based on metadata and features, allowing it to suggest popular songs and predict genres with high relevance.

## ✨ Key Features
- **Genre Prediction:** Uses content-based filtering to categorize songs into specific genres.
- **Popularity Analysis:** Analyzes track features to suggest songs that align with current popularity trends.
- **Interactive GUI:** Built with **Tkinter** for a seamless, user-friendly desktop experience.
- **Data Preprocessing:** Robust cleaning and transformation of the Spotify dataset to ensure model accuracy.

## 🛠️ Technical Stack
- **Language:** Python
- **Libraries:** - `Pandas` & `NumPy` (Data Manipulation)
  - `Scikit-learn` (TF-IDF Vectorization & Cosine Similarity)
  - `Tkinter` (Desktop GUI)
- **Techniques:** Natural Language Processing (NLP), Content-Based Filtering.

## 📂 Project Structure
```text
├── data/               # Dataset files (Spotify CSV)
├── src/                
│   ├── app.py          # Main Tkinter GUI application
│   ├── model.py        # ML logic and TF-IDF implementation
├── requirements.txt    # List of dependencies
└── README.md
