# 💰 Smart Expense Tracker using Django

## 📌 Introduction
The Smart Expense Tracker is a Django-based web application developed to help users track, organize, and analyze their daily expenses in an efficient and user-friendly way. The system provides smart category prediction, financial insights, visual analytics, and report exporting features to improve personal budgeting and spending awareness.

---

## 🎯 Project Objectives
- To simplify personal expense management
- To provide smart expense categorization
- To visualize spending patterns using charts
- To generate downloadable financial reports
- To improve budgeting awareness and financial discipline

---

## 🚀 Key Features

### 🔐 User Authentication
- Secure Signup/Login system
- User-specific expense management
- Session handling using Django Authentication

### ➕ Expense Management
- Add new expenses
- Edit existing expenses
- Delete unwanted expenses
- Store expense details securely

### 🤖 Smart Category Prediction
Automatically predicts categories based on keywords.

Examples:
- Bus → Travel
- Pizza → Food
- Recharge → Bills

### 📅 Date-wise Filtering
Users can filter expenses by:
- Today
- This Week
- This Month

### 🔍 Search Functionality
Search expenses using description keywords.

### 📊 Expense Visualization
Interactive charts using Chart.js:
- Pie Chart
- Monthly Trends
- Category-wise Analysis

### 📁 Export Reports
Download expense reports in:
- CSV Format
- PDF Format

### 💡 Smart Spending Insights
Displays spending health status:
- Good
- Warning
- Over Budget

---

## 🛠 Technologies Used

### Frontend
- HTML5
- CSS3
- Bootstrap
- JavaScript

### Backend
- Python
- Django Framework

### Database
- SQLite

### Visualization
- Chart.js

---

## 🧠 System Workflow

1. User registers and logs into the system
2. User accesses personal dashboard
3. User adds expense details
4. System predicts expense category
5. Expense stored in SQLite database
6. Dashboard updates charts and analytics
7. User filters/searches expenses
8. Reports can be exported as CSV/PDF

---

## 📂 Modules in the Project

### Authentication Module
Handles:
- Signup
- Login
- Logout

### Expense Module
Handles:
- Expense creation
- Editing
- Deletion
- Storage

### Smart Prediction Module
Handles:
- Keyword matching
- Category prediction

### Dashboard Module
Handles:
- Expense summaries
- Visual charts
- Insights

### Export Module
Handles:
- CSV generation
- PDF generation

---

## ⚙ Installation Guide

### Step 1: Clone Repository
git clone <repository-link>

### Step 2: Open Project Folder
cd smart-expense-tracker

### Step 3: Create Virtual Environment
python -m venv env

### Step 4: Activate Environment
env\Scripts\activate

### Step 5: Install Dependencies
pip install -r requirements.txt

### Step 6: Run Migrations
python manage.py migrate

### Step 7: Start Server
python manage.py runserver

### Step 8: Open Browser
http://127.0.0.1:8000/

---

## 📊 Dashboard Features

The dashboard displays:
- Total Expenses
- Monthly Spending
- Daily Average
- Pie Chart Visualization
- Monthly Trends
- Recent Transactions
- Spending Insights

---

## 🔐 Security Features
- User authentication protection
- User-specific data isolation
- CSRF protection
- Secure session management

---

## 📈 Future Enhancements
- AI-powered prediction system
- Mobile application support
- Budget notifications
- Cloud database integration
- Voice-based expense entry
- Bank API integration
- Advanced analytics

  ---

## 📸 Screenshots
Add project screenshots here:
- Login Page
- Dashboard
- Pie Chart
- Add Expense Form
- Reports Section

---

## 👨‍💻 Author
Developed by:
Malathika P

---

## 📜 Conclusion
The Smart Expense Tracker is a simple, secure, and intelligent financial management application that helps users monitor and analyze expenses effectively. The project demonstrates full-stack Django development with real-world financial tracking functionalities.
