# Gift_Of_The_Givers
Once the site is running, you can use the following routes:

🔑 Account (User Management)

/Account/Register → Register a new user by entering Full Name, Email, Password, and Phone Number.

/Account/Login → Log in using your email and password.

👥 Volunteers

/Volunteers/Register → Register as a volunteer with Full Name, Email, Phone Number, Skills, and Availability.

/Volunteers/Index → View a list of all registered volunteers.

🎁 Donations

/Donations/Create → Submit a donation by entering Donor Name, Item, Quantity.

/Donations/History → View all donations made, with donor name, item, quantity, and date.

🚨 Disaster Reports

/DisasterReports/Create → Submit a disaster report by providing Location and Description.

/DisasterReports/Index → View all submitted disaster reports, including date and location.

📂 Project Structure Overview

Controllers/ → Handles app logic (Account, Volunteers, Donations, DisasterReports).

Models/ → Defines database entities (Users, Volunteer, Donation, DisasterReport).

Views/ → Contains Razor pages for each feature.

ApplicationDbContext.cs → Database context for EF Core.

Program.cs → Application startup configuration.

Migrations/ → EF Core migration files.

✅ Next Steps

Add authentication roles (Admin, Volunteer, Donor).

Deploy the database to Azure SQL.

Publish the app to Azure App Service for online access.

👉 This guide can be used as your README.md so anyone can set up and test your project easily.

Would you like me to also include screenshots of the navigation (Register, Login, Donations, etc.) in the README so it looks like a proper user guide with visuals for your POE submission?
