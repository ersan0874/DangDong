<h1 align="center">DangDong</h1>

<p align="center"><b>Split your share — settle group trip expenses without the arguments or the calculator.</b></p>

<p align="center"><b>English</b> · <a href="README.md">فارسی</a></p>

<p align="center">
  <img alt="Status: working" src="https://img.shields.io/badge/status-working-green">
  <img alt="Django" src="https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="by Toraj Mohseni" src="https://img.shields.io/badge/by-Toraj%20Mohseni-blue">
</p>

The group trip ends, but the accounting stays: one person paid for the hotel, another for fuel, someone covered dinner for everyone — and at the end nobody knows who owes whom. DangDong fixes exactly that: create a trip, add the participants, record each expense with who paid, and everyone's balance is calculated automatically.

> Screenshots have not been added to this repository yet; real screenshots will appear here and in the gallery as soon as they are ready.

## Table of contents

- [Features](#features)
- [Quick start](#quick-start)
- [How to use](#how-to-use)
- [Gallery](#gallery)
- [Tech and architecture](#tech-and-architecture)
- [Status and roadmap](#status-and-roadmap)
- [FAQ](#faq)
- [Contributing and license](#contributing-and-license)

## Features

- **User accounts** — sign up and log in; each user sees their own trips.
- **Trips and participants** — create a trip and add everyone travelling together.
- **Expenses with a payer** — every expense records who paid and who it is split between.
- **Automatic balances** — who owes and who is owed, with no manual maths and no spreadsheet.

## Quick start

Prerequisite: Python installed. Then run these commands in order:

```bash
git clone https://github.com/ersan0874/DangDong.git
cd DangDong
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cd trip_splitter
python manage.py migrate
python manage.py runserver
```

On Windows, activate the virtual environment with `.venv\Scripts\activate` instead.

Then open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

The default branch of this repository is `master`.

### Environment configuration

For a real (production) deployment, set these environment variables:

| Variable | Purpose |
|---|---|
| `DJANGO_SECRET_KEY` | Django's secret key |
| `DJANGO_DEBUG=0` | Turn debug mode off in production |
| `DJANGO_ALLOWED_HOSTS` | Hostnames allowed to serve the site |

> **Security note:** in production, always generate and set your own `DJANGO_SECRET_KEY`; never reuse any key from the repository history.

## How to use

1. **Sign up and log in** — with your own account.

2. **Create a trip** — name it and add your fellow travellers as participants.

3. **Record expenses** — for each expense, enter the amount and who paid, so it is split between the participants.

4. **Check the balances** — DangDong shows automatically how much each person owes or is owed; settling up is no longer guesswork.

## Gallery

Real screenshots are not ready yet, and we do not put fake images here. Once screenshots are taken, they will be added to this section from the `assets/` folder, each with a caption.

## Tech and architecture

Python with Django 5.2 for the backend and pages, and SQLite for development and local runs. The structure is simple and monolithic: users, trips, participants and expenses in one Django app, with balances computed from the recorded expenses.

```mermaid
flowchart LR
    A[User] --> B[DangDong - Django]
    B --> C[(SQLite)]
    B --> D[Each traveller's balance]
```

## Status and roadmap

- **Status:** working and usable.
- **Next:** a planned upgrade on 2027-01-13, including rotating the secret key and updating the project.
- **Screenshots:** real screenshots of the pages have not been added yet.

## FAQ

**What kinds of trips is it for?**
Any shared expense with several people in it: a road trip, a family holiday, or a get-together with friends.

**How is an expense split?**
Each expense is recorded with its payer and split between that trip's participants; everyone's final balance comes automatically from the total of all expenses.

**What does a real server deployment need?**
Set the environment variables above, use `DJANGO_DEBUG=0`, and always generate your own fresh secret key. The current database is SQLite, meant for development.

**Is there a public online version?**
Not yet; you run it yourself with the quick-start commands.

## Contributing and license

Have an idea, a bug, or a suggestion? Open an issue in this repository — it is welcome.

The license for this project has not been specified yet and is the owner's decision; until a license is announced, ask the owner before commercial use or republishing the code.

Built by [Toraj Mohseni](https://torajmohseni.ir) — if you want a similar tool for your trip or team, message me through my personal site: [torajmohseni.ir](https://torajmohseni.ir)
