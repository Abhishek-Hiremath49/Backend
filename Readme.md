
# 🎓 Student Management API (FastAPI)

A **Student Management RESTful API** built with [FastAPI](https://fastapi.tiangolo.com/), [SQLAlchemy](https://www.sqlalchemy.org/), and [Alembic](https://alembic.sqlalchemy.org/) for database migrations.  
This API allows you to **create, read, update, and delete (CRUD)** student records efficiently with validation and clean architecture.

---

## 🚀 Features

- 🧑‍🎓 **Student Management** — Add, update, delete, and fetch student records
- 🔒 **Validation** — Ensures data integrity (email, phone, DoB, etc.)
- ⚡ **FastAPI** — High-performance Python framework
- 🗄️ **Database ORM** — SQLAlchemy integration
- 🔄 **Migrations** — Database version control with Alembic
- 📄 **Interactive Docs** — Auto-generated [Swagger UI](http://127.0.0.1:8000/docs) & [ReDoc](http://127.0.0.1:8000/redoc)

---

## 📂 Project Structure

```text
student_api/
├── app/
│   ├── main.py            # Application entry point
│   ├── database.py        # Database connection setup
│   ├── models.py          # SQLAlchemy models
│   ├── schemas.py         # Pydantic schemas for validation
│   ├── crud.py            # Database operations (CRUD)
│   ├── routes.py          # API routes
│   └── config.py          # Configuration settings
├── alembic/               # Alembic migration folder
├── students.db            # SQLite database (or MySQL if configured)
├── alembic.ini            # Alembic configuration file
├── requirements.txt       # Dependencies
└── README.md              # Documentation
```

---

## 🛠️ Tech Stack

- **Backend Framework:** [FastAPI](https://fastapi.tiangolo.com/)
- **ORM:** [SQLAlchemy](https://www.sqlalchemy.org/)
- **Database:** SQLite (default) / MySQL
- **Migrations:** [Alembic](https://alembic.sqlalchemy.org/)
- **Server:** [Uvicorn](https://www.uvicorn.org/)

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Abhishek-Hiremath49/backend.git
cd backend
```

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
# Activate venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Database Configuration

- By default, SQLite is used.
- For MySQL, edit `alembic.ini` and `app/database.py`:

```ini
# alembic.ini
sqlalchemy.url = mysql+pymysql://username:password@localhost:3306/student_db
```

### 5️⃣ Run Migrations

```bash
alembic upgrade head
```

### 6️⃣ Start the Server

```bash
uvicorn app.main:app --reload
```

Visit the API docs:
- [Swagger UI](http://127.0.0.1:8000/docs)
- [ReDoc](http://127.0.0.1:8000/redoc)

---

## 🧑‍💻 API Endpoints

| Method | Endpoint         | Description            |
|--------|------------------|------------------------|
| GET    | /                | Welcome Message        |
| GET    | /students/       | Get all students       |
| POST   | /students/       | Add a new student      |
| GET    | /students/{id}   | Get a student by ID    |
| PUT    | /students/{id}   | Update a student by ID |
| DELETE | /students/{id}   | Delete a student by ID |

---

## 🧾 Example Payload

**Create Student**

```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "phone": "+919876543210",
  "DoB": "2000-05-15",
  "gender": "Male",
  "course": "Computer Science",
  "college": "XYZ University"
}
```

---

## 🔍 Constraints Used

- **Name:** Non-empty, string only
- **Email:** Must be valid format
- **Phone:** Regex validation for numbers
- **Date of Birth:** Must be a valid date
- **Gender:** Choices like Male, Female, Other
- **Course & College:** Required fields

---

## 🧰 Alembic Commands

| Command                                      | Description                      |
|----------------------------------------------|----------------------------------|
| `alembic init alembic`                       | Initialize migration environment |
| `alembic revision --autogenerate -m "msg"`   | Create new migration             |
| `alembic upgrade head`                       | Apply all migrations             |
| `alembic downgrade -1`                       | Rollback one migration           |

---

## 📝 .gitignore Example

```gitignore
__pycache__/
*.pyc
venv/
*.db
alembic/versions/*.pyc
.env
```

---

## 📌 Future Improvements

- [ ] JWT Authentication
- [ ] Pagination for large data sets
- [ ] Docker setup
- [ ] Testing with Pytest

---

## 🤝 Contributing

1. Fork the repo
2. Create your branch: `git checkout -b feature-name`
3. Commit changes: `git commit -m 'Added new feature'`
4. Push branch: `git push origin feature-name`
5. Create a Pull Request

---

## 🧑‍🏫 References

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [SQLAlchemy Documentation](https://docs.sqlalchemy.org/)
- [Alembic Documentation](https://alembic.sqlalchemy.org/)
- [Uvicorn Documentation](https://www.uvicorn.org/)