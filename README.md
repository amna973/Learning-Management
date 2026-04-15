# 📚 Learning Management System (C# Console App)

## 📌 Overview
This is a **console-based Learning Management System (LMS)** developed in **C#** using **Object-Oriented Programming** and **File Handling**.  

The system supports **three roles**:
- 👨‍🎓 Student
- 👩‍🏫 Teacher
- 🛠️ Admin  

Each role has different functionalities like managing courses, assignments, and quizzes.

---

## 🚀 Features

### 🔐 Authentication
- Register new users
- Login with username & password
- Role-based access control

### 📖 Course Management
- Add courses (Admin & Teacher)
- View all courses (All users)

### 📝 Assignment System
- Create assignments
- Submit assignments

### 🧠 Quiz System
- Create quizzes
- Attempt quizzes
- Automatic score calculation

### 💾 File Handling
All data is stored in text files:
- `users.txt`
- `courses.txt`
- `assignments.txt`
- `quizzes.txt`

---

## 🏗️ Project Structure

```bash
Learning_Management/
│
├── Program.cs
├── User Class
├── Course Class
├── Assignment Class
├── Quiz Class
├── FileHelper Class
└── LMS Class
```

---

## ⚙️ How It Works

### ▶️ Main Menu
```
1. Register
2. Login
3. Exit
```

### ▶️ LMS Menu
```
1. Add Course
2. View Courses
3. Create Assignment
4. Submit Assignment
5. Create Quiz
6. Take Quiz
7. Logout
```

---

## 🧾 File Formats

### 📄 users.txt
```
username,password,role
```

### 📄 courses.txt
```
courseTitle,teacherName
```

### 📄 assignments.txt
```
course,title,student,submission,marks
```

### 📄 quizzes.txt
```
course,question,answer
```

---

## 🛠️ Technologies Used
- C#
- .NET Console Application
- System.IO (File Handling)
- OOP (Classes & Objects)

---

## ▶️ How to Run

1. Open project in **Visual Studio**
2. Build the project
3. Run using:
```
Ctrl + F5
```

---

## ⚠️ Limitations
- No database (uses text files)
- No password encryption
- Basic console UI
- No input validation

---

## 🌟 Future Improvements
- Add database (SQL Server / MongoDB)
- Build GUI (Windows Forms / Web)
- Add authentication security
- Improve UI/UX
- Add grading system

---

## 👩‍💻 Author
**Amna Urooj**  
BS Computer Science Student  

---

## 📌 Conclusion
This project is a simple implementation of an LMS system using:
- File handling
- OOP concepts
- Role-based system  

It is ideal for beginners learning **C# console applications**.

---
