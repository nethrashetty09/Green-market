# Greenmarket - Farm to Consumer E-Commerce Platform

An innovative E-Commerce website enabling farmers to sell their produce at better rates while allowing buyers to purchase fresh farm produce directly. Our primary goal is to eliminate middlemen and provide an efficient, robust alternative to ease the agricultural marketplace flow.

## 🌾 Overview

Greenmarket is a comprehensive web-based marketplace connecting farmers directly with consumers. The platform features category-based and location-wise search capabilities, complete CRUD operations for product management, and a fully dynamic interface powered by MySQL and PHP.

---

## ✨ Key Features

### 👨‍🌾 Farmer Portal
- Product inventory management (Create, Read, Update, Delete)
- Product listing with descriptions and pricing
- Order management and fulfillment tracking
- Sales analytics and transaction history
- Farmer profile customization
- Secure authentication and password management
- Call center support for farmers

### 🛍️ Buyer Portal
- Browse and search agricultural products
- Advanced filtering by category, state, district, and other criteria
- Detailed product and farmer profile views
- Shopping cart management
- Quantity adjustment and cart operations
- Secure checkout process
- Order history and transaction tracking
- Save products for later feature
- User profile management and preferences

### 🔐 Admin Panel
- Product approval and management
- User account administration
- Transaction monitoring and management
- Platform analytics and oversight

### 🔒 Security & Authentication
- Secure buyer registration and login
- Secure farmer registration and login
- Password recovery functionality
- Session management
- User profile protection

---

## 🛠️ Technology Stack

| Component | Technology |
|-----------|-----------|
| **Frontend** | HTML5, CSS3, JavaScript |
| **Backend** | PHP 7+ |
| **Database** | MySQL |
| **Framework/Library** | Bootstrap, Font Awesome |
| **Server** | Apache (XAMPP/LAMP Stack) |

---

## 📁 Project Structure

```
Greenmarket/
├── Admin/                      # Admin dashboard and management
│   ├── insert_product.php      # Add products to database
│   └── includes/
│       └── db.php              # Database connection
├── Auth/                       # Authentication system
│   ├── BuyerLogin.php
│   ├── BuyerRegistration.php
│   ├── BuyerForgotPassword.php
│   ├── FarmerLogin.php
│   ├── FarmerRegister.php
│   └── FarmerForgotPassword.php
├── BuyerPortal/                # Buyer interface (latest version)
│   ├── BuyerHomepage.php       # Main dashboard
│   ├── Categories.php          # Browse by category
│   ├── Farmers.php             # Farmer listings
│   ├── CartPage.php            # Shopping cart
│   ├── Checkout.php            # Payment & order confirmation
│   ├── BuyerTransaction.php    # Order history
│   └── SearchResults.php       # Search functionality
├── BuyerPortal2/               # Alternative buyer interface
├── FarmerPortal/               # Farmer dashboard
│   ├── farmerHomepage.php      # Dashboard
│   ├── InsertProduct.php       # Add products
│   ├── MyProducts.php          # Manage products
│   ├── Orders.php              # View orders
│   ├── EditProduct.php         # Modify products
│   └── Transactions.php        # Sales history
├── Functions/                  # Shared PHP functions
│   └── functions.php
├── Includes/                   # Common includes
│   ├── db.php                  # Database configuration
│   ├── BuyerProfile.php
│   └── FarmerProfile.php
├── Styles/                     # CSS stylesheets
│   ├── Greenmarket.css
│   ├── BuyerHomepage.css
│   ├── BuyerLogin.css
│   └── ...
├── Images/                     # Static images
│   ├── Homepage/
│   ├── Crops/
│   ├── Fruits/
│   └── Vegetables/
├── Review/                     # Rating and review system
│   ├── rating.php
│   └── star.js
├── Greenmarket.sql             # Database schema
├── index.html                  # Landing page
└── README.md                   # This file
```

---

## 🚀 Getting Started

### Prerequisites
- PHP 7.0 or higher
- MySQL 5.7 or higher
- Apache Web Server (XAMPP/WAMP/LAMP Stack recommended)
- Modern web browser
- Git (for cloning the repository)

### Installation Steps

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/yourusername/Greenmarket.git
   cd Greenmarket
   ```

2. **Setup Database:**
   - Open phpMyAdmin (accessible via `http://localhost/phpmyadmin`)
   - Create a new database named `greenmarket`
   - Import the `Greenmarket.sql` file
   - Verify tables are created successfully

