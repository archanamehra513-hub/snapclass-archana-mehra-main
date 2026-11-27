# 🎓 SnapClass – AI Powered Attendance System

### Smart, Secure & Automated Attendance Management

SnapClass is an AI-powered attendance management system designed to simplify and automate student attendance using facial recognition technology.

## 🚀 Key Features

- 👩‍🏫 Teacher Registration and Login
- 👨‍🎓 Student Management
- 📚 Subject Creation and Management
- 📸 AI-Based Face Recognition
- ✅ Automated Attendance Recording
- 🗄️ Supabase Database Integration
- 📊 Attendance Management for Teachers and Students

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core Programming |
| Streamlit | Web Application |
| Supabase | Database |
| OpenCV | Image Processing |
| Face Recognition | Facial Identification |
| Bcrypt | Password Security |

## ⚙️ Installation & Setup

**1. Clone the Repository**

```bash
git clone https://github.com/archanamehra513-hub/snapclass-archana-mehra-main.git
```

**2. Open the Project Folder**

```bash
cd snapclass-archana-mehra-main
```

**3. Install Dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure Supabase**

Create a `.streamlit` folder in the project root and create a `secrets.toml` file inside it.

Add your Supabase credentials:

```toml
SUPABASE_URL = "YOUR_SUPABASE_URL"
SUPABASE_KEY = "YOUR_SUPABASE_SECRET_KEY"
```

**5. Run the Application**

```bash
python -m streamlit run app.py
```

## 🌐 Live Application

[Launch SnapClass](https://archana-snapclass-2026.streamlit.app/)

## 📁 Project Structure

```text
snapclass/
│
├── app.py
├── requirements.txt
├── archana-logo.png
├── README.md
│
├── src/
│   ├── database/
│   ├── screens/
│   └── components/
│
└── .streamlit/
    └── secrets.toml
```

## 🎯 Project Objective

The main objective of SnapClass is to reduce manual attendance work, save time, improve accuracy, and provide a smart digital attendance solution for educational institutions.

## 👩‍💻 Developed By

**Archana Mehra**

AI Powered Attendance Management System – SnapClass.
