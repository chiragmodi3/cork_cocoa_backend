## 🚀 Tech Stack
- Python 3.x  
- Django  
- Django REST Framework  
- SQLite (can be replaced with MySQL/PostgreSQL)  
- Razorpay Payment Gateway 

## ⚙️ Setup Instructions

1️⃣ Clone the project

git clone <repo-url>
cd cork_cocoa_backend

2️⃣ Create & activate virtual environment

python -m venv venv
venv\Scripts\activate

3️⃣ Install dependencies

pip install django djangorestframework razorpay

4️⃣ Run migrations

python manage.py makemigrations
python manage.py migrate

5️⃣ Create admin user

python manage.py createsuperuser

6️⃣ Run server

python manage.py runserver

### 🔐 Admin Panel

http://127.0.0.1:8000/admin

From admin you can:

- Add categories
- Add products
- Add variants
- Manage orders
- Update stock

### 📦 API Endpoints

# Products
Endpoint	                 Method

/api/products/	             GET
/api/products/{id}/	         GET
/api/categories/	         GET

# Cart
Endpoint	                 Method

/api/cart/	                 GET
/api/cart/add/	             POST
/api/cart/update/	         PUT
/api/cart/remove/{item_id}/	 DELETE

# Orders
Endpoint	                 Method

/api/orders/create/	         POST
/api/orders/	             GET

# Payments (Razorpay)
Endpoint	                 Method

/api/payments/create/	     POST
/api/payments/verify/	     POST