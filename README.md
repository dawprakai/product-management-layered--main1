# 📦 Product Management System

**Product Management System** เป็นโปรเจกต์สำหรับฝึกปฏิบัติการออกแบบ Backend ด้วยแนวคิด  
**Layered Architecture** ในรายวิชา **ENGSE207 – Software Architecture**

โปรเจกต์นี้ใช้เป็น **Workshop เตรียมสอบ Midterm**  
โดยเน้นการปรับโครงสร้างจากโค้ดแบบ **Monolithic** ไปสู่โครงสร้างที่แยกความรับผิดชอบชัดเจน

---

## 🎯 Objectives

- เข้าใจหลักการของ **Layered Architecture**
- ฝึกออกแบบโครงสร้าง Backend อย่างเป็นระบบ
- แยก Business Logic ออกจาก Controller
- เชื่อมต่อ Frontend (UI) กับ Backend (REST API)
- เตรียมความพร้อมสำหรับการสอบ Midterm

---

## 🏛️ Architecture Overview

ระบบถูกออกแบบโดยแบ่งออกเป็น **3 Layers หลัก**

### 1️⃣ Presentation Layer
- จัดการ HTTP Request / Response
- Routing และ Controller
- ไม่ควรมี Business Logic

### 2️⃣ Business Logic Layer
- ประมวลผลกฎทางธุรกิจ
- ตรวจสอบข้อมูล (Validation)
- คำนวณและจัดการ Logic ต่าง ๆ

### 3️⃣ Data Access Layer
- ติดต่อฐานข้อมูล
- จัดการ CRUD Operations
- แยกการเข้าถึงข้อมูลออกจาก Business Logic

📄 รายละเอียดเชิงลึกดูได้ที่ไฟล์ `ARCHITECTURE.md`

---

## 📁 Project Structure

```
PRODUCT-MANAGEMENT/
├── node_modules/
├── public/                 # Frontend (UI)
│   ├── css/
│   ├── js/
│   └── index.html
├── src/                    # Backend (Layered Architecture)
│   ├── presentation/       # Controllers, Routes
│   ├── business/           # Services, Validators
│   └── data/               # Repositories, DB connection
├── ARCHITECTURE.md         # Architecture documentation
├── README.md               # Project documentation
├── package.json
├── package-lock.json
├── server.js               # Application entry point
├── products.db             # SQLite database (runtime)
└── .gitignore
```

---

## ⚙️ Technologies

- **Backend:** Node.js, Express.js
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript
- **Architecture Style:** Layered Architecture

---

## 🚀 Getting Started

### 1️⃣ Install Dependencies
```bash
npm install


---

## ✅ Learning Outcomes

* เข้าใจการออกแบบระบบด้วย Layered Architecture
* เขียนโค้ดที่อ่านง่ายและดูแลรักษาง่าย
* พร้อมสำหรับการสอบ Midterm วิชา Software Architecture
* เข้าใจการแยกความรับผิดชอบของแต่ละ Layer
---

**ผู้จัดทำ:** นางสาว ดาวประกาย เสาร์สิงห์
**รหัสนักศึกษา:** 67543210027-8
**วิชา:** ENGSE207 Software Architecture
**รูปแบบ:** Workshop / Practice Project
