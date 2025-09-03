# Student Registration System

**Name:** OKOI PAUL ETTA 
**Matric Number:** 23/CSC/201  
**Course Code:** CSC 282  
**Assignment Title:** Student Registration System  

---

## Project Description
This project is a simple PHP/MySQL web application that allows students to register by filling out a form. The details are validated and stored in a database, and all registered students can be viewed in a table.

---

## Project Files
- **index.php** — Student registration form (HTML + CSS).  
- **process.php** — PHP script to validate input and save data into MySQL.  
- **view.php** — Displays all registered students in a table.  
- **db.sql** — SQL script to create the database and table.  
- **README.md** — Documentation and setup instructions.  

---

## Requirements
- XAMPP (or any PHP + MySQL environment).  
- PHP 7.x or higher.  
- MySQL database server.  
- Web browser.  

---

## Setup Instructions

### Step 1: Install Environment
1. Download and install **XAMPP** from [Apache Friends](https://www.apachefriends.org).  
2. Start **Apache** and **MySQL** in the XAMPP Control Panel.  

### Step 2: Set Up the Project
1. Copy the `student_registration_app` folder into the `htdocs` directory of your XAMPP installation.  
   - Example: `C:\xampp\htdocs\student_registration_app` (on Windows).  
2. Open [http://localhost/phpmyadmin](http://localhost/phpmyadmin) in your browser.  
3. Create a database named `student_db`.  
4. Import the **db.sql** file into `student_db` (use the Import tab in phpMyAdmin).  

### Step 3: Run the Application
- Open your browser and go to:  
  - **Registration Form:** [http://localhost/student_registration_app/index.php](http://localhost/student_registration_app/index.php)  
  - **View Students:** [http://localhost/student_registration_app/view.php](http://localhost/student_registration_app/view.php)  

### Step 4: Testing
1. Fill out the registration form (all fields are required, email must be valid).  
2. Submit the form.  
3. You’ll be redirected to the **view page**, where all registered students are displayed in a table.  

---

## Security Features
- Server-side validation (all fields required, email format check).  
- Prepared statements to prevent SQL injection.  
- Output sanitized using `htmlspecialchars()` to prevent XSS.  

---

## How to Upload to GitHub
1. Initialize git in your project folder:  
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
