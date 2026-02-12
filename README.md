Project Title
# Fake News Detection using Machine Learning

This project detects **fake news vs real news** using Python, NLP, and Machine Learning.  
It uses a dataset of ~45,000 news articles and a Logistic Regression model with TF-IDF features.  
The project includes preprocessing, feature extraction, model training, evaluation, and interactive predictions.

DATASET
- **Fake.csv**: Fake news articles  
- **True.csv**: Real news articles  
- **Columns**: title, text, subject, date  
- Total articles: ~44,898

Steps / Pipeline
1. Load and combine datasets  
2. Preprocess text:
   - Lowercase
   - Remove punctuation and numbers
   - Remove stopwords
   - Lemmatization
3. Combine `title` + `text` into a single column `content`  
4. Convert text into **TF-IDF features**  
5. Split dataset into train/test (80/20)  
6. Train **Logistic Regression model**  
7. Evaluate model (accuracy, confusion matrix, classification report)  
8. Optional: Predict new articles interactively

Results
- Accuracy: ~98.95%  
- Precision / Recall / F1-score: ~99% for both fake and real news  
- Confusion matrix shows almost all articles classified correctly

Author
Riazat Ali  
LinkedIn: [www.linkedin.com/in/riazat-ali]
