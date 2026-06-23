# Python-Development-Intern-Task
this is an python development task which are contain  (Slab 1) - CSV Data Analysis with Pandas + Matplotlib visualizations, (Slab 1) - Matrix Operations Tool with NumPy,  Flask Sentiment Analysis Web App 

qskill_internship/
├── Task1_Data_Analysis/
│   ├── data_analysis.py
│   └── requirements.txt
├── Task2_Matrix_Operations/
│   ├── matrix_tool.py
│   └── requirements.txt
└── Task3_Sentiment_Analysis/
    ├── app.py
    ├── requirements.txt
    └── templates/
        └── index.html

# Task 1 — CSV Data Analysis with Pandas & Matplotlib

📌 Description

Loads a sales CSV dataset, performs statistical analysis, and generates a 6-panel visualization dashboard.

🛠️ Technologies Used

Python Pandas NumPy Matplotlib Seaborn

✅ Features


Auto-generates a 200-row sales dataset if no CSV is present
Calculates averages, group-by stats, and correlation matrix
Creates a full dashboard with:

Bar Chart — Total Sales by Category
Scatter Plot — Sales vs Profit
Heatmap — Correlation Matrix
Pie Chart — Units Sold by Region
Line Chart — Monthly Sales Trend
Grouped Bar — Avg Profit by Region × Category



Prints key business insights to the console


▶️ How to Run

bashcd Task1_Data_Analysis
pip install -r requirements.txt
python data_analysis.py

📤 Output


Console: full statistical report + insights
File: sales_analysis.png (dashboard image)


# Task 2 — Matrix Operations Tool (NumPy)

📌 Description

An interactive command-line tool that accepts user-defined matrices and performs 11 mathematical operations using NumPy.

🛠️ Technologies Used

Python NumPy

✅ Features


User inputs custom matrix dimensions and values
Supports 11 operations:


#OperationRequirement1Addition (A + B)Same shape2Subtraction (A - B)Same shape3Multiplication (A × B)A.cols == B.rows4Transpose (Aᵀ)Any shape5Determinant |A|Square matrix6Inverse A⁻¹Square, non-singular7Eigenvalues & EigenvectorsSquare matrix8RankAny shape9TraceSquare matrix10Scalar Multiply (k × A)Any shape11Element-wise Power (A^n)Any shape


Input validation with clear error messages
Color-coded terminal output


▶️ How to Run

bashcd Task2_Matrix_Operations
pip install -r requirements.txt
python matrix_tool.py

📥 Sample Input

Rows: 2  
Columns: 2  
Row 1: 1 2  
Row 2: 3 4

# Task 3 — Flask Sentiment Analysis Web App

📌 Description

A Flask web application that classifies user-entered text as Positive, Negative, or Neutral using TextBlob NLP.

🛠️ Technologies Used

Python Flask TextBlob HTML CSS JavaScript

✅ Features


Real-time sentiment classification
Displays Polarity Score (−1.0 to +1.0) and Subjectivity Score (0.0 to 1.0)
Visual progress bars for polarity and subjectivity
Sentence-level sentiment breakdown for longer text
Quick example chips for instant testing
Dark-themed responsive UI
REST API endpoints for single and batch analysis


▶️ How to Run

bashcd Task3_Sentiment_Analysis
pip install -r requirements.txt
python -m textblob.download_corpora
python app.py

Then open your browser at: http://127.0.0.1:5000

🔌 API Endpoints

EndpointMethodDescription/GETWeb UI/analysePOSTAnalyse single text/batchPOSTAnalyse multiple lines

📤 Example API Call

bashcurl -X POST http://127.0.0.1:5000/analyse \
  -H "Content-Type: application/json" \
  -d '{"text": "I love this product!"}'

