# Student Application

A simple Student Application project built using **HTML, CSS, JavaScript, Node.js, Express.js, MySQL, AWS EC2, Amazon RDS, and Nginx**.

This project demonstrates frontend and backend integration with a MySQL database hosted on Amazon RDS.

## 🚀 Technologies Used

- **Frontend:** HTML, CSS, JavaScript
- **Web Server:** Nginx
- **Backend:** Node.js, Express.js
- **Database:** MySQL
- **Cloud Platform:** AWS EC2
- **Database Hosting:** Amazon RDS

---

## 1. Frontend Setup (Nginx)

Update the system and install Nginx.

```bash
sudo apt update -y
sudo apt install nginx -y
```

Start and enable Nginx.

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

Navigate to the Nginx web directory.

```bash
cd /var/www/html
```

Remove the default Nginx page.

```bash
sudo rm index.nginx-debian.html
```

Create the frontend HTML file.

```bash
sudo vim index.html
```

Add your HTML, CSS, and JavaScript code.

---

## 2. Backend Setup (Node.js & Express.js)

Install Node.js and npm.

```bash
sudo apt install nodejs npm -y
```

Check installed versions.

```bash
node --version
npm --version
```

Create a backend project directory.

```bash
mkdir student-backend
cd student-backend
```

Initialize the Node.js project.

```bash
npm init -y
```

Install required dependencies.

```bash
npm install express mysql2
```

Create the backend server file.

```bash
vim server.js
```

Start the backend server.

```bash
node server.js
```

---

## 3. AWS RDS Database Setup

Install the MySQL client.

```bash
sudo apt install mysql-client -y
```

Check MySQL version.

```bash
mysql --version
```

Connect to the Amazon RDS instance.

```bash
mysql -h <RDS-ENDPOINT> -u <USERNAME> -p
```

Create the database.

```sql
CREATE DATABASE student_db;
```

Select the database.

```sql
USE student_db;
```

Create a student table.

```sql
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    course VARCHAR(100)
);
```

---

## 4. Frontend and Backend Integration (Nginx Reverse Proxy)

Open the Nginx configuration file.

```bash
sudo vim /etc/nginx/sites-available/default
```

Configure Nginx to serve frontend files and forward API requests to the Node.js backend.

Example configuration:

```nginx
server {
    listen 80;
    server_name _;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Test the Nginx configuration.

```bash
sudo nginx -t
```

Reload Nginx.

```bash
sudo systemctl reload nginx
```

**Note:** Ensure your Express backend is listening on port 3000.

---

## 5. Backend and Database Integration

Create the database connection file.

```bash
vim db.js
```

Use the MySQL2 package to connect the Node.js backend with Amazon RDS.

Configure the following details:

- RDS Endpoint
- Database Username
- Database Password
- Database Name: student_db

Keep database credentials secure using environment variables.

Install dotenv:

```bash
npm install dotenv
```

---

## 6. Project Workflow

1. User opens the application through a browser.
2. Nginx serves the frontend files.
3. Frontend sends API requests to the Node.js backend.
4. Express.js processes the API requests.
5. Backend connects to Amazon RDS MySQL.
6. Student information is stored and retrieved from the database.
7. The response is displayed on the frontend.

---

## 7. Key Learning Outcomes

- Linux server administration
- Nginx installation and configuration
- Node.js backend setup
- Frontend and backend integration
- MySQL database connectivity
- AWS EC2 deployment
- Amazon RDS configuration
- Nginx reverse proxy configuration

---

## 👨‍💻 Author

**Om Thorat**

Aspiring DevOps Engineer | AWS | Linux | Docker | Jenkins | Kubernetes | CI/CD

