# Hafilaty

Hafilaty is a bus tracking project for passengers, drivers and bus agencies. The goal is to cut waiting times by showing where buses are and when they run.

This repository holds the project documents, the first interface designs, the database schema and a PHP/MySQL backend prototype. The driver apps are in separate repositories:

- [bus_tracking_app](https://github.com/yvuuus/bus_tracking_app): driver app using Firebase Realtime Database
- [hafilaty_driver](https://github.com/yvuuus/hafilaty_driver): driver app using Cloud Firestore

## What's inside

| Path | Content |
| --- | --- |
| [`Hafilaty SRS Vrs2.md`](Hafilaty%20SRS%20Vrs2.md) | Requirements specification, latest version ([v1](Hafilaty%20SRS%20Vrs1.md)) |
| [`Hafilaty Backlog Vrs1.md`](Hafilaty%20Backlog%20Vrs1.md) | Backlog and task split |
| [`comparative study.md`](comparative%20study.md) | Study of existing apps: TRAFI, BUSFOR and Chalo |
| [`db.sql`](db.sql) | Full database design: users, drivers, admins, routes, stops, trips, buses, schedules |
| [`project/`](project) | PHP backend prototype |
| [`project/database`](project/database) | Tables and sample data used by the prototype |

## Interface designs

| Login | Passenger |
| --- | --- |
| <img src="LoginPageV2.png" width="300" alt="Login page design, version 2"> | <img src="BusPassengerInterfaceV1.png" width="300" alt="Passenger interface design, version 1"> |

## Run the backend

You need [XAMPP](https://www.apachefriends.org/) (Apache, PHP and MySQL).

1. Copy the `project` folder into XAMPP's `htdocs` folder.
2. In phpMyAdmin, create a database called `project`.
3. Run the SQL from `project/database`, starting at the first `CREATE TABLE`.
4. Check the port in `project/connect.php`. It is set to `3307`; the MySQL default is `3306`.
5. Open `http://localhost/project/crud/readSchedule.php`. You should see the schedules as JSON.

## Endpoints

All of them are in `project/crud/` and return JSON.

| File | Input (POST) | Purpose |
| --- | --- | --- |
| `readSchedule.php`, `suggestions.php` | none | List all schedules |
| `search.php` | `depart`, `destination` | Search schedules |
| `addData.php` | `user_name`, `user_email`, `user_psw` | Add a user |
| `readData.php`, `getData.php` | none | List users |

## Status

This is a student prototype, meant to run locally only.

- `login.php` is empty and `signup.php` is unfinished.
- Passwords are not hashed and SQL queries are not parameterized. Both must be fixed before any real use.
- `db.sql` is the target design. The prototype uses the simpler tables in `project/database`.

## Team

| Member | Role |
| --- | --- |
| Meriem | Team leader, front end and UI/UX |
| Romaissa | Front end and UI/UX |
| Imtinane | Back end |
| Yousra | APIs |
