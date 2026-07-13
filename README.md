# 🍂 RealtyCo — UrbanRoots Homes (Real Estate DBMS)

A comprehensive Real Estate Database Management System (DBMS) built on top of **Django** and **MySQL**. The system includes a custom Web-based dashboard for multiple user roles, a REST API with JWT Authentication, and a custom Django-Jazzmin administrator panel themed with an elegant autumn aesthetic.

---

## 🛠️ Tech Stack

- **Backend Framework:** Django (v4.2+)
- **API Framework:** Django REST Framework (DRF)
- **Token Authentication:** djangorestframework-simplejwt (JWT)
- **Database:** MySQL
- **Admin Panel Customization:** django-jazzmin (Autumn Theme)
- **Frontend:** HTML5, CSS3 (Vanilla CSS), and JavaScript (integrated with Django templates)

---

## 👥 User Roles & Features

The application supports three distinct user roles with specific access levels and dashboards:

### 1. 🛡️ Administrator (`admin`)
- **Dashboard & User Management:** View user statistics, browse registered website users, and toggle their active/inactive status.
- **Jazzmin Admin Portal:** Full Django admin interface tailored with custom themes, branding, and permissions.
- **Manage Roles:** Create or promote website users to Managers or Agents.

### 2. 💼 Manager (`manager`)
- **Agent Onboarding:** Create new agents and associate them with your branch.
- **Deactivate Agents & Property Reassignment:** Deactivate agents who are leaving and automatically reassign their managed properties to other active agents.
- **Branch Analysis:** Visualize branch-level performance metrics, earnings, and statistics.
- **Agent Analysis:** Evaluate individual agent productivity, transaction volumes, and commissions.
- **Transaction View:** Inspect all transactions within the branch.

### 3. 🤝 Agent (`agent`)
- **Property Management:** Add new properties, update existing properties, and toggle property availability status.
- **Customer Management:** Register buyers and sellers, look up seller records, and map buyer interests.
- **Bidding System:** Place and manage bids on behalf of buyers for available properties.
- **Multi-Step Transactions:** Execute real estate transactions step-by-step from registration to completion.
- **Potential Buyers Match:** Auto-match potential buyers from the database based on property features and criteria.
- **Agent Analytics:** Monitor personal listings, successful transactions, and commissions.

---

## 📂 Project Directory Structure

```text
Real_Estate_DBMS/
├── .gitignore              # Git ignore files configuration
├── README.md               # Project documentation (this file)
└── v2/                     # Root folder of the Django project
    ├── manage.py           # Django CLI utility
    ├── requirements.txt    # Python dependencies list
    ├── setup.py            # Custom DB setup and user seeding script
    ├── api/                # REST API application (serializers, views, JWT auth)
    ├── real_estate_project/# Core Django configuration (settings, main urls, wsgi)
    └── realestate/         # Web application templates, models, views, and static assets
```

---

## 🚀 Setup & Installation Instructions

Follow these steps to run the project locally on your machine:

### Prerequisite Checklist
1. **Python 3.8+** installed.
2. **MySQL Server** installed and running on port `3306`.

### Step 1: Database Setup
1. Open your MySQL client (Command Line, Workbench, etc.).
2. Create a database named `real_estate`:
   ```sql
   CREATE DATABASE real_estate CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```
3. Run your external `populate_data.sql` script (if applicable) against the `real_estate` database to initialize the underlying schema and tables.

### Step 2: Configure Database Credentials
Open the Django settings file at [v2/real_estate_project/settings.py](file:///c:/Users/Lenovo/Desktop/Real_Estate_DBMS/v2/real_estate_project/settings.py#L68-L81) and configure your MySQL database credentials:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'real_estate',
        'USER': 'root',
        'PASSWORD': 'YOUR_MYSQL_PASSWORD',  # Update with your password
        'HOST': 'localhost',
        'PORT': '3306',
        'OPTIONS': {
            'charset': 'utf8mb4',
        },
    }
}
```

### Step 3: Install Dependencies
Navigate to the `v2` directory and install the required packages:
```bash
cd v2
pip install -r requirements.txt
```

### Step 4: Run the Setup Script
A custom setup script is provided to apply Django migrations and seed default users. Run the following command inside the `v2` directory:
```bash
python setup.py
```
This script will:
1. Apply Django migrations.
2. Ensure the custom `auth_user_website` authentication table exists.
3. Seed the database with the default users.

---

## 🔑 Seeding / Login Credentials

The following users are pre-configured by the setup script:

| Username | Password | Role | Description |
| :--- | :--- | :--- | :--- |
| `admin1` | `Admin@2024` | `admin` | Super Administrator |
| `manager1` | `Manager@1` | `manager` | Branch Manager 1 |
| `manager2` | `Manager@2` | `manager` | Branch Manager 2 |
| `agent1` | `Agent@1` | `agent` | Listing Agent 1 |
| `agent2` | `Agent@2` | `agent` | Listing Agent 2 |
| `agent3` | `Agent@3` | `agent` | Listing Agent 3 |

---

## 🖥️ Running the Server

Start the Django development server:
```bash
python manage.py runserver
```
- Access the Web Portal at: `http://127.0.0.1:8000/`
- Access the Admin Panel at: `http://127.0.0.1:8000/admin/`
- Access the API Docs at: `http://127.0.0.1:8000/api/`

---

## 🌐 API Reference

The project includes REST API endpoints built using Django REST Framework under the `/api/` prefix.

| Endpoint | HTTP Method | Description |
| :--- | :--- | :--- |
| `/api/login/` | `POST` | Authenticate and obtain JWT token pairs. |
| `/api/logout/` | `POST` | Invalidate current JWT authentication token. |
| `/api/me/` | `GET` | Retrieve the authenticated user's profile. |
| `/api/stats/` | `GET` | Fetch overall DBMS statistics (Admin only). |
| `/api/branches/` | `GET`, `POST` | View and edit branches data. |
| `/api/employees/` | `GET`, `POST` | View and edit employees records. |
| `/api/customers/` | `GET`, `POST` | Manage buyer/seller records. |
| `/api/properties/` | `GET`, `POST` | Create or update listings. |
| `/api/potential-buyers/` | `GET` | View matched list of potential buyers. |
| `/api/buyer-interests/` | `GET`, `POST` | Map property features to buyer queries. |
| `/api/transactions/` | `GET`, `POST` | Log and update real estate transaction flows. |
