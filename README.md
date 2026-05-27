# Habit Tracker with Pixela 🚴‍♂️

A Python-based habit tracking project using the Pixela API. This application allows users to create graphs, add daily activity pixels, update existing records, and delete activity data. Environment variables are securely stored using a `.env` file for better security and project management.

---

## Features ✨

- Create Pixela user account
- Create custom activity graphs
- Add daily activity tracking data
- Update existing pixel data
- Delete activity records
- Secure API token management using `.env`

---

## Technologies Used 🛠️

- Python
- Requests Library
- Pixela API
- Python Dotenv

---

## Project Structure 📂

```text
habit-tracker/
│
├── main.py
├── .env
└── requirements.txt
```

---

## Installation ⚙️

### 1. Clone Repository

```bash
git clone https://github.com/your-username/habit-tracker.git
```

### 2. Navigate to Project Folder

```bash
cd habit-tracker
```

### 3. Install Dependencies

```bash
pip install requests python-dotenv
```

---

## Environment Variables 🔐

Create a `.env` file in the root directory:

```env
TOKEN=your_pixela_token
USERNAME=your_username
GRAPH_ID=graph1
```

---

## Run the Project ▶️

```bash
python main.py
```

---

## Example Graph URL 📊

```text
https://pixe.la/v1/users/your_username/graphs/graph1.html
```

---

## Functionalities 🚀

### Create User
Creates a Pixela account.

### Create Graph
Creates a custom graph for habit tracking.

### Add Pixel
Adds daily activity data.

### Update Pixel
Updates existing activity records.

### Delete Pixel
Deletes activity data from the graph.

---

## 350 Character Project Description ✨

This Python Habit Tracker project uses the Pixela API to track daily activities visually through graphs. Users can create accounts, generate graphs, add/update/delete activity data, and securely manage API credentials using environment variables with a `.env` file. Ideal for learning APIs and automation.

---

## License 📄

This project is open-source and available for educational purposes.
