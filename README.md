# 🚗 Online Customer Support System

## 📌 Overview

The **Online Customer Support System** is an Object-Oriented Programming (OOP) based application developed in C++.
It simulates a vehicle sales platform integrated with advanced customer support features such as chatbot assistance, call support, and administrative controls.

This system allows users to browse vehicles, interact with support services, and complete purchase-related activities efficiently.

---

## 🎯 Features

### 👤 Guest Users

* Browse available vehicles with limited details
* Register and become a system user

### 👥 Registered Users

* Secure login system (username/password or social authentication)
* View detailed vehicle information
* Save vehicles to preferences
* Access personalized dashboard
* Get real-time support via:

  * 💬 Chat Assistant
  * 📞 Call Assistant

### 🤖 Customer Support

* AI-powered Chat Assistant for quick queries
* Call Assistant for personalized help
* Inquiry tracking system

### 🚗 Vehicle Management

* View vehicle details (price, model, availability)
* Financing options
* Real-time availability updates

### 💳 Payment System

* Process vehicle purchases
* Manage transactions
* Maintain transaction history

### 🔔 Notifications

* Alerts for new vehicles and offers
* Personalized notifications

### 🔐 Authentication & Security

* Secure login system
* Credential management
* Activity tracking

### 🧑‍💼 Admin & Marketing

* Manage users and listings
* Monitor system activity
* Identify high-value customers
* Launch marketing campaigns

---

## 🏗️ System Architecture

The system is designed using **Object-Oriented Concepts**:

* Encapsulation
* Inheritance
* Composition
* Association

### 🧩 Main Classes

* `Guest`
* `User`
* `Vehicle`
* `Admin`
* `MarketingManager`
* `ChatAssistant`
* `CallAssistant`
* `PaymentProcessor`
* `NotificationService`
* `AuthenticationService`
* `Inquiry`

---

## 🔄 Relationships

* **Inheritance**:

  * `MarketingManager`, `ChatAssistant`, `CallAssistant` ← `Admin`

* **Composition**:

  * `User` → `Inquiry`
  * `PaymentProcessor` → `User`

* **Associations**:

  * `User` ↔ `Vehicle`
  * `Admin` → `Vehicle`, `AuthenticationService`

---

## 🛠️ Technologies Used

* Language: **C++**
* Paradigm: **Object-Oriented Programming**
* Concepts: Classes, Objects, Inheritance, Composition, Associations


---


## 👨‍💻 Contributors

* B G S H Dilshara
* T G C Theekshana
* D T Samaranayaka
* K H S Dinsara
* G H C R Saumya

---

## 📌 Future Improvements

* GUI interface (Qt / Web-based frontend)
* Database integration (MySQL / MongoDB)
* AI chatbot enhancement
* REST API support
* Deployment as a web application

---

## 📜 License

This project is developed for academic purposes.
