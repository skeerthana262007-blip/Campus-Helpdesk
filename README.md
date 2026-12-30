🎓 CAMPUS HELPDESK SYSTEM

<p align="center">
  <img src="https://img.shields.io/badge/PROJECT-CAMPUS%20HELPDESK-6C63FF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/STATUS-UNDER%20DEVELOPMENT-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/PLATFORM-WEB%20APPLICATION-blue?style=for-the-badge" />
</p><h2 align="center">🚀 A Smart Digital Helpdesk for Modern College Campuses</h2><p align="center">
  <b>One Platform. Multiple Solutions. Smarter Campus Management.</b>
</p>---

🌟 Project Overview

Campus Helpdesk System is a smart, web-based college support platform developed to simplify communication between students and college administration.

Instead of visiting different departments or submitting manual complaints, students can digitally report their campus-related issues through a single platform.

The system provides an organized environment where students can submit requests, staff can manage complaints, and request statuses can be tracked efficiently.

Our vision is to transform traditional campus complaint management into a faster, smarter and more accessible digital experience.

---

💡 Why Campus Helpdesk?

Traditional complaint management can involve paperwork, repeated visits to departments and delays in communication.

Campus Helpdesk aims to solve these challenges through a centralized digital platform.

🎯 Key Goals

- Reduce manual complaint submission.
- Improve communication between students and staff.
- Organize complaints in a centralized system.
- Make request tracking easier.
- Support faster and more transparent issue management.
- Create a user-friendly digital campus experience.

---

✨ Core Features

👨‍🎓 1. Student Portal

- Easy-to-use student interface.
- Submit campus-related complaints.
- Enter student roll number and details.
- Select the relevant issue category.
- View submitted requests.

🏫 2. Classroom Issue Management

Students can report classroom-related problems such as:

- Projector not working.
- Fan or light problems.
- Damaged classroom furniture.
- Electrical issues.
- Other classroom maintenance requests.

🪪 3. ID Card Issue Management

- Report lost ID cards.
- Request ID card corrections.
- Report damaged ID cards.
- Submit ID card-related service requests.

🔐 4. Staff Authentication

- Secure staff login using Firebase Authentication.
- Authorized staff access.
- Separate student and staff workflows.

📊 5. Request Management

- View student requests.
- Organize complaints by category.
- Track request status.
- Update requests as they are processed.

☁️ 6. Firebase Integration

- Firebase Authentication.
- Cloud Firestore database.
- Cloud-based data storage.
- Real-time data synchronization where configured.

---

🔄 System Workflow

          🎓 STUDENT
               |
               ▼
        Open Helpdesk
               |
               ▼
       Enter Student Details
               |
               ▼
        Select Issue Type
               |
               ▼
       Submit Complaint
               |
               ▼
       ☁️ FIREBASE DATABASE
               |
               ▼
          👨‍💼 STAFF
               |
               ▼
       Review Student Request
               |
               ▼
        Update Request Status
               |
               ▼
       Student Tracks Progress

---

🧠 System Architecture

       STUDENT / STAFF
              |
              ▼
       WEB APPLICATION
              |
     ┌────────┴────────┐
     ▼                 ▼
  HTML & CSS      JavaScript
     |                 |
     └────────┬────────┘
              |
              ▼
       FIREBASE SERVICES
              |
      ┌───────┴────────┐
      ▼                ▼
 Authentication    Cloud Firestore
      |                |
      └───────┬────────┘
              |
              ▼
       REQUEST MANAGEMENT

---

🛠️ Technology Stack

Technology| Purpose
HTML5| Webpage Structure
CSS3| Styling and Responsive UI
JavaScript| Application Logic
Firebase Authentication| User Authentication
Cloud Firestore| Database Management
Git & GitHub| Version Control

---

📂 Project Structure

Campus-Helpdesk/
│
├── index.html
│
├── style.css
│
├── app.js
│
├── firebase-config.js
│
└── README.md

---

⚙️ Installation & Setup

Follow these steps to run the project locally.

Step 1: Clone the Repository

git clone https://github.com/skeerthana262007-blip/Campus-Helpdesk.git

Step 2: Navigate to Project Folder

cd Campus-Helpdesk

Step 3: Open in VS Code

code .

Step 4: Configure Firebase

1. Create a Firebase project.
2. Register your web application.
3. Enable Firebase Authentication.
4. Create a Cloud Firestore database.
5. Configure your Firebase credentials in "firebase-config.js".
6. Set appropriate Firestore security rules.

Step 5: Run the Application

Open the project using the VS Code Live Server extension.

---

🔒 Security & Authentication

Security is an important part of the Campus Helpdesk System.

- Firebase Authentication for staff access.
- Firestore security rules for database protection.
- Controlled access to authorized operations.
- Avoid exposing sensitive credentials.
- Validate user inputs before database operations.

---

🚀 Future Enhancements

The project can be extended with advanced features such as:

- 📱 Mobile-friendly application.
- 📧 Email notifications for complaint updates.
- 📈 Staff dashboard with analytics.
- 🔔 Instant request status notifications.
- 🧾 Unique complaint tracking ID.
- 🤖 AI-powered complaint categorization.
- 📊 Complaint statistics and visualization.
- 🏢 Department-wise complaint management.
- 🌐 Multi-department support.

---

🎨 User Experience

The application aims to provide:

- Simple and attractive interface.
- Easy navigation.
- Clear complaint categories.
- Organized request management.
- Responsive design for different devices.

---

👩‍💻 Developer

S. Keerthana

Aspiring Software Engineer

Computer Science and Engineering

GitHub: "@skeerthana262007-blip" (https://github.com/skeerthana262007-blip)

---

📌 Project Information

Details| Description
Project Name| Campus Helpdesk System
Project Type| Web Application
Domain| Campus Management
Database| Firebase Cloud Firestore
Authentication| Firebase Authentication
Development Status| Under Development

---

<h2 align="center">🌟 Our Vision</h2><p align="center">
  <b>Making Campus Support Smarter, Simpler and Faster.</b>
</p><p align="center">
  Built with 💜 and innovation.
</p><p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>
