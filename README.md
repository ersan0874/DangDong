# DangDong — دونگت رو حساب کن

سایت تقسیم هزینهٔ سفر گروهی با جنگو. سفر بساز، شرکت‌کننده‌ها و هزینه‌ها را وارد کن، و ببین هرکس چقدر باید به بقیه بدهد یا از بقیه بگیرد — بدون حساب‌وکتاب دستی و دعوای آخر سفر.

A Django web app for splitting group trip expenses. Create a trip, add participants and expenses, and see exactly who owes whom — no manual math at the end of the trip.

## امکانات / Features

- ثبت‌نام، ورود و خروج کاربر / User registration, login and logout
- ساخت سفر و افزودن شرکت‌کننده / Create trips and add participants
- ثبت هزینه‌ها با پرداخت‌کننده و تقسیم بین شرکت‌کننده‌ها / Record expenses with a payer, split among participants
- محاسبهٔ خودکار ماندهٔ هر نفر (بدهکار/طلبکار) / Automatic per-person balance calculation

## نصب و اجرا / Install & run

```bash
git clone https://github.com/ersan0874/DangDong.git
cd DangDong
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd trip_splitter
python manage.py migrate
python manage.py runserver
```

سپس مرورگر را باز کنید: http://127.0.0.1:8000/

Then open http://127.0.0.1:8000/ in your browser.

## تنظیمات / Configuration

برای محیط واقعی این متغیرها را تنظیم کنید / For production, set these environment variables:

- `DJANGO_SECRET_KEY` — کلید امنیتی جنگو / Django secret key
- `DJANGO_DEBUG=0` — خاموش‌کردن حالت دیباگ / turn debug off
- `DJANGO_ALLOWED_HOSTS` — دامنه‌های مجاز، با کاما جدا شده / comma-separated allowed hosts

## تکنولوژی / Stack

Python · Django 5.2 · SQLite (توسعه / development)

---

ساخته‌شده توسط [تورج محسنی](https://torajmohseni.ir) · Built by [Toraj Mohseni](https://torajmohseni.ir)
