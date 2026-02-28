# 🥗 Personalized Workout & Diet Planner with AI

> **Budget-Friendly • Culture-Aware • Student-Focused AI Health Planner**

An intelligent Streamlit web app that generates **personalized workout routines and meal plans** using AI. Unlike generic fitness apps, this planner considers individual calorie needs, budget constraints, cultural food preferences, and available equipment.

---

## 🚀 Features

- ✨ AI-generated 1-day fitness & diet plan  
- 📊 Automatic calorie calculation (TDEE)  
- 🌍 Cultural cuisine support  
- 💸 Budget-aware meal planning  
- 🏠 Home or gym workout customization  
- ⚡ Real-time streaming AI response  
- 🎨 Clean Streamlit UI  

---

## 🧠 How It Works

### Step 1: User Inputs
The app collects:

- Age  
- Gender  
- Weight & Height  
- Activity level  
- Budget level  
- Cultural food preference  
- Available equipment  

### Step 2: Calorie Calculation

Uses the **Mifflin-St Jeor Equation** to estimate Total Daily Energy Expenditure (TDEE).

### Step 3: AI Plan Generation

User data is sent to **Llama-3.2-3B-Instruct** via Hugging Face to generate:

- 🍽️ Meal Plan  
- 🏃 Workout Routine  
- 💡 Student Hack  

---

## 🏗️ Project Structure

workout-diet-ai-planner/
│
├── app.py
├── requirements.txt
└── README.md


---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/workout-diet-ai-planner.git
cd workout-diet-ai-planner

2️⃣ Create Virtual Environment (Recommended)

python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

3️⃣ Install Dependencies

pip install -r requirements.txt


4️⃣ Get Hugging Face Token

Visit: https://hf.co/settings/tokens

Create a Read Token

Copy the token 

5️⃣ Run the App

streamlit run app.py

🖥️ Usage

Enter Hugging Face token in the sidebar

Fill in personal details

Select budget and preferences

Click Generate My Open-Source Plan

Receive your AI-powered health plan 🎉


🧑‍💻 Author

Manoj Kumar (python datascience/ Analyst)
Built with ❤️ using Streamlit & AI

📜 License

This project is open-source and free to use for educational purposes.