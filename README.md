# padua_DjangoConnection

## 1. Create the virtual environment
(Write what you did and why.)

    python -m venv venv
    venv\Scripts\activate

## 2. Install packages
(Which packages did you install?)

    pip install django
    pip install mysqlclient

## 3. Create the database
(What did you create in MariaDB?)

    CREATE DATABASE schooldb CHARACTER SET utf8mb4;
    CREATE USER 'schooluser'@'localhost' IDENTIFIED BY 'your-password';
    GRANT ALL PRIVILEGES ON schooldb.* TO 'schooluser'@'localhost';

## 4. Set DB_PASSWORD
(Why do we use an environment variable?)

    $env:DB_PASSWORD="your-password"

## 5. Run migrate
(What does migrate do?)

    python manage.py migrate

## 6. Create the superuser
(What is it used for?)

    python manage.py createsuperuser

## 7. Run checkdb
(What does the output show?)

    python manage.py checkdb