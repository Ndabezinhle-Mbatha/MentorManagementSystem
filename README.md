# Mentor Management System

A **C# Windows Forms** desktop application built for managing student-mentor allocations at a university. Developed as an academic project at the **University of KwaZulu-Natal (UKZN)**.

---

## Overview

The Mentor Management System streamlines the process of connecting students with mentors. It supports three user roles — **Admin**, **Mentor**, and **Student** — each with their own dashboard and functionality.

> *"Where Guidance Meets Growth – simplifying student-mentor connections."*

---

##  Features

### 🔐 Login & Sign Up
- Secure login system with role selection (Admin, Mentor, Student)
- Show/hide password toggle
- Sign Up form for new users with course and role selection

### 🛠️ Admin Panel
- View all **Students** and **Mentors** in data tables
- **Search** for students or mentors by ID
- **Allocate** students to mentors with status tracking (Active/Unactive)
- **Delete** records
- Full control over allocation management

### 👨‍🏫 Mentor Dashboard
- View a **list of allocated students** with their details
- **Profile page** to update personal info (name, phone number)
- Change password and update course
- Log Out

### 🎓 Student Dashboard
- View assigned **Mentor's Details** (up to 3 mentors shown)
- **Profile page** to update personal details
- Change password and update course
- Log Out

---

## 🖥️ Screenshots

### Login Page
![Login Page](images/Login_Page.png)

### Sign Up
![Sign Up](images/Sign_up.png)

### Admin Panel
![Admin Page](images/Admin_Page.png)

### Mentor Dashboard
![Mentor Home](images/Mentor_home.png)

### Mentor Profile
![Mentor Profile](images/mentor_profile.png)

### Student Dashboard
![Student Home](images/student_home.png)

### Student Profile
![Student Profile](images/Student_profile.png)

### Database ERD
![ERD](images/Mentor_Management_System(ERD).jpg)

---

## 🛠️ Tech Stack

| Technology | Details |
|---|---|
| Language | C# |
| Framework | .NET Framework 4.7.2 |
| UI | Windows Forms (WinForms) |
| IDE | Visual Studio 2022 |
| Database | Local XML Dataset (.xsd) |

---

## 📁 Project Structure

```
MentorManagementSystem/
├── LoginForm.cs / .Designer.cs        # Login screen
├── SignUpForm.cs / .Designer.cs       # Registration screen
├── Admin.cs / .Designer.cs            # Admin dashboard
├── Mentor.cs / .Designer.cs           # Mentor dashboard
├── Student.cs / .Designer.cs          # Student dashboard
├── MentorManagementDataSet.xsd        # Database schema
├── images/                            # App screenshots & assets
│   ├── Login_Page.png
│   ├── Sign_up.png
│   ├── Admin_Page.png
│   ├── Mentor_home.png
│   ├── mentor_profile.png
│   ├── student_home.png
│   ├── Student_profile.png
│   └── Mentor_Management_System(ERD).jpg
├── App.config                         # App configuration
└── MentorManagementSystem.csproj      # Project file
```

---

##  Getting Started

### Prerequisites
- Windows OS
- [Visual Studio 2019 or later](https://visualstudio.microsoft.com/) with **.NET desktop development** workload
- .NET Framework 4.7.2 or higher

### Running the Project

1. **Clone the repository**
   ```bash
   git clone https://github.com/Ndabezinhle-Mbatha/MentorManagementSystem.git
   ```

2. **Open in Visual Studio**
   - Open `MentorManagementSystem.sln`

3. **Build & Run**
   - Press `F5` or click **Start**

---

👥 Contributors

## 👥 Development Team & Contributions

This project was collaboratively developed by a six-member
team of Computer Science students at the University of
KwaZulu-Natal (UKZN).

### Team Members

| Name | Area of Responsibility |
|---|---|
| Ndabezinhle Mbatha | Project Coordination & System Integration |
| Khethukuthula Fortune Mnyandu | Database Design & Data Management |
| Kwanele Mthimkhulu | Administrator Dashboard & Mentor Allocation |
| Anele Zamabomvu Ngubane | Testing, Validation & Documentation |
| Msizi Mzomuhle Shamase | System Architecture & User Authentication |
| Khethelo Siyanda Zondi | Mentor & Student Dashboard Development |

### Individual Contributions

#### Ndabezinhle Mbatha
- Project coordination and planning.
- Integration of application components.
- Management of the overall application workflow.

#### Khethukuthula Fortune Mnyandu
- Database design and entity relationships.
- Structured dataset management.
- Student and mentor record management.
- Integration of data management functionality with Windows Forms.

#### Kwanele Mthimkhulu
- Administrator dashboard development.
- Student-to-mentor allocation functionality.
- Record searching and deletion.
- Allocation status management.

#### Anele Zamabomvu Ngubane
- Functional testing and validation.
- Identification of application errors.
- Project documentation and report editing.

#### Msizi Mzomuhle Shamase
- System architecture and UML modelling.
- Login and registration functionality.
- Role-based application navigation and authentication.

#### Khethelo Siyanda Zondi
- Mentor and student dashboard development.
- User profile management.
- Display of student-mentor allocation details.
- Personal information and password update functionality.

### Collaboration

The project was developed through a collaborative academic
development process, with team members responsible for
different components of the system and working together
towards a functional desktop application.

---


## 🔮 Future Improvements

- Strengthen password storage and authentication mechanisms.
- Enhance role-based access control.
- Improve input validation and exception handling.
- Introduce automated unit and integration testing.
- Implement automated student-mentor matching.
- Add notifications for new mentor allocations.
- Introduce reporting and data visualisation dashboards.
- Improve database backup and recovery mechanisms.
- Develop a web-based version for remote accessibility.

---


##License

This project is open source and available under the [MIT License](LICENSE).
