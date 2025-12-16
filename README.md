# 🔐 Secure File Management System

A C++ based Secure File Management System that provides **authentication**, **encryption**, and **user-level access control** to protect sensitive files from unauthorized access.

---

## 📌 Project Overview

The Secure File Management System is designed to ensure confidentiality and controlled access to user files.  
It allows registered users to securely upload, encrypt, decrypt, view, and delete files while preventing unauthorized access by other users.

The system demonstrates core security principles such as:
- Authentication
- Encryption
- Access control
- Secure file handling

---

## 🧩 Module-Wise Breakdown

### 1️⃣ Authentication Module
- User registration and login
- Password hashing with salt
- Prevents storage of plain-text passwords

### 2️⃣ Encryption Module
- Files are encrypted before storage
- Decryption occurs only for authenticated users
- Encryption key derived from user credentials

### 3️⃣ File Management Module
- Upload encrypted files
- List stored files
- Delete encrypted files
- Retrieve and decrypt files

### 4️⃣ Access Control Module
- Files are accessible only by their owners
- Prevents cross-user file access

---

## ⚙️ Functionalities

- ✔ User Registration
- ✔ Secure Login
- ✔ Encrypted File Upload
- ✔ Decrypt Files on Demand
- ✔ View User-Specific Files
- ✔ Delete Stored Files
- ✔ Secure Access Control

---

## 🛠️ Technologies Used

### 🔹 Programming Language
- **C++ (C++17 Standard)**

### 🔹 Libraries and Tools
- `<iostream>` – Input/Output operations  
- `<fstream>` – File handling  
- `<filesystem>` – Directory and file management  
- `<unordered_map>` – User data storage  
- `<vector>` – Byte data handling  
- `<random>` – Salt and filename generation  
- `<hash>` – Password hashing  
- `<windows.h>` *(Windows only)* – Console subsystem handling  

### 🔹 Development Tools
- **MSYS2 MinGW-w64**
- **Visual Studio Code**
- **GitHub** (version control)

---

## 🔐 Security Concepts Implemented

- Password hashing with salt
- File encryption (XOR-based, demo purpose)
- User-level access restriction
- Encrypted storage of files

> ⚠️ Note: XOR encryption is used for educational purposes.  
> For production systems, AES encryption using OpenSSL or Libsodium is recommended.

---

## 🔄 Flow Diagram

Start
↓
User Login / Registration
↓
Authentication Check
↓
Main Menu
├── Encrypt File
├── Decrypt File
├── View Files
├── Delete File
└── Logout


---

## ▶️ How to Compile and Run

### 📌 Prerequisites
- MSYS2 with MinGW-w64 installed
- C++17 compatible compiler

### 🔧 Compilation

```bash
g++ -std=c++17 secure_file_manager.cpp -o secure_file_manager.exe

./secure_file_manager.exe

```

Secure-File-Management-System/
│
├── secure_file_manager.cpp
├── users.db
├── files.db
├── data/
│   └── encrypted files
├── README.md
