# 🏥 Hospital Management MCP

## 📌 Project Overview

Hospital Management MCP is a Python-based project that manages hospital doctors and patient appointments using **FastAPI and Model Context Protocol (MCP)**.

The project allows users to register doctors, search doctors by specialization, book appointments, view appointment details, update appointments, and cancel appointments.

It integrates FastAPI REST APIs with MCP tools to provide easy interaction with hospital management functionalities.

## 🚀 Features

### Doctor Management
- Add new doctors.
- View all registered doctors.
- Search doctors by specialization.
- Update doctor information through the REST API.
- Prevent duplicate doctor IDs.

### Appointment Management
- Book hospital appointments.
- View all appointments.
- Update existing appointments.
- Cancel appointments.
- Validate doctor IDs before booking.
- Prevent duplicate appointment IDs.

## 🛠️ Technologies Used

- Python
- FastAPI
- Model Context Protocol (MCP)
- Pydantic
- Requests
- Uvicorn

## 📂 Project Structure

```text
Hospital_management_MCP/
│
├── main.py
│   └── FastAPI application and REST APIs
│
├── mcp_server.py
│   └── MCP server and hospital management tools
│
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/Punitha1705/Hospital_management_MCP.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Hospital_management_MCP
```

### Step 3: Install Required Packages

```bash
pip install fastapi uvicorn pydantic requests mcp
```

## ▶️ How to Run the Project

### Step 1: Start the FastAPI Server

Open the terminal and execute:

```bash
uvicorn main:app --reload
```

The API server will run at:

```text
http://127.0.0.1:8000
```

### Step 2: Open API Documentation

Visit the following URL in your browser:

```text
http://127.0.0.1:8000/docs
```

You can test the hospital management REST API endpoints using Swagger UI.

### Step 3: Start the MCP Server

Open another terminal and execute:

```bash
python mcp_server.py
```

The MCP server connects to the FastAPI application and provides hospital management tools through MCP.

## 🔧 Available MCP Tools

| Tool Name | Description |
|---|---|
| `get_all_doctors` | View all doctors |
| `search_doctors` | Search doctors by specialization |
| `add_doctor` | Register a new doctor |
| `get_all_appointments` | View all appointments |
| `book_appointment` | Book a new appointment |
| `update_appointment` | Update an appointment |
| `cancel_appointment` | Cancel an appointment |

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check API status |
| POST | `/doctors` | Add a doctor |
| GET | `/doctors` | Get all doctors |
| GET | `/doctors/specialization/{specialization}` | Search doctors |
| PUT | `/doctors/{doctor_id}` | Update doctor |
| POST | `/appointments` | Book appointment |
| GET | `/appointments` | Get all appointments |
| PUT | `/appointments/{appointment_id}` | Update appointment |
| DELETE | `/appointments/{appointment_id}` | Cancel appointment |

## 💡 Key Concepts Learned

- Building REST APIs using FastAPI.
- Creating and validating data models using Pydantic.
- Understanding Model Context Protocol (MCP).
- Integrating MCP tools with FastAPI.
- Performing CRUD operations.
- Connecting Python applications using HTTP requests.

GitHub: [Punitha1705](https://github.com/Punitha1705)

Project Repository: [Hospital Management MCP](https://github.com/Punitha1705/Hospital_management_MCP)

