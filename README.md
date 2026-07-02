# Python Flask Application Deployment on AWS EC2

## Introduction

This project explains the deployment process of a Python Flask web application on an AWS EC2 instance using Amazon Linux.  
The application was deployed by installing Python packages, cloning source code from GitHub, creating a virtual environment, and running the Flask server successfully.

The main purpose of this project was to understand:
- AWS cloud deployment
- Python application hosting
- Linux server management
- GitHub integration
- Virtual environment setup

---

# Technologies & Services

| Technology | Description |
|------------|-------------|
| AWS EC2 | Cloud Virtual Machine |
| Amazon Linux | Operating System |
| Python 3 | Programming Language |
| Flask | Web Framework |
| Git | Source Code Management |
| Gunicorn | Python WSGI Server |

---

# Deployment Architecture

```text
Web Browser
     ↓
AWS EC2 Server
     ↓
Flask Application
     ↓
Python Environment
```

---

# Deployment Procedure

## Step 1 : Create EC2 Instance

- Login into AWS Console
- Open EC2 Dashboard
- Launch Amazon Linux instance
- Configure Security Group:
  - Port 22 → SSH
  - Port 5000 → Flask App

### Screenshot

![EC2 Instance](images/p1.png)

---

## Step 2 : Connect EC2 Using SSH

Connected Linux server through Git Bash using PEM key.

### Command

```bash
ssh -i my-key.pem ec2-user@your-public-ip
```

### Screenshot

![SSH Connection](images/ssh.png)

---

## Step 3 : Verify Python Installation

Checked Python and Pip versions.

### Commands

```bash
python --version
python3 --version
pip --version
```

---

## Step 4 : Install Python Pip

Installed pip package manager.

### Command

```bash
sudo yum install python3-pip -y
```

### Screenshot

![Pip Installation](images/p2.png)

---

## Step 5 : Install Git

Installed Git to clone project repository.

### Command

```bash
sudo yum install git -y
```

![Pip Installation](images/p3.png)
---

## Step 6 : Clone Flask Application

Cloned Python Flask application from GitHub repository.

### Commands

```bash
sudo git clone https://github.com/iamtruptimane/pythonapp.git
```

Check project files:

```bash
ls
```

Move into project folder:

```bash
cd pythonapp/
```

### Screenshot

![Git Clone](images/p4.png)

---

## Step 7 : Remove Extra Files

Deleted unnecessary files from project directory.

### Command

```bash
sudo rm -rf Dockerfile jenkinsfile README.md
```
![Pip Installation](images/p5.png)
---

## Step 8 : Create Virtual Environment

Created Python virtual environment for dependency management.

### Commands

```bash
sudo python3 -m venv myenv
```

Check environment files:

```bash
ls myenv/bin/
```

Activate environment:

```bash
source myenv/bin/activate
```





---

## Step 9 : Install Required Packages

Installed application dependencies using requirements file.

### Command

```bash
sudo pip install -r requirements.txt
```

### Installed Modules

- Flask
- Gunicorn
- Jinja2
- Werkzeug

### Screenshot

![Requirements Installation](images/p6.png)

---

## Step 10 : Run Flask Application

Started Flask application using Python.

### Command

```bash
python3 app.py
```

Application URL:

```text
http://your-public-ip:5000
```

### Screenshot

![Application Output](images/p7.png)

---

# Features of Project

- Flask Web Application Hosting
- AWS Cloud Deployment
- Python Virtual Environment
- GitHub Integration
- Linux Server Configuration
- Browser Access using Public IP

---

# Knowledge Gained

Through this project, I learned:
- EC2 instance creation
- Linux command handling
- Python package installation
- GitHub repository cloning
- Flask application deployment
- Virtual environment management
- Gunicorn server usage

---

# Final Conclusion

Successfully deployed a Python Flask web application on AWS EC2 using Amazon Linux.  
The application was executed through a virtual environment and accessed using the EC2 public IP address.  
This project improved my understanding of cloud deployment and Python application hosting.
