# Django User Management Application

This project is a web application built with the Django framework to handle user registration and management. It includes custom models, forms, and views for creating new user accounts.

---

## 1. Features

-   **User Registration:** A form-based system for new users to sign up.
-   **User Model:** A custom `UserForm` model to store user details.
-   **Form Validation:** Built-in checks for unique usernames and email addresses.
-   **Message Handling:** Utilizes Django's `messages` framework to provide feedback to the user on success or failure.
-   **Static/Media File Management:** Configured to properly serve static assets and media files.

---

## 2. Prerequisites

Before you begin, ensure you have the following installed on your machine:

* **Python** (version 3.8 or higher is recommended)
* **pip** (Python's package installer)
* **Git**

---

## 3. Getting Started

### 3.1. Cloning the Repository

To get a local copy of this project, open your terminal or command prompt and run the following command, replacing `your-repository-url` with the actual URL of your project's Git repository:

```bash
git clone your-repository-url
```

Navigate into the project directory:

```bash
cd your-project-name
```

### 3.2. Setting Up the Virtual Environment

It is highly recommended to use a virtual environment to manage project dependencies.

1.  **Create a virtual environment:**
    ```bash
    python -m venv venv
    ```

2.  **Activate the virtual environment:**
    * **On Windows (PowerShell):**
        ```bash
        .\venv\Scripts\activate
        ```
    * **On macOS/Linux:**
        ```bash
        source venv/bin/activate
        ```
    You should see `(venv)` at the beginning of your terminal prompt, indicating it's active.

### 3.3. Installing Dependencies

Install the necessary packages for the project. Based on your code, the primary dependency is Django.

1.  **Create a `requirements.txt` file** in your project's root directory and add `Django` to it:
    ```
    Django>=3.2
    ```

2.  **Install the packages:**
    ```bash
    pip install -r requirements.txt
    ```

### 3.4. Applying Database Migrations

Your `models.py` file defines a new `UserForm` model. You need to create and apply migrations to set up the corresponding database table.

```bash
python manage.py makemigrations accounts
python manage.py migrate
```

### 3.5. Creating a Superuser (Optional but Recommended)

This step allows you to access the Django admin panel to view and manage the users you create.

```bash
python manage.py createsuperuser
```
Follow the prompts to create your superuser account.

---

## 4. Running the Application

Once everything is set up, you can run the development server.

1.  Make sure your virtual environment is still activated.
2.  Run the following command from the project's root directory (where `manage.py` is located):

    ```bash
    python manage.py runserver
    ```

3.  The application will be accessible at `http://127.0.0.1:8000/`.

---

## 5. Usage

* **Registration Page:** To view the registration form, navigate to `http://127.0.0.1:8000/register/`. You can fill out this form to create a new user entry in the database.
* **Base Page:** The base page is available at `http://127.0.0.1:8000/base/`.
* **Admin Panel:** Log in to the admin panel at `http://127.0.0.1:8000/admin/` with your superuser credentials to view and manage the `UserForm` entries.
* **Static Files:** Your `settings.py` file has been configured to serve static and media files. Ensure your static files are placed in the `/static/` directory within your project.

