🧮 Simple Calculator Web App

A beginner-friendly calculator app built with Python and Flask.
It performs basic arithmetic operations: Add, Subtract, Multiply, Divide.

🚀 Features

Simple and clean UI

Add, subtract, multiply, and divide two numbers

Error handling for division by zero

Lightweight Flask backend

Easy to deploy locally

📂 Project Structure
calculator_webapp/
│
├── app.py
├── templates/
│   └── index.html
└── README.md

🛠 Installation & Setup
1. Clone the repository
git clone https://github.com/pmangalindan/calculator-webapp.git
cd calculator-webapp

2. Create a virtual environment (optional)
python -m venv myenv
source myenv/bin/activate      # Linux / Mac
myenv\Scripts\activate         # Windows

3. Install dependencies
pip install flask

4. Run the web app
python app.py


Open your browser and visit:

http://127.0.0.1:5000

🧩 How It Works

The app receives form input from index.html, processes the numbers on the backend using Flask, then displays the result dynamically on the page.
