# smart-ecommerce-price-comparison
A full-stack web application that compares product prices across multiple online stores, helping users find the best deals with price tracking, comparison, alerts, and smart recommendations.
Smart E-Commerce Price Comparison Platform
Project Overview
The **Smart E-Commerce Price Comparison Platform** is a full-stack web application developed to help users compare product prices across multiple online stores and identify the best available deal.
The platform provides product search, store-wise price comparison, price tracking, price history, wishlist management, price alerts, and an administrative dashboard.
The project is developed using **Python, Django, HTML, CSS, JavaScript, and SQL**.
Objectives

* Help users find the best product price quickly.
* Compare prices from multiple online stores.
* Track changes in product prices.
* Provide price history and comparison information.
* Allow users to create wishlists and price alerts.
* Provide an admin interface for managing products and prices.
* Create a responsive and user-friendly shopping comparison platform

 Key Features

 User Features

* User Registration
* User Login and Logout
* Product Search
* Product Details
* Price Comparison
* Wishlist
* Price Alerts
* Price History
* Responsive User Interface

 Price Comparison

Users can search for a product and compare its prices across different online stores.

Example:

| Store    |   Price | Status     |
| -------- | ------: | ---------- |
| Amazon   | ₹74,999 | Available  |
| Flipkart | ₹72,499 | Best Price |
| Myntra   | ₹76,000 | Available  |

The platform identifies the lowest available price to help users make better purchasing decisions.

Price Tracking

The application can maintain historical price information and display price changes over time.

Users can use this information to understand whether the current price is a good time to purchase.

 Price Alerts

Users can set a target price for a product.

Example:

> Current Price: ₹72,499
> Target Price: ₹65,000

The system can notify the user when the product reaches the desired price.

Admin Dashboard

Administrators can manage:

* Users
* Products
* Categories
* Store prices
* Price history
* Price alerts
* Product information

---

 System Architecture

                    USER
                      │
                      ▼
              WEB INTERFACE
          HTML + CSS + JavaScript
                      │
                      ▼
                   DJANGO
                  BACKEND
                      │
          ┌───────────┼───────────┐
          │           │           │
          ▼           ▼           ▼
       Product      Price       User
       Search     Comparison   Management
          │           │           │
          └───────────┼───────────┘
                      ▼
                  DATABASE
                SQLite / SQL
                      │
                      ▼
               Price Tracking
                      │
                      ▼
                Price Analytics

 Main Modules

1. User Module

Handles registration, login, logout, profiles, wishlist, and alerts.

 2. Product Module

Stores product information such as name, brand, category, image, description, and price.

3. Search Module

Allows users to search for products using keywords.

 4. Price Comparison Module

Compares product prices across multiple stores and identifies the lowest price.

 5. Price Tracking Module

Stores historical prices and displays price trends.

 6. Price Alert Module

Allows users to set target prices and receive notifications.

 7. Admin Module

Allows administrators to manage products, users, prices, and other platform data.

** Technologies Used**

 Frontend

* HTML5
* CSS3
* JavaScript
* Bootstrap

** Backend**

* Python
* Django

** Database**

* SQLite
* SQL

** Tools**
* Visual Studio Code
* Git
* GitHub

📂 Project Structure

smart-ecommerce-price-comparison/
│
├── pricecompare/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── products/
│   ├── admin.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── migrations/
│
├── templates/
│   ├── home.html
│   ├── login.html
│   ├── register.html
│   ├── products.html
│   └── comparison.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── screenshots/
│
├── manage.py
├── requirements.txt
├── .gitignore
└── README.md
⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/smart-ecommerce-price-comparison.git
```

### 2. Open the Project

```bash
cd smart-ecommerce-price-comparison
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

For macOS/Linux:

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Create an Admin Account

```bash
python manage.py createsuperuser
```

### 8. Start the Development Server

```bash
python manage.py runserver
```

Open the website in your browser:

```text
http://127.0.0.1:8000/
```

Admin dashboard:

```text
http://127.0.0.1:8000/admin/
```

---

## 📸 Screenshots

Add screenshots of your completed application here.

Recommended screenshots:

1. Home Page
  <img width="862" height="781" alt="Screenshot 2026-04-06 161046" src="https://github.com/user-attachments/assets/b6220a06-0118-409c-b5a5-b146eb66de76" />

2. Product Search
   <img width="862" height="781" alt="Screenshot 2026-04-06 161046" src="https://github.com/user-attachments/assets/92f268bb-174a-47f7-af39-b54fa68c6a11" />

3.Product Detail
<img width="1052" height="938" alt="Screenshot 2026-04-06 161206" src="https://github.com/user-attachments/assets/a23ce627-b187-4665-ac31-3e0676921937" />

 Future Enhancements

The project can be further enhanced with:

* Machine Learning-based price prediction
* AI-powered buying recommendations
* Personalized product recommendations
* Real-time price updates through permitted APIs
* Email and notification services
* Advanced analytics dashboard
* Mobile application
* Multiple currency support
* Product review and rating analysis

Security

The application can include:

* Django authentication
* Password hashing
* CSRF protection
* Form validation
* Secure environment variables
* Role-based admin access

Sensitive information such as passwords, API keys, and Django secret keys should not be uploaded to GitHub.


 Academic Information

**Project:** Smart E-Commerce Price Comparison Platform

**Degree:** Master of Computer Applications (MCA)

**Project Type:** Full-Stack Web Application

**Domain:** E-Commerce / Web Development


 Author

**Shaik Salma Anjum**

MCA Graduate | Full-Stack Development | Python | Django | SQL

Project Highlights

This project demonstrates practical knowledge of:

* Full-Stack Web Development
* Python Programming
* Django Framework
* Database Management
* SQL
* HTML/CSS/JavaScript
* User Authentication
* CRUD Operations
* Price Comparison Logic
* Data Visualization
* Git and GitHub
* Software Testing

 License

This project is developed for educational and portfolio purposes.
