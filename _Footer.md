# Project Wiki: Patient-Doctor Appointment Booking WebApp
## Backend Overview
This document provides an overview of the backend implementation for the Patient-Doctor Appointment Booking WebApp. The backend is built using PHP and MySQL, following the MVC (Model-View-Controller) architectural pattern. Unit testing is implemented using PHPUnit.

### Key Features
1.User Authentication

* Patients and doctors can register and sign in using standard email and password.
* Authentication is managed securely without third-party services.

2. Appointment Booking

* Patients can book appointments in available time slots.
* A calendar event with a meeting link is created for each booked appointment.

3. Feedback System

* Patients can provide feedback after their appointments.

## Technologies Used
* PHP: Server-side scripting language.
* MySQL: Database management system.
* PHPUnit: Testing framework for PHP.
* MVC Pattern: Architectural pattern for separating application logic.

## Directory Structure

`/project-root`
`|-- /app`
`|   |-- /controllers`
`|   |-- /models`
`|   |-- /views`
`|-- /config`
`|-- /public`
`|-- /tests`
`|-- /vendor`
`|-- index.php`
`|-- .htaccess`

* /app/controllers: Contains the controller classes that handle HTTP requests and responses.
* /app/models: Contains the model classes that interact with the database.
* /app/views: Contains the view templates.
* /config: Configuration files, such as database connection settings.
* /public: Publicly accessible files, including the entry point index.php.
* /tests: Unit tests.
* /vendor: Composer dependencies.

### Authentication
* Users (patients and doctors) can register and sign in using their email addresses and passwords.
* Passwords are securely hashed and stored in the database.

## Running Tests
To run the unit tests, execute the following command in the project root:
`vendor/bin/phpunit tests`

## Configuration
Configuration settings, such as database connection details, are stored in the /config directory.
// config/database.php

`return [`
    `'host' => 'localhost',`
    `'dbname' => 'appointment_db',`
    `'user' => 'db_user',`
    `'password' => 'db_password',`
`];`

## Initialization
The application is initialized through the index.php file in the /public directory, which sets up the routing and dispatches requests to the appropriate controllers.
`// public/index.php`

`require_once '../config/database.php';`
`require_once '../app/controllers/AuthController.php';`
`require_once '../app/controllers/AppointmentController.php';`
`require_once '../app/controllers/FeedbackController.php';`

`// Initialize the application`
`$app = new App();`
`$app->run();`


## Conclusion
The backend of the Patient-Doctor Appointment Booking WebApp provides a secure and efficient solution for managing user authentication, appointment booking, and feedback submission. Following the MVC pattern and utilizing PHPUnit for unit testing ensures maintainability and reliability of the codebase.