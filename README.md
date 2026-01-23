```markdown
# 📝 Flask Todo App with User Authentication

A simple **Flask-based Todo application** that supports **user registration, login, and user-specific todo management**.  
Each user can securely manage their own tasks using session-based authentication.

---

## 🚀 Features

- User Registration & Login
- Password hashing using **bcrypt**
- Session-based authentication
- Create, update, and delete todos
- User-specific todo lists
- SQLite database with SQLAlchemy ORM
- Clean Flask routing structure

---

## 🛠 Tech Stack

- **Backend:** Flask (Python)
- **Database:** SQLite
- **ORM:** SQLAlchemy
- **Authentication:** Flask Sessions
- **Security:** bcrypt password hashing
- **Frontend:** HTML, CSS (Jinja templates)

---

## 📂 Project Structure

```
To-Do App/
│── app.py
│── requirements.txt
│── .gitignore
│── templates/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   └── update.html
│── static/
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/User-Authentication-System.git
cd User-Authentication-System
```

### 2️⃣ Create virtual environment (recommended)
```bash
python -m venv env
env\Scripts\activate   # Windows
```

### 3️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 4️⃣ Run the application
```bash
python app.py
```

### 5️⃣ Open in browser
```
http://127.0.0.1:2711
```

---

## 🔐 Authentication Flow

- New users can register via `/register`
- Existing users log in via `/login`
- User sessions are maintained using Flask sessions
- Unauthorized users are redirected to login
- Todos are linked to users using `user_id`

---

## 🧪 Default Routes

| Route | Description |
|------|-------------|
| `/` | Redirects based on login status |
| `/register` | User registration |
| `/login` | User login |
| `/logout` | User logout |
| `/home` | User dashboard (todos) |
| `/update/<id>` | Update todo |
| `/delete/<id>` | Delete todo |

---

## 🔒 Security Notes

- Passwords are hashed using bcrypt
- Session-based authentication prevents unauthorized access
- SQLite database excluded from GitHub using `.gitignore`

---

## 📌 Future Enhancements

- Flask-Login integration
- Password reset functionality
- Better UI/UX
- Deployment on Render / Railway
- Pagination & search for todos

---

## 👨‍💻 Author

**Suresh Thevar**  
Built to practice Flask authentication, sessions, and CRUD operations.

---

## ⭐ If you like this project
Give it a ⭐ on GitHub and feel free to fork!
```
