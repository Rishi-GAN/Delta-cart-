# 🌟 Delta-Cart : An Online E-Commerce Platform

Delta-Cart is a full-featured e-commerce web application built with **Node.js**, **Express**, **MongoDB**, and **EJS**.  
It allows users to browse products, manage carts and wishlists, and place orders via **Razorpay** payment gateway with signature verification and secure order storage.  
It also supports light/dark theme toggle, order history, and profile editing.

---

## 📸 Screenshots

> *(Add your actual image file paths or hosted links here)*

| Login Page | Shop Page | Cart Page |
|------------|-----------|-----------|
| ![Login]<img width="612" height="311" alt="image" src="https://github.com/user-attachments/assets/a9cefcf6-26b1-44d0-a4db-bbcf51918357" />
| ![Shop]<img width="604" height="301" alt="image" src="https://github.com/user-attachments/assets/2c930942-05f2-4ec7-939e-30bee492f595" />
 | ![Cart]<img width="614" height="308" alt="image" src="https://github.com/user-attachments/assets/a298dd04-753a-4db6-827a-82513565ffb1" />
 |

| Order History Page | Payment Page | Payment Success Page |
|--------------------|--------------|----------------------|
| ![Order History]<img width="607" height="307" alt="image" src="https://github.com/user-attachments/assets/2ea6808a-a62e-4094-a006-4f245b791ca7" />
 | ![Payment Page]<img width="616" height="311" alt="image" src="https://github.com/user-attachments/assets/dcc03f2f-50a5-4030-8e80-681be4f28143" />
 | ![Payment Success]<img width="609" height="298" alt="image" src="https://github.com/user-attachments/assets/deadc073-51c2-457c-8d68-89919aa80120" />
 |

---

## 🚀 Features

- 🛍️ **Product browsing** with filters: New, Discounted, In Stock  
- ❤️ Add/remove products from Wishlist  
- 🛒 Cart with dynamic quantity management (+/-)  
- 👤 Secure User authentication and session support  
- 🔐 Protected routes for logged-in users  
- 📦 Order placement with complete Razorpay payment flow  
- 🧾 Order history with timestamps  
- 🌗 Light/Dark theme toggle  
- 🖼️ Image upload and serving for product images  
- 🔧 Admin-only product management  

---

## 🧰 Tech Stack

| Layer         | Tech Stack |
|---------------|-----------|
| Backend       | Node.js, Express.js |
| Frontend      | EJS, Tailwind CSS |
| Database      | MongoDB + Mongoose |
| Authentication| Passport.js, express-session |
| Payment       | Razorpay API |
| Uploads       | Multer |

---

## 📁 Project Structure

Delta-cart/
├── config/ # Mongoose connection config
├── controllers/ # Passport auth logic
├── middlewares/ # isLoggedIn, isAdmin checks
├── models/ # Mongoose models (User, Product, Order)
├── public/ # Static assets (CSS, JS, product images)
├── routes/ # All Express routes
├── utils/ # Razorpay helpers, encryption
├── views/ # EJS templates
│ ├── partials/ # head.ejs, header, footer
│ └── *.ejs # cart, wishlist, shop, etc.
├── .env # Environment variables
├── .gitignore # Ignored files
├── app.js # Entry point
└── package.json # Project metadata

markdown
Copy
Edit

---

## 🔐 Razorpay Payment Integration

This app uses Razorpay for secure checkout and order handling.

**Setup Steps:**
1. Create a Razorpay Account → [https://razorpay.com](https://razorpay.com)  
2. Go to **Dashboard → API Keys** and generate:
   - `RAZORPAY_KEY_ID` (public key)
   - `RAZORPAY_SECRET` (private key)  

3. Add them to your `.env` file:
```env
RAZORPAY_KEY_ID=rzp_test_yourkey
RAZORPAY_SECRET=your_secret_key
💳 Payment Flow
User clicks Pay Now in the Cart page.

Frontend calls /create-order → backend creates Razorpay order.

Razorpay popup opens → user completes payment.

Frontend sends payment details to /verify-payment.

Backend verifies signature → saves order in MongoDB → clears cart.

✅ Secure – no secret keys exposed to the frontend.

🧪 How to Run the Project
Prerequisites

Node.js & npm installed

MongoDB (local or MongoDB Atlas)

Razorpay developer account

Installation

bash
Copy
Edit
git clone https://github.com/roni2668/SCatch.git
cd SCatch
npm install
Environment Variables (.env)

env
Copy
Edit
PORT=3000
MONGODB_URI=mongodb://localhost:27017/scatch
SESSION_SECRET=my_secret_session_key
RAZORPAY_KEY_ID=rzp_test_yourkey
RAZORPAY_SECRET=your_secret_key
Run

bash
Copy
Edit
npm run dev
Open http://localhost:3000 in your browser.

🛡 Security Best Practices
✅ Passwords hashed via passport-local-mongoose

✅ Razorpay secret never exposed on frontend

✅ All cart/order operations authenticated

⚠ Never commit .env file or real keys to GitHub

🙌 Author
Rishi Ganguly
Full Stack Developer | Java | Node.js | Spring Boot | MongoDB
📍 Kolkata, West Bengal
⚽ Football lover | 🎵 Music enthusiast

📃 License
MIT License – feel free to use or modify for personal and learning purposes.

📌 Future Enhancements
✅ Admin dashboard UI for managing products

🎟️ Coupon codes / promotions

📦 Real-time order tracking

🔍 Product search with fuzzy logic

🐳 Dockerization for deployment

yaml
Copy
Edit

