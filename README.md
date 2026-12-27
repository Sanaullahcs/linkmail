# linkmail

A full-stack email outreach app. It finds contact emails for a search, sends messages to them, and keeps a history of what was sent.

## Features

- Sign up and sign in with JWT authentication
- Search for contact emails by role, country and state
- Send emails through Nodemailer
- Email history per account
- Export results to Excel

## Stack

| Part | Tech |
|:--|:--|
| Front end | React, Vite, React Router, SheetJS (xlsx) |
| Back end | Node.js, Express, Puppeteer, Cheerio, Nodemailer |
| Database | MongoDB with Mongoose |

## Getting started

### Back end

```bash
cd backend
npm install
npm start
```

Create `backend/.env` first. The server reads these variables:

| Variable | Purpose |
|:--|:--|
| `PORT` | Port the API listens on |
| `DB` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign auth tokens |
| `PERSONAL_EMAIL`, `APP_PASSWORD` | Mail account used by Nodemailer |
| `SEARCH_URL`, `SITE_URL`, `USER_AGENT`, `MAIN_DIV`, `SECOND_DIV`, `START_PAGE`, `PAGE_NO`, `EMAIL_EXTENSION` | Search and scraping settings |
| `POST_API_URL`, `POST_API_HOST`, `POST_API_KEY`, `POST_API_METHOD` | Posts API settings |

Never commit `.env`.

### Front end

```bash
cd frontend
npm install
npm run dev      # dev server
npm run build    # production build
```

## Structure

| Path | Purpose |
|:--|:--|
| `backend/server.js` | Express entry point |
| `backend/routes` | Sign-up, search, send and history routes |
| `backend/models` | Mongoose models (`Email`, `Signup`) |
| `backend/middleware` | Auth middleware |
| `frontend/page` | Sign-up, main, email and history pages |

## Responsible use

Only contact people who have agreed to hear from you, and follow the terms of any site you collect data from and the email laws that apply to you.
