Email Spam Detection using Machine Learning
📌 Internship Program

Oasis Infobyte (OIBSIP) – Data Science Internship

📌 Task Overview

This project focuses on building a Machine Learning model to classify email/SMS messages as Spam or Ham (Not Spam) using Natural Language Processing (NLP) techniques.

Spam detection is an important real-world application of machine learning that helps in filtering unwanted and potentially harmful messages.

📂 Dataset Description

The dataset used contains two columns:

v1 → Label (ham/spam)

v2 → Message text

Where:

Ham = Legitimate message

Spam = Unwanted promotional/fraud message

🛠 Technologies Used

Python

Pandas

NumPy

Scikit-learn

TF-IDF Vectorizer

Multinomial Naive Bayes

⚙️ Project Workflow

Import required libraries

Load and explore dataset

Data preprocessing

Convert text into numerical format using TF-IDF

Split dataset into training and testing sets

Train model using Multinomial Naive Bayes

Evaluate model using accuracy score

Test model using custom input

🤖 Machine Learning Model

The Multinomial Naive Bayes algorithm was used because:

It performs well on text classification problems

It is fast and efficient

It provides high accuracy for spam detection

📊 Model Performance

Achieved approximately 96% accuracy

Successfully classified spam and non-spam messages

🧪 Example Prediction

Input Message:
"Congratulations! You have won a free prize. Call now!"

Model Output:
Spam

🎯 Conclusion

The Email Spam Detection model successfully identifies spam messages with high accuracy. This project demonstrates practical implementation of machine learning and natural language processing techniques.
