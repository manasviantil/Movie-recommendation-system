[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/username/repo/blob/main/notebook.ipynb)

# Movie-recommendation-system

The Movie Recommendation System is a machine learning-based application designed to provide personalized movie suggestions by analyzing user preferences and movie metadata. The system leverages content-based filtering techniques to identify and recommend movies that are most similar to a given input.

🛠️ **Tech used**
Programming Language: Python
Libraries: Pandas, NumPy, Scikit-learn
Visualization/UI: Streamlit

⚙️ **METHODOLOGY**

**1.Data Preprocessing**
Handled missing values and removed duplicate records
Selected relevant features (genres, keywords, cast, crew)
**2.Feature Engineering**
Combined textual features into a single representation
Transformed text data using vectorization (CountVectorizer)
**3.Similarity Computation**
Applied cosine similarity to measure the closeness between movies
**4.Recommendation Engin**e
Returned top-N similar movies based on user input


**📊 Results**

The system successfully generates relevant movie recommendations based on similarity scores, demonstrating the effectiveness of content-based filtering techniques
