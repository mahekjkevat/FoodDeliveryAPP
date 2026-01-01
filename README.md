<p align="center">
  <img src="screenshots/app_icon.jpeg" width="140" alt="Mahek Cafe App Icon" />
</p>

<h1 align="center">🍔 Mahek Cafe – Food Delivery App</h1>

<p align="center">
  A modern Flutter-based food delivery application with real-time backend,
  secure authentication, image hosting, and scalable cloud architecture.
</p>

---

## 🚀 About the App

**Mahek Cafe** is a full-featured **Food Delivery Mobile Application** built using **Flutter**.  
The app is designed to handle real-world food ordering workflows including user authentication,
product browsing, cart management, wishlist, order tracking, and account management.

The backend architecture is cloud-based and scalable, ensuring fast performance and secure data handling.

---

## 🛠 Tech Stack & Architecture

### 🔹 Firebase (Firestore)
- Stores **all application data**
- Handles:
  - Users
  - Products
  - Categories
  - Cart items
  - Orders
  - Wishlist
  - Addresses
  - Order tracking
- Uses **multiple Firestore collections** to manage structured user data efficiently

### 🔹 ImageKit
- Used to **store all product and banner images**
- Provides fast CDN delivery and optimized images

### 🔹 Appwrite
- Used for **image storage support** where required

📌 **Image Flow Architecture**  
Images are uploaded to **ImageKit**, and the generated **image URLs** are stored inside **Firestore**.  
This keeps the database lightweight and improves app performance.

---

## ✨ Features

- User Authentication (Sign In / Sign Up / Forgot Password)
- Product Categories & Listings
- Add to Cart & Wishlist
- Address Management
- Order Placement & Tracking
- Search Products
- Account Management
- Clean & Modern UI
- Firebase-powered backend

---

## 📸 App Screenshots

### 🔐 Authentication
| Splash | Choose Page | Sign In |
|------|------------|--------|
| <img src="screenshots/1_splash.jpg" width="220"/> | <img src="screenshots/2_choose_page.jpg" width="220"/> | <img src="screenshots/3_sign_in.jpg" width="220"/> |

| Sign Up | Forgot Password | Home |
|-------|----------------|------|
| <img src="screenshots/4_sign_up.jpg" width="220"/> | <img src="screenshots/5_forgot.jpg" width="220"/> | <img src="screenshots/6_home_page.jpg" width="220"/> |

---

### 🛒 Shopping Flow
| View All | Categories | Product View |
|---------|------------|--------------|
| <img src="screenshots/7_View ALL.jpg" width="220"/> | <img src="screenshots/8_category.jpg" width="220"/> | <img src="screenshots/9_view_product.jpg" width="220"/> |

| Add to Cart | Cart | Wishlist |
|------------|------|----------|
| <img src="screenshots/10_add_to_cart.jpg" width="220"/> | <img src="screenshots/12_cart.jpg" width="220"/> | <img src="screenshots/14_wishlist.jpg" width="220"/> |

---

### 📦 Order & Account
| Process Order | Address | Order Tracking |
|--------------|---------|----------------|
| <img src="screenshots/11_process_to_order.jpg" width="220"/> | <img src="screenshots/12_addresss.jpg" width="220"/> | <img src="screenshots/15_tracking.jpg" width="220"/> |

| Search | Account | Info |
|-------|--------|------|
| <img src="screenshots/15_search.jpg" width="220"/> | <img src="screenshots/15_account.jpg" width="220"/> | <img src="screenshots/16_info.jpg" width="220"/> |

---

## 🧑‍💻 Developed By
**Mahek**  
Flutter Developer 🚀  

---

## 📌 Note
Sensitive configuration files and API keys are securely ignored using `.gitignore`
to ensure best security practices.
