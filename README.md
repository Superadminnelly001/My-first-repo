# DIAMOND Shop

A minimal Flask e‑commerce site where **only admins can sell**. 
Customers can browse, add to cart, and checkout. Super-admin can promote others to admin.

## Quick start (local)
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install Flask==2.3.3 Flask-SQLAlchemy==3.1.1 Werkzeug==2.3.7
export FLASK_APP=app.py  # Windows: set FLASK_APP=app.py
python -c "from app import db, app; app.app_context().push(); db.create_all()"
python app.py
```
Open http://127.0.0.1:5000

Default super-admin login:
- Email: `admin@diamond.shop`
- Password: `admin123` (CHANGE THIS in Admin → Users)

## Deploy free
- Render.com or Railway.app → create a Flask service
- Environment variables:
  - `SECRET_KEY` (random string)
  - `DATABASE_URL` (leave empty for SQLite, or use free Postgres)
  - Optional: `STRIPE_PUBLIC_KEY`, `STRIPE_SECRET_KEY`, `PAYPAL_CLIENT_ID`

## Payments
This demo saves orders and lets you mark them "paid" in Admin → Orders. 
To accept real payments, add Stripe/PayPal keys above and wire up your preferred provider (Stripe Checkout / PayPal Smart Buttons).

## Roles
- **Super-admin**: can promote/demote admins and other super-admins.
- **Admin**: can create/edit products and manage orders.
- **User**: can browse and buy only.

Enjoy!
