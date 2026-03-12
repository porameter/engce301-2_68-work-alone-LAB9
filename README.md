🚀 Task Board System
N-Tier Architecture (Docker + Railway)
ENGCE301 — Software Design and Development

Week 7: Cloud Deployment Lab

👤 Student Information
	
Name	ปรเมษฐ สุริคํา
Student ID	66543206038-2
Course	ENGCE301 Software Design and Development
📌 Project Overview

This project demonstrates deployment of a Task Board web application using N-Tier Architecture with Docker containers and Railway Cloud Platform.

The goal of this lab is to understand:

Cloud deployment workflow

Containerized applications

Separation of system layers

Backend API and database integration

The application allows users to manage tasks through a web interface and REST API.

🏗 System Architecture

The system follows a 3-Tier / N-Tier Architecture.

           ┌────────────────────┐
           │      Browser       │
           │      Frontend      │
           │  (HTML / CSS / JS) │
           └─────────┬──────────┘
                     │ HTTP
                     ▼
           ┌────────────────────┐
           │     Backend API    │
           │   Node.js + Express│
           └─────────┬──────────┘
                     │ SQL
                     ▼
           ┌────────────────────┐
           │     PostgreSQL     │
           │      Database      │
           └────────────────────┘

Each layer has a different responsibility:

Layer	Responsibility
Frontend	User interface and interaction
Backend API	Business logic and REST API
Database	Persistent data storage

All services are deployed on Railway Cloud Platform.

🌐 Live Deployment
Service	URL
Frontend	https://attractive-spirit-production-e8e6.up.railway.app

Backend API	https://engce301-week6-ntier-docker-production.up.railway.app

API Health Check	https://engce301-week6-ntier-docker-production.up.railway.app/api/health

Database	Managed PostgreSQL (Railway Plugin)
✨ Features

The Task Board application includes the following features:

Create new tasks

Update task status

Delete tasks

View task statistics dashboard

Task priority management

🧰 Technology Stack
Frontend

HTML5

CSS3

JavaScript

Backend

Node.js

Express.js

REST API

Database

PostgreSQL

Deployment & DevOps

Docker

Docker Compose

Railway Cloud Platform

GitHub

🔗 API Endpoints
Method	Endpoint	Description
GET	/api/tasks	Get all tasks
GET	/api/tasks/:id	Get task by ID
POST	/api/tasks	Create new task
PUT	/api/tasks/:id	Update task
DELETE	/api/tasks/:id	Delete task
GET	/api/tasks/stats	Get task statistics
GET	/api/health	API health check

Example request:

GET /api/tasks

Returns all tasks stored in the database.

🐳 Running Locally with Docker
1️⃣ Clone Repository
git clone https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
2️⃣ Start Docker Containers
docker compose up -d

Docker will start:

Backend API container

PostgreSQL database container

Frontend container

3️⃣ Access the Application

Frontend

http://localhost:8080

Backend API

http://localhost:3000/api
⚙ Environment Variables

Example .env file:

DB_HOST=db
DB_PORT=5432
DB_NAME=taskboard_db
DB_USER=taskboard
DB_PASSWORD=password

NODE_ENV=development
PORT=3000

These variables configure the backend to connect to the PostgreSQL database.

📂 Repository Structure
week6-ntier-docker/
│
├── api/                     # Backend API
│   ├── package.json
│   ├── server.js
│   └── src/
│
├── frontend/                # Frontend application
│   ├── index.html
│   ├── css/style.css
│   └── js/app.js
│
├── database/                # Database initialization
│   └── init.sql
│
├── screenshots/             # Deployment screenshots
│   ├── dashboard.png
│   ├── frontend.png
│   ├── api-health.png
│   ├── logs.png
│   └── metrics.png
│
├── docker-compose.yml
├── CLOUD_DEPLOYMENT.md
└── README.md
📸 Deployment Screenshots

The screenshots/ directory includes images showing:

Railway deployment dashboard

Running services

Frontend application interface

API health endpoint

Logs and metrics

These screenshots confirm successful deployment on Railway.

🎯 Learning Outcomes

From this lab, the following concepts were practiced:

Deploying containerized applications to the cloud

Using Docker and Docker Compose

Implementing N-Tier Architecture

Integrating REST APIs with PostgreSQL

Managing cloud deployment with Railway

✅ Author: ปรเมษฐ สุริคํา
ENGCE301 — Software Design and Development