# 🎓 Student Attendance and Shortage Predictor

A desktop application built with **Python** and **Tkinter** that tracks subject-wise student attendance, enforces role-based access control, and mathematically predicts the exact number of consecutive classes a student must attend to recover from an attendance shortage.

---

## ✨ Key Features

* **Role-Based Access Control (Admin & Student):**
  * **First-Run Admin Setup:** Automatically prompts to create an administrator account on first launch if no admin exists in `users.csv`.
  * **Admin Dashboard:** View institution-wide statistics (total students and count of students below 75%), register new students with login credentials, mark subject-wise attendance, inspect all student records, and run custom shortage summaries.
  * **Student Dashboard:** Personalized welcome screen with instant access to individual subject-wise attendance percentages, status indicators, and shortage recovery targets.
* **Predictive Shortage Recovery Engine:**
  * Calculates the exact number of consecutive future classes required to reach a target attendance percentage (default `75%`, customizable from `0%` to `100%`).
  * Gracefully handles edge cases such as `0` classes held or unrecoverable `100%` targets after an absence.
* **Cryptographic Password Security:**
  * Passwords are never stored in plain text. Uses **PBKDF2-HMAC-SHA256** (`200,000` iterations) with unique 16-byte random salts (`secrets.token_hex(16)`) and constant-time verification (`hmac.compare_digest`).
* **Zero External Dependencies:**
  * Built entirely using Python's Standard Library (`tkinter`, `csv`, `math`, `os`, `hashlib`, `hmac`, `secrets`) with lightweight CSV persistence.

---

## 🗂️ Project Structure

```text
├── desktop_app.py           # Main Tkinter GUI application & screen navigation controller
├── attendance.py            # Attendance calculations, shortage prediction math & CSV I/O
├── auth.py                  # Role-based authentication & PBKDF2-HMAC-SHA256 password hashing
├── users.csv                # Auto-generated: stores usernames, password hashes, roles & student IDs
├── students.csv             # Auto-generated: stores registered student profiles
└── subject_attendance.csv   # Auto-generated: stores subject-wise classes held & attended
