# SCT_ML_01-
I Developed a House Price Prediction model using Linear Regression. Performed data cleaning, feature engineering, and outlier removal on real estate data. Used Carpet Area to predict property prices and visualized the relationship using a regression plot to identify pricing trends and support data-driven decision making.

House Price Prediction using Linear Regression

📌 Project Overview
This project predicts house prices using Linear Regression based on property carpet area. The dataset was cleaned, transformed, and preprocessed before training the model. The project demonstrates the complete machine learning workflow, from data cleaning to visualization.

🎯 Objectives
- Clean and preprocess raw real estate data.
- Extract useful features from the dataset.
- Remove unrealistic records (outliers).
- Build a Linear Regression model.
- Analyze the relationship between carpet area and house price.
- Visualize the regression results.

🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn

📂 Dataset Features
The following columns were used:

- Title
- Price
- Carpet_Area
- Floor
- Society

⚙️ Data Preprocessing
The following preprocessing steps were performed:

- Removed missing values.
- Extracted BHK information from property titles.
- Converted carpet area into numerical values.
- Converted prices from Crores and Lakhs into a standard numeric format.
- Cleaned floor information.
- Created additional features:
  - Price per square foot
  - Square feet per BHK
- Removed outliers.

🤖 Machine Learning Model
Model Used:
Linear Regression
Input Feature:
- Carpet Area (sqft)
Target Variable:
- Price (Lakhs)

📈 Visualization
A scatter plot was created to visualize the relationship between carpet area and house price.
The regression line represents the model's predicted trend.

📊 Project Workflow
1. Import libraries
2. Load dataset
3. Select relevant features
4. Remove missing values
5. Perform feature engineering
6. Convert data into numeric format
7. Remove outliers
8. Train Linear Regression model
9. Visualize results

🚀 Results
- Property prices generally increase with carpet area.
- Data cleaning improved overall data quality.
- Linear Regression successfully identified the relationship between area and price.
- Additional features such as location and society can further improve prediction accuracy.

📁 Project Structure
House-Price-Prediction/
│
├── house_price_prediction.py
├── README.md
├── requirements.txt
└── dataset.csv

🔮 Future Improvements
- Add multiple features such as location and society.
- Use advanced regression algorithms.
- Improve model accuracy.
- Build a web application for price prediction.

 👨‍💻 Author
Hrushikesh Sonar
