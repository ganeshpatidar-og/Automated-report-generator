# 📊 Automated Report Generator

The **Automated Report Generator** is a Python Flask web application that automatically analyzes uploaded datasets and generates meaningful visual insights. It provides charts, metrics, and summarized information without the need for manual data processing.

---

## 🚀 Features

✔ Upload CSV file and generate report instantly  
✔ Data visualizations:
- 📈 Sales Trend
- 🕒 Hourly Trend
- 📅 Day Index Trend
- 🔥 Correlation Heatmap
- ☁ Word Cloud  

✔ Clean and responsive UI  
✔ Generates insights within seconds  
✔ No coding knowledge required — just upload and view results

---

## 🛠 Tech Stack

| Component | Technology |
|----------|------------|
| Backend  | Python (Flask) |
| Frontend | HTML, CSS |
| Charts   | Matplotlib / Seaborn / WordCloud |
| Data Handling | Pandas, Numpy |

---

## 📂 Project Structure

Automated Report Generator
│ app.py
│ requirements.txt
│ .gitignore
├── templates
│ ├── index.html
│ └── result.html
├── static
│ ├── style.css
│ └── charts/
│ ├── Sales_trend.png
│ ├── Hour_trend.png
│ ├── Day_Index_trend.png
│ ├── correlation_heatmap.png
│ └── wordcloud.png

yaml
Copy code

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository
git clone https://github.com/ganeshpatidar-og/Automated-report-generator.git
cd Automated-report-generator
2️⃣ Create Virtual Environment (optional but recommended)
python -m venv venv
venv\Scripts\activate   # for Windows
3️⃣ Install dependencies
pip install -r requirements.txt
4️⃣ Run the application
python app.py
5️⃣ Open in Browser
http://127.0.0.1:5000/

🤝 Contribution
Pull requests and suggestions are welcome!

🧾 License
This project is open-source and available under the MIT License.

