
# Django Note App 📝

A simple **Django-based Note Taking application** with support for **Docker**, **Jenkins CI/CD**, and easy deployment workflows.

This repository includes the Django backend, required configs for Dockerization, Jenkins pipeline, and setup scripts.

---

## 📌 Features

- Create, Read, Update, and Delete notes using Django  
- Docker support for containerized deployment  
- Jenkins pipeline configured for CI/CD  
- Ready to deploy on any Docker-compatible platform  
- Includes environment configurations and sample `.env`

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Backend | Django (Python) |
| Database | SQLite (default) |
| CI/CD | Jenkins |
| Deployment | Docker & Docker Compose |
| Web Server | Optional: Nginx (via Docker) |

---

## 🚀 Getting Started

### Prerequisites

Before running the app, make sure you have installed:

- 🐍 Python 3.9+  
- 🐳 Docker & Docker Compose  
- 📦 Git  
- 📡 Jenkins (optional for CI/CD)

---

## 🧾 Installation

### 1. Clone the repository

```sh
git clone https://github.com/mantu0tech/django-note-app.git
cd django-note-app
````

### 2. Copy & configure environment

Create a `.env` file in the root (next to `manage.py`) and add your Django secret key:

```
SECRET_KEY=your_secret_key_here
DEBUG=True
```

> Make sure to replace `your_secret_key_here` with a real secret key.

---

## 🐳 Using Docker

### Build the Docker image

```sh
docker build -t django-note-app .
```

### Run Docker container

```sh
docker run -d -p 8000:8000 django-note-app:latest
```

Now, visit ➜ [http://localhost:8000](http://localhost:8000)

---

## 🧪 Run Locally (Without Docker)

Install dependencies:

```sh
pip install -r requirements.txt
```

Run database migrations:

```sh
python manage.py migrate
```

Start the development server:

```sh
python manage.py runserver
```

Visit ➜ [http://127.0.0.1:8000](http://127.0.0.1:8000)

---

## ⚙️ Jenkins CI/CD Pipeline

This project includes a sample `Jenkinsfile` for automated builds and deployments.

1. Install Jenkins on your server
2. Add Docker support to Jenkins user
3. Create a new Pipeline job
4. Connect the job to this repository
5. Run the job to deploy/update your app

---

## 📦 Project Structure

```
├── mynotes/                # Django app with models, views, templates
├── notesapp/               # Django project directory
├── staticfiles/            # Static assets
├── Dockerfile              # Docker config for containerizing app
├── Jenkinsfile             # CI/CD configuration for Jenkins
├── docker-compose.yml      # Optional compose setup
├── requirements.txt        # Python dependencies
├── .env                    # Environment configuration (not committed)
├── db.sqlite3              # Default database
└── manage.py               # Django project runner
```

---

## 📝 Notes

* This app uses Django’s default SQLite database for simplicity.
* For production use, consider replacing with PostgreSQL or another robust DB.
* The `.env` file should *never* be committed — always keep it secret.

---

## 🙌 Contributing

Contributions are always welcome!
Feel free to submit PRs, open issues, or suggest features.

---

## 📜 License

This project is open source and available under the **MIT License**.

---

## 📫 Contact

Have questions? Reach out via GitHub issues or pull requests!

```

---

### 🔧 Tips for further polish (optional)

✅ Add **API endpoints documentation**  
✅ Add **authentication** (login/signup)  
✅ Enable **unit tests** in Jenkins pipeline  

---

If you want it **tailored with more details from the actual code (models/views/screenshots/API docs)** — you can paste parts of the code here and I’ll integrate them!
::contentReference[oaicite:1]{index=1}
```

[1]: https://github.com/mantu0tech/django-note-app.git "GitHub - mantu0tech/django-note-app: used for jenkins and docker"


<img width="846" height="826" alt="image" src="https://github.com/user-attachments/assets/d5b87c2f-6e44-431f-a5c3-05413c956760" />
