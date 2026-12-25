# 📚 BookNook – A Small Online Library

[![Live Demo](https://img.shields.io/badge/Live-Demo-22C55E)](https://booknook-client-rho.vercel.app)
![Next.js](https://img.shields.io/badge/Next.js-App_Router-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-UI-61DAFB?logo=react&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-Styling-38BDF8?logo=tailwindcss&logoColor=white)
![DaisyUI](https://img.shields.io/badge/DaisyUI-Components-5A0EF8)
![BetterAuth](https://img.shields.io/badge/Auth-BetterAuth-7C3AED)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white)

> ✨ **Add a book. Borrow a book. Return a book.**
> BookNook is a small online library where readers share books and borrow them for 7 days.

## 🔗 Links

| What | Link |
|---|---|
| 🌐 **Live site** | https://booknook-client-rho.vercel.app |
| 🔧 **Live API** | https://booknook-server-one.vercel.app |
| 💻 **Server repository** | https://github.com/mdimranuddin/booknook-server |

## ⚡ Try it in 1 minute

1. Open the [live site](https://booknook-client-rho.vercel.app) and click **Register**. Use any email. The password needs an uppercase letter, a lowercase letter and at least 6 characters. Or click **Continue with Google**.
2. Open **All Books**, choose a book and click **Borrow This Book**.
3. Go to **My Borrows** and click **Return Book**.
4. Open **Add Book**, upload a cover and add your own book. Then edit or delete it in **My Books**.
5. Click the moon button in the navbar to switch to dark mode.

> ℹ️ The **Forgot password** link only shows a message. Password reset is not built yet.

## ✨ Features

### 🔐 Accounts
- Email and password register and login, plus **Google login**, built with BetterAuth and the MongoDB adapter
- Password rules: uppercase, lowercase and at least 6 characters
- **Private routes**: logged-out users go to Login and come back to the page they wanted
- The user stays logged in after a page refresh

### 📖 Library
- Add books with **image upload** (imgbb), edit them in a modal, and delete them with a confirm popup
- **Borrow** a book for 7 days. Copies go down and up automatically, "Not Available" shows at 0 copies, and the same book cannot be borrowed twice
- **My Borrows** table with a Return Book button
- Only the **owner** of a book can edit or delete it

### 🎨 Design
- Sticker-style 3D look, floating book covers, tilt-on-hover cards and Framer Motion animations
- **Dark and light mode**, remembered after a refresh
- Fully responsive, with a custom 404 page, loading spinners, page titles and toast messages

## 🧭 Pages

| Route | Access | What it does |
|---|---|---|
| `/` | 🌍 Public | Slider, new arrivals, categories, how borrowing works |
| `/books` | 🌍 Public | All books in a grid |
| `/books/:id` | 🔒 Private | Book details and the Borrow button |
| `/add-book` | 🔒 Private | Add a book with an image upload |
| `/my-books` | 🔒 Private | Edit and delete your own books |
| `/my-borrows` | 🔒 Private | Borrowed books and Return Book |
| `/profile` | 🔒 Private | Your profile |
| `/login`, `/register` | 🌍 Public | Email and Google authentication |
| `/privacy` | 🌍 Public | Privacy policy |

## 🧰 Tech Stack

| Area | Tools |
|---|---|
| 💻 **Client** | Next.js (App Router), Tailwind CSS, DaisyUI, Swiper.js, Framer Motion, Lucide icons, react-hot-toast |
| 🔑 **Auth** | BetterAuth, MongoDB adapter, Google OAuth, JWT |
| 🔧 **Server** | Express.js and MongoDB, in a separate repository: `booknook-server` |
| 🖼 **Images** | imgbb |
| ☁ **Hosting** | Vercel |

## 🔄 How It Works

1. 👤 A user registers or signs in, and BetterAuth creates a session in MongoDB.
2. 🎟 For protected actions, the client asks BetterAuth for a **JWT token**.
3. 📡 The client sends the token to the Express API in the `Authorization` header.
4. ✅ The server checks the token against the client's public keys, then does the action.
5. 💾 MongoDB stores books and borrows. Copies change with `$inc` when a book is borrowed or returned.

## 🔧 Environment Variables

Create a `.env.local` file. Never commit it.

| Variable | What it is for |
|---|---|
| `NEXT_PUBLIC_API_URL` | Address of the Express server |
| `MONGODB_URI` | MongoDB connection string used by BetterAuth |
| `BETTER_AUTH_SECRET` | Random secret for BetterAuth |
| `BETTER_AUTH_URL` | Address of this client |
| `NEXT_PUBLIC_IMGBB_KEY` | imgbb API key for book covers |
| `GOOGLE_CLIENT_ID` | Google OAuth client id |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |

## 🚀 Run Locally

```bash
git clone https://github.com/mdimranuddin/booknook-client.git
cd booknook-client
npm install
npm run dev
```

The app opens at `http://localhost:3000`. It also needs the server running. See the [server repository](https://github.com/mdimranuddin/booknook-server).

## 📁 Project Structure

```text
app/              pages and routes (App Router), including api/auth for BetterAuth
components/       Navbar, Footer, BookCard, forms, tables, slider and more
lib/              BetterAuth setup and the helper that sends the JWT
proxy.js          protects the private routes
```

## 🧗 Challenges Solved

- **Two apps, one login.** The session cookie only works in Next.js, so the Express server could not read it. I used a signed JWT and let the server verify it with the client's public keys.
- **Google login blocked by an existing email.** BetterAuth refused to link a Google account to an email that already existed. I enabled account linking for trusted providers.
- **Safe borrowing.** Copies change with `$inc` and a `$gt: 0` filter, so a book can never go below 0 copies.
- **Many settings across two deployments.** Login URLs, Google redirect links and database users had to match on both Vercel projects.

## 🔮 Future Improvements

- Forgot password and email verification
- Search, category filters and pagination on All Books
- Overdue reminders and a borrow history page
- Automated tests for the API routes

## 👤 Author

**Mohammad Imran Uddin** · Full Stack Web Developer

🐙 [GitHub](https://github.com/mdimranuddin) · 💼 [LinkedIn](https://www.linkedin.com/in/mohammadimranuddin) · 🌐 [Portfolio](https://mdimranuddin.vercel.app)

⭐ If you like this project, give the repo a star.
