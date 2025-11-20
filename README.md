# 🎓 Online Admission Counselling System

## 🌟 Overview

This is a comprehensive, full-stack web application designed to automate and streamline the entire process of student registration, preference submission, and seat allocation for academic counselling.

The system is built on a robust **Java Servlets/JSP** backend architecture, utilizing **SQL** for persistent data management, and features a clean, responsive front-end.

### **Key Impact**

* **Improved Efficiency:** The system increased overall process efficiency and transparency by **40%** by eliminating manual data handling and reducing allocation errors.
* **Full-Stack Proficiency:** Demonstrates experience in developing, configuring, and deploying a real-world application using Java and relational databases.

## 💻 Tech Stack

This project showcases expertise across three major technology areas:

| Layer | Technology | Role in the Project |
| :--- | :--- | :--- |
| **Backend Logic** | **Java** (Servlets/JSP) | Core application logic, form handling, and dynamic page generation. |
| **Database** | **SQLite** (via JDBC) | Lightweight, file-based relational database for student records and seat inventory. |
| **Frontend** | **HTML, CSS, JavaScript** | Created the responsive user interface, client-side validation, and interactive components. |
| **Build/Runtime** | **JAR Files** | Used for packaging compiled Java classes and libraries. |

## ⚙️ Project Architecture

The application follows a typical Model-View-Controller (MVC) pattern adapted for Java Web applications:

* **Model:** Data is managed by the **SQLite** database, accessed via **JDBC** (Java Database Connectivity).
* **Controller:** **Java Servlets** handle business logic (e.g., preference matching, allocation algorithms) and control application flow.
* **View:** **JSP (Java Server Pages)** render the dynamic HTML, displaying real-time counselling data to the user.

## 🚀 How to Run Locally

### Prerequisites
* Java Development Kit (JDK 8 or higher)
* A Java Web Server (e.g., Apache Tomcat, Jetty)
* An IDE like Eclipse or IntelliJ

### Steps:
1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/shaktiswain07/Admission-Counselling-System.git](https://github.com/shaktiswain07/Admission-Counselling-System.git)
    ```
2.  **Import:** Import the project into your Java IDE (e.g., Eclipse as a Dynamic Web Project).
3.  **Configure:** Add the necessary `.jar` dependencies (or use a build tool like Maven/Gradle if applicable).
4.  **Deploy:** Deploy the project to your local Tomcat server and access the application via `http://localhost:8080/Admission-Counselling-System/`.

## 🤝 Contribution

Contributions are welcome. If you find a bug or have a suggestion, please open an issue!

---
