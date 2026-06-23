# 💰 AI Finance Tracker

An intelligent finance tracking and analysis application built with **Python**, **Streamlit**, and **Groq API**. This tool allows users to upload **CSV** and **Excel** files containing financial data and gain valuable insights through AI-powered analysis, visualizations, and interactive chat capabilities.

---

## 🚀 Features

### 📂 File Upload Support

* Upload financial datasets in:

  * CSV (.csv)
  * Excel (.xlsx, .xls)

### 🤖 AI-Powered Financial Analysis

* Analyze income, expenses, profits, and cash flow.
* Detect spending patterns and trends.
* Generate financial summaries automatically.
* Receive actionable insights using Groq LLMs.

### 📊 Interactive Data Visualization

* Expense distribution charts
* Income vs Expense comparison
* Monthly trend analysis
* Category-wise financial breakdown
* Custom visual reports

### 💬 AI Finance Assistant

* Ask questions about your uploaded financial data.
* Get instant AI-generated responses.
* Query spending habits, revenue trends, profit margins, and more.

### 📈 Financial Metrics

* Total Income
* Total Expenses
* Net Savings
* Profit/Loss Analysis
* Category-wise Expenditure
* Monthly Performance Tracking

### ⚡ Fast and User-Friendly Interface

* Built with Streamlit for an intuitive user experience.
* Real-time data processing and visualization.
* Responsive and interactive dashboard.

---

## 🛠️ Tech Stack

| Technology          | Purpose                    |
| ------------------- | -------------------------- |
| Python              | Backend Logic              |
| Streamlit           | Web Application Framework  |
| Pandas              | Data Processing            |
| Plotly / Matplotlib | Data Visualization         |
| Groq API            | AI-Powered Insights & Chat |
| OpenPyXL            | Excel File Handling        |

---

## 📁 Project Structure

```bash
AI-Finance-Tracker/
│
├── app.py
├── requirements.txt
├── README.md
│
├── data/
│   └── sample_finance_data.csv
│
├── utils/
│   ├── data_processor.py
│   ├── visualization.py
│   └── ai_analysis.py
│
└── assets/
    └── screenshots/
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/AI-Finance-Tracker.git
cd AI-Finance-Tracker
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
venv\Scripts\activate
```

**Mac/Linux**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Groq API Configuration

Create a `.env` file in the root directory:

```env
GROQ_API_KEY=your_groq_api_key_here
```

You can obtain your API key from Groq's developer platform.

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The application will launch in your default browser.

---

## 📊 Example Workflow

1. Upload a CSV or Excel financial file.
2. Preview and validate data.
3. Generate financial charts and reports.
4. Ask questions through the AI Finance Assistant.
5. Receive AI-generated insights and recommendations.

---

## 💡 Sample Questions for AI

* What are my highest expense categories?
* How much did I save this month?
* Identify unusual spending patterns.
* Compare expenses across different months.
* What trends do you observe in my financial data?
* Suggest ways to improve my savings rate.
* Which category contributes most to my expenses?

---

## 🎯 Future Enhancements

* Multi-file analysis
* PDF financial report generation
* Budget planning assistant
* Expense forecasting using Machine Learning
* Financial goal tracking
* Investment portfolio analysis
* Database integration
* Authentication and user profiles

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push the branch
5. Create a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

---

## ⭐ Support

If you found this project helpful, please consider giving it a ⭐ on GitHub.

Your support motivates further development and improvements.

---

### Built with ❤️ using Python, Streamlit & Groq AI