3. **Configure Database Connection:**
   - Edit `Includes/db.php` with your MySQL credentials:
     ```php
     $server = "localhost";
     $user = "root";           // Your MySQL username
     $password = "";           // Your MySQL password
     $database = "greenmarket";
     ```
   - Also update `Admin/includes/db.php` if different

4. **Setup Web Server:**
   - Place the project folder in your server's root directory:
     - **XAMPP:** `C:\xampp\htdocs\Greenmarket`
     - **WAMP:** `C:\wamp\www\Greenmarket`
   - Ensure write permissions for `/product_images` folder

5. **Launch Application:**
   - Start Apache and MySQL services
   - Open browser and navigate to: `http://localhost/Greenmarket/`
   - Or access the landing page through `index.html`

---

## 📱 Usage Guide

### For Farmers 👨‍🌾
1. Navigate to **Farmer Registration** (`auth/FarmerRegister.php`)
2. Fill in your details and create account
3. Log in with your credentials
4. Access **FarmerPortal** dashboard
5. Click **Insert Product** to add items to your inventory:
   - Enter product name, description, price
   - Select category (Vegetables, Fruits, Crops)
   - Upload product image
   - Set quantity available
6. Manage existing products through **My Products**
7. View incoming orders in **Orders** section
8. Track sales in **Transactions**

### For Buyers 🛍️
1. Navigate to **Buyer Registration** (`auth/BuyerRegistration.php`)
2. Create your buyer account
3. Log in to access **Buyer Portal**
4. **Browse Products:**
   - Use **Categories** to filter by type
   - Use **Search** with filters for location-based results
   - Apply **State/District** filters for local products
5. **Purchase Process:**
   - Click product to view details and farmer info
   - Add items to **Cart Page**
   - Adjust quantities as needed
   - Proceed to **Checkout**
   - Complete purchase
6. View **Transaction History** for past orders
7. **Save for Later** feature for wishlist

### For Admins 🔧
1. Access **Admin Panel** (`Admin/`)
2. Manage products and approve listings
3. Monitor user accounts and transactions
4. Handle platform administration as needed

---

## 🎨 Demo Screenshots

Screenshots of the application are available in the `Demo_Images/` directory.

---

## 📊 Database Structure

The MySQL database includes tables for:
- Users (Buyers & Farmers)
- Products
- Categories
- Orders & Transactions
- Reviews & Ratings
- Cart items
- User profiles

See `Documents/` folder for detailed database documentation.

---

## 🔐 Security Considerations

- Database credentials should never be committed to version control
- `.gitignore` is configured to exclude sensitive files
- Always use HTTPS in production environment
- Implement proper input validation and sanitization
- Keep PHP and MySQL updated to latest secure versions
- Enable proper file permissions and access controls

---

## 📝 Additional Documentation

Detailed technical documentation is available in the `Documents/` folder:
- Database structure diagrams
- Backend implementation notes
- API endpoints and functions
- Installation troubleshooting

---

## 🤝 Contributing

We welcome contributions! To contribute:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the terms specified in the LICENSE file.

---

## 👥 Project Team

| Name | Role | LinkedIn |
|------|------|----------|
| Abhishek Gupta | Developer | [Profile](https://www.linkedin.com/in/abhishek-gupta-a745221a0/) |
| Omkar Bhabal | Developer | [Profile](https://www.linkedin.com/in/omkar-bhabal-620b56192/) |
| Ansh Chhadva | Developer | [Profile](https://www.linkedin.com/in/ansh-chhadva-ab3902183/) |
| Calista Gonsalves | Developer | - |
| Gladina Raymond | Developer | [Profile](https://www.linkedin.com/in/gladina-raymond-2a56a8194/) |
| Arpit Bhat | Developer | [Profile](https://www.linkedin.com/in/arpit-bhat-00a37816a/) |

---

## 🎯 Mission

**Empowering Farmers, Serving Communities** 🌱

Greenmarket aims to revolutionize agricultural e-commerce by:
- Providing farmers with better selling opportunities
- Offering consumers fresh, direct-from-farm products
- Eliminating middleman markups
- Building sustainable agricultural marketplace
- Supporting local farming communities

---

## ❓ Support & Feedback

For issues, questions, or feedback:
- Open a GitHub Issue
- Contact the development team
- Check the Documentation folder for common solutions

---

**Last Updated:** February 2026
