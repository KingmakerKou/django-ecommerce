# 🛒 ShopDjango — Full Stack E-Commerce Platform

A fully functional e-commerce web application built with **Django (Python)** and **SQLite**, featuring product listings, shopping cart, checkout flow, and complete order management.

> Built solo as a backend-focused full-stack project demonstrating Django MVT architecture, ORM, and role-based access control.

---

## 🚀 Features

- 🔐 **User Authentication** — Signup, Login, Logout with Django's built-in auth system
- 👤 **Role-Based Access** — Customer vs Admin roles
- 🛍️ **Product Listing** — Category filtering, product detail pages
- 🛒 **Shopping Cart** — Add, update quantity, remove items; live total
- 📦 **Checkout & Orders** — Full checkout flow with shipping details, order tracking
- 🖥️ **Django Admin Panel** — Manage products, categories, orders, users
- 🗄️ **SQLite Database** — Relational schema via Django ORM

---

## 🧱 Tech Stack

| Layer     | Technology                     |
|-----------|-------------------------------|
| Backend   | Python 3.x, Django 4.2        |
| Database  | SQLite (via Django ORM)       |
| Frontend  | HTML5, Bootstrap 5, CSS3      |
| Auth      | Django built-in auth system   |
| Dev Tools | Git, VS Code / PyCharm        |

---

## 📁 Project Structure

```
ecommerce_project/
├── ecommerce/               # Project config
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── store/                   # Main app
│   ├── models.py            # Product, Cart, Order models
│   ├── views.py             # All view logic
│   ├── forms.py             # Signup, Login, Checkout forms
│   ├── urls.py              # URL routing
│   ├── admin.py             # Admin panel config
│   └── templates/store/     # All HTML templates
├── media/                   # Product images (auto-created)
├── static/                  # CSS/JS assets
├── db.sqlite3               # SQLite database
├── manage.py
└── requirements.txt
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/django-ecommerce.git
cd django-ecommerce
```

### 2. Create a virtual environment
```bash
python -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Create an admin (superuser)
```bash
python manage.py createsuperuser
```

### 6. Run the development server
```bash
python manage.py runserver
```

Visit: **http://127.0.0.1:8000**  
Admin Panel: **http://127.0.0.1:8000/admin**

---

## 🗄️ Database Models

```
User ──< Order ──< OrderItem >── Product >── Category
User ──  Cart  ──< CartItem  >── Product
```

- **Category** → name, slug
- **Product** → name, price, stock, image, category (FK)
- **Cart** → one-to-one with User
- **CartItem** → cart (FK), product (FK), quantity
- **Order** → user (FK), status, shipping details, total_price
- **OrderItem** → order (FK), product (FK), price snapshot, quantity

---

## 🔑 Key Concepts Demonstrated

- ✅ Django MVT Architecture (Models, Views, Templates)
- ✅ Django ORM — ForeignKey, OneToOneField, related_name queries
- ✅ `@login_required` decorator for protected routes
- ✅ Django Forms with validation
- ✅ `transaction.atomic()` for safe order creation
- ✅ Django Admin with `list_display`, `list_editable`, inline models
- ✅ CSRF protection on all forms
- ✅ Session-based authentication

---

## 📸 Screenshots

> *(Add screenshots after running locally — Home page, Product listing, Cart, Admin panel)*

---

## 📝 LinkedIn Post Template

> Built a full-stack **E-Commerce Platform** from scratch using **Django & Python** 🐍
>
> Features:
> ✅ Product listings with category filtering  
> ✅ Shopping cart with live quantity updates  
> ✅ Secure checkout & order management  
> ✅ Role-based auth (customer / admin)  
> ✅ Django Admin panel for inventory & order control  
>
> Tech: Django · Python · SQLite · Bootstrap 5 · Django ORM · MVT Architecture  
>
> 🔗 GitHub: [link]  
> #Python #Django #WebDevelopment #BackendDevelopment #OpenToWork

---

## 🤝 Contributing

Pull requests welcome. For major changes, open an issue first.

---

## 📄 License

MIT License — free to use and modify.
