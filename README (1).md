# Vehicle Theft Online Application Registration

A web application that allows vehicle owners to register a vehicle theft complaint online through a simple form, without visiting a police station in person. The submitted details are stored in a database so that authorities can view and manage the reported cases.

> This is a mini project developed for educational purposes.

---

## Problem Statement

Reporting a stolen vehicle usually requires visiting a police station and filling in paper forms, which can be slow and inconvenient, especially when the owner is far away or the theft is discovered late. Delays in reporting reduce the chances of recovering the vehicle. This project provides an online registration system so that a theft can be reported quickly from any device with internet access.

## Features

- Online vehicle theft complaint registration form
- Collects owner details, vehicle details and incident details
- Form validation to avoid empty or invalid entries
- Data stored securely in a database
- Confirmation message after successful submission
- View and manage registered complaints (admin / authority side)

## Information Collected in the Form

| Section | Fields |
|---------|--------|
| Owner details | Name, phone number, email, address |
| Vehicle details | Vehicle type, registration number, make and model, colour, chassis / engine number |
| Incident details | Date and time of theft, place of theft, description of the incident |

## Tech Stack

> Edit this table to match the technologies you actually used.

| Layer | Technology |
|-------|------------|
| Front end | HTML, CSS, JavaScript |
| Back end | PHP / Python (Flask) / Java *(choose yours)* |
| Database | MySQL / SQLite *(choose yours)* |
| Server | XAMPP / Local server *(choose yours)* |

## Project Structure

> Adjust the file names to match your project.

```
vehicle-theft-registration/
├── index.html          # Home page
├── register.html       # Theft complaint registration form
├── style.css           # Styling
├── script.js           # Form validation
├── submit.php          # Handles form submission (or app.py / servlet)
├── view_complaints.php # Lists registered complaints
├── database.sql        # Database and table creation script
└── README.md
```

## Installation and Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/vehicle-theft-online-registration.git
   cd vehicle-theft-online-registration
   ```

2. **Set up the database**
   - Open your database tool (for example phpMyAdmin).
   - Create a new database, for example `vehicle_theft_db`.
   - Import the `database.sql` file to create the required tables.

3. **Configure the connection**
   - Open the database connection file and update the host, username, password and database name.
   - Do not upload real passwords to GitHub.

4. **Run the project**
   - Copy the project folder into your server directory (for example `htdocs` in XAMPP) and start the server and database.
   - Open your browser and go to `http://localhost/vehicle-theft-online-registration`.

## Usage

1. Open the home page and click on the registration option.
2. Fill in the owner, vehicle and incident details.
3. Click **Submit** to register the complaint.
4. A confirmation message appears after successful submission.
5. Authorities can open the complaints page to view the registered cases.

## Future Improvements

- User and admin login with authentication
- Complaint ID generation and status tracking (registered, under investigation, recovered)
- Upload of documents and photos (RC book, vehicle images)
- Email or SMS notifications
- Search and filter options for complaints
- Integration with a vehicle database for automatic verification

## Author

**Shaik Vasim Taj**
Narayana Engineering College, Nellore, India

## License

This project is for educational purposes. Add a `LICENSE` file (for example MIT) if you want others to reuse your code.
