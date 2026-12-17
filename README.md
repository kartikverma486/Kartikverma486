# CampusFind – Lost & Found Portal 🎒

A web-based Lost & Found Management System designed for college and university campuses. It helps students report lost belongings, publish found items, search for missing belongings, and submit claims to recover their property.

## 📌 About the Project

CampusFind provides a centralized digital platform for managing lost and found items within a college campus.

Instead of depending on notice boards, security guards, or WhatsApp groups, students can use this application to report missing items and find belongings reported by others.

## ✨ Features

- 👤 User Registration and Login
- 🔐 Secure Password Hashing
- 📢 Report Lost Items
- 🎒 Report Found Items
- 🔍 Search and Filter Items
- 📷 Upload Item Photographs
- 📋 View Detailed Item Information
- 🙋 Submit Item Ownership Claims
- 🔔 In-App Notifications
- 📊 User Dashboard
- 🛠️ Admin Dashboard
- ✅ Approve or Reject Claims
- 👥 Manage Registered Users
- 📌 Update Item Status

## 🛠️ Technologies Used

**Frontend:**
- HTML5
- CSS3
- Bootstrap 5.3.3
- JavaScript
- Jinja2

**Backend:**
- Python
- Flask

**Database:**
- SQLite

**Tools:**
- Visual Studio Code
- Python
- Git and GitHub
- Google Chrome

## ⚙️ How It Works

1. Students register and log in.
2. Users submit Lost or Found item reports.
3. Item information and photographs are stored.
4. Students search and filter available reports.
5. Users can submit claims for items they believe belong to them.
6. Administrators review and approve or reject claims.
7. Users receive in-app notifications about updates.

## 👨‍💻 User Roles

**Student/User**
- Register and log in.
- Report lost and found items.
- Search for belongings.
- Submit ownership claims.
- Track reports and claims.
- Receive notifications.

**Administrator**
- Manage item reports.
- Review ownership claims.
- Approve or reject claims.
- Update item statuses.
- Manage registered users.

## 📂 Project Structure

```text
CampusFind/
│
├── app.py
├── init_db.py
├── requirements.txt
├── README.md
│
├── templates/
│   ├── layout.html
│   ├── index.html
│   ├── auth.html
│   ├── report.html
│   ├── item_detail.html
│   ├── my_items.html
│   ├── my_claims.html
│   ├── notifications.html
│   └── admin_dashboard.html
│
└── static/
    ├── style.css
    └── uploads/
```

## 🔒 Security Features

- Password hashing using Werkzeug.
- Session-based authentication.
- Admin-only route protection.
- Email validation.
- Secure uploaded filenames.
- Image file validation.
- Database relationships and constraints.

## 🚀 Future Improvements

- AI-based lost and found item matching.
- Email and SMS notifications.
- QR-code-based item identification.
- Google Maps integration.
- Mobile application.
- Advanced analytics and reporting.

*These are proposed future enhancements.*

## 🎯 Project Objective

The main objective of CampusFind is to make the lost and found process easier, faster, and more organized by providing a centralized online platform for students and administrators.

## 👨‍💻 Developer

**Kartik Verma**

GitHub: https://github.com/kartikverma486

---

⭐ If you find this project useful, feel free to explore the repository and its source code.
