<div align="center">

# 🐾 Pet Place

### Modern Pet Care, Veterinary Booking & E-Commerce — in one interactive web app

*"We love pets like you do."*

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-2ea44f?style=for-the-badge&logo=github)](https://upeka200163.github.io/Pet-Place/)
[![CI](https://img.shields.io/github/actions/workflow/status/upeka200163/Pet-Place/ci.yml?branch=main&style=for-the-badge&label=CI&logo=githubactions&logoColor=white)](https://github.com/upeka200163/Pet-Place/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](#-license)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Swiper](https://img.shields.io/badge/Swiper.js-6332F6?style=flat-square&logo=swiper&logoColor=white)
![No Build Step](https://img.shields.io/badge/Build_Step-None-success?style=flat-square)

[**Live Demo**](https://upeka200163.github.io/Pet-Place/) · [**Features**](#-features) · [**Getting Started**](#-getting-started) · [**Project Structure**](#-project-structure) · [**Testing**](#-quality--testing)

</div>

---

## 📖 Overview

**Pet Place** is a responsive, front-end-only web application that brings a veterinary clinic, a pet pharmacy and an online pet store together in a single experience. It is built with **semantic HTML5, CSS3 and vanilla JavaScript (ES6+)**, with no frameworks and no build tools, so it runs by simply opening `index.html`.

The app goes well beyond a typical landing page. It includes a working shopping cart and checkout, a multi-step vet booking wizard, a symptom checker with emergency triage, a simulated video consultation suite, a digital pet passport, a medication tracker, an AI-style chat assistant, and a community lost-and-found board.

> [!NOTE]
> Pet Place is a **client-side demo**. There is no backend or database: products, doctors, orders and consultations are simulated, and user data (cart, wishlist, passport, medications, theme, currency) is stored in the browser's `localStorage`. No real payments or medical advice are involved.

---

## ✨ Features

### 🛍️ E-Commerce Store

| Feature | Details |
| :--- | :--- |
| **Product catalog** | Filter by *All, Food & Treats, Accessories, Health & Care, Toys & Play* |
| **Live search** | Instant filtering by product title and description |
| **Quick View** | Modal preview with rating, stock status and one-click *Add to Cart* |
| **Wishlist** | Heart toggle with persistent favorites |
| **Cart drawer** | Slide-out cart with thumbnails, `+` / `−` quantity controls and item removal |
| **Shipping logic** | Free shipping on orders over **$50**, flat **$5.99** otherwise |
| **Promo codes** | `PET10` applies **10% off** |
| **Multi-currency** | Switch between **USD, EUR, GBP and LKR**, with the choice remembered |
| **Checkout** | Modal checkout with **Card, Cash on Delivery or PayPal** options and a generated order ID (e.g. `ORD-9824-77`) |
| **Order tracking** | Live tracker portal with status timeline, carrier, driver and ETA (try the sample orders `ORD-9824-77` and `ORD-4412-89`) |

### 🩺 Veterinary & Health Tools

| Feature | Details |
| :--- | :--- |
| **Appointment Wizard** | 4-step booking flow: **Service → Pet details → Doctor & time slot → Confirmation** with a generated booking reference (e.g. `PET-2026-8941`) |
| **Symptom Checker & Triage** | Dog and cat symptom database across *digestive, breathing, energy, mobility and toxins*. Each result shows a severity level, guidance, **Do's and Don'ts**, and a suggested clinic service, up to critical emergency alerts |
| **TeleVet Suite** | Simulated 24/7 video consultation: choose a doctor, mic and camera controls, call timer, live captions, in-call chat and a **printable e-prescription** |
| **Digital Pet Passport** | Pet profile and health vault with microchip ID, allergies, vaccination records and due-date status badges. Register new pets and edit existing ones |
| **PetRx Medication Tracker** | Daily medication schedule with dosage and food notes, a progress bar, and the ability to add your own medications |
| **Pet Age & Calorie Calculator** | Uses the veterinary RER formula (`70 × weight^0.75`) with life-stage and activity multipliers to estimate **daily calories**, **human-age equivalent** and **daily water intake** for dogs and cats |

### 💬 Community & Support

| Feature | Details |
| :--- | :--- |
| **🤖 PawBot assistant** | Chat widget with quick-reply chips that recognizes emergencies, appointment requests and order IDs. Typing *"Where is my order ORD-9824-77?"* hands the ID straight to the order tracker |
| **🚨 PawAlert Lost & Found** | Community bulletin with *Lost / Found* tabs, search, a report form and a **printable flyer** generator |
| **⭐ Testimonials** | Responsive Swiper.js carousel with touch swipe and autoplay |
| **❓ FAQ** | Animated accordion covering clinic procedures and policies |
| **📬 Newsletter** | Subscription form that rewards new members with a promo code |

### 🎨 Experience & Accessibility

- **Welcome gateway**: a dedicated landing page with a smooth transition into the main app
- **Dark / Light mode**: instant switching, persisted across visits, built on CSS variables
- **Toast notifications**: non-intrusive feedback for cart, promo, booking and theme actions
- **24/7 emergency bar**: top announcement bar with a tap-to-call number and dismiss persistence
- **Floating quick actions**: call button and smooth back-to-top
- **Scroll animations**: ScrollReveal entrance effects and active-section scroll-spy navigation
- **Keyboard friendly**: `Esc` closes the cart, modals and chat; the mobile menu syncs scroll lock and backdrop
- **Fully responsive**: designed for phones, tablets and desktops

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| Markup | **HTML5** | Semantic structure, accessible forms and modal dialogs |
| Styling | **CSS3** | Design tokens via CSS variables, glassmorphism, flex/grid layouts, dark theme |
| Logic | **Vanilla JavaScript (ES6+)** | State management for cart, wishlist, theme, currency, wizards, chatbot and more |
| Icons | [Remix Icon](https://remixicon.com/) | Lightweight vector icon set |
| Carousel | [Swiper.js](https://swiperjs.com/) | Touch-friendly testimonial slider |
| Animation | [ScrollReveal](https://scrollrevealjs.org/) | Scroll-triggered entrance animations |
| Persistence | **Web Storage API** | `localStorage` with safe JSON read/write helpers |
| CI | **GitHub Actions** | Automatic JavaScript syntax check on every push and PR |

---

## 🚀 Getting Started

### Prerequisites

Any modern browser (Chrome, Edge, Firefox, Safari or Brave). An internet connection is needed for the CDN-hosted libraries (Remix Icon, Swiper, ScrollReveal).

### Run locally

```bash
# 1. Clone the repository
git clone https://github.com/upeka200163/Pet-Place.git
cd Pet-Place

# 2. Option A: just open index.html in your browser

# 2. Option B: serve it locally
python -m http.server 8000
# or
npx serve .
```

Then visit **http://localhost:8000**.

### Try these in the demo

| Try this | Where |
| :--- | :--- |
| Apply promo code `PET10` | Cart drawer |
| Track order `ORD-9824-77` | *Track Order* in the navbar |
| Ask *"Where is my order ORD-9824-77?"* | PawBot chat |
| Switch currency to LKR | Currency selector in the navbar |
| Run a triage for a dog that swallowed a foreign object | Symptom Checker |

---

## 📂 Project Structure

```text
Pet-Place/
│
├── .github/
│   └── workflows/
│       └── ci.yml            # GitHub Actions: node --check main.js
│
├── assets/                   # Images, icons and backgrounds
│   ├── about-*.jpg|png
│   ├── product-*.jpg
│   ├── client-*.jpg
│   ├── service-*.png
│   └── intro-*, header*, footer*, instagram-*, landing-dog …
│
├── index.html                # Single-page app: landing gateway, sections and modals
├── styles.css                # Design system, CSS variables, dark/light themes, responsive rules
├── main.js                   # All application logic, organized into numbered modules
├── QA_CHECKLIST.md           # Manual QA test cases
└── README.md
```

### `main.js` module map

| # | Module | # | Module |
| :-: | :--- | :-: | :--- |
| 0 | Safe `localStorage` helpers | 12 | Newsletter form |
| 1 | Toast notifications | 13 | Swiper carousel |
| 2 | Dark / Light theme | 14 | ScrollReveal animations |
| 3 | Announcement bar | 15 | Symptom checker & triage engine |
| 4 | Navigation & scroll-spy | 16 | Order tracking portal |
| — | Multi-currency engine | 17 | Welcome landing gateway |
| 5 | Cart & wishlist | 18 | PawBot chat assistant |
| 6 | Store filter & search | 19 | TeleVet consultation suite |
| 7 | Quick View modal | 20 | Digital Pet Passport |
| 8 | Booking wizard | 21 | PetRx medication tracker |
| 9 | Health & calorie calculator | 22 | PawAlert Lost & Found |
| 10 | FAQ accordion | 23 | Footer & legal link handlers |
| 11 | Checkout & order processing | | |

---

## 🧪 Quality & Testing

- **Continuous Integration**: every push and pull request to `main` runs `node --check main.js` via GitHub Actions.
- **Manual QA**: [`QA_CHECKLIST.md`](QA_CHECKLIST.md) covers the critical paths:
  - Corrupted `localStorage` recovery (the app falls back to safe defaults instead of crashing)
  - Data persistence across reloads
  - **XSS protection**: user input in PawBot and Lost & Found is escaped before rendering
  - `Esc` key closing for every modal and drawer
  - Mobile navigation drawer behavior
  - Booking form validation (no past dates, valid email, valid phone length)
  - PawBot order-ID extraction into the tracker

---

## 🗺️ Roadmap

- [ ] Real backend and database (Node.js / Express) for products, orders and bookings
- [ ] User accounts and authentication
- [ ] Real payment gateway integration
- [ ] Real-time video for TeleVet
- [ ] Multi-language support (including Sinhala and Tamil)
- [ ] Automated tests (unit and end-to-end)

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "feat: add amazing feature"`
4. Push the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

Please run `node --check main.js` and walk through the [QA checklist](QA_CHECKLIST.md) before submitting.

---

## 📄 License

Distributed under the **MIT License**. See the `LICENSE` file for details.

---

## 👤 Author

**Upeka Mahanama**
Software Engineering undergraduate, NSBM Green University · Sri Lanka

[![GitHub](https://img.shields.io/badge/GitHub-upeka200163-181717?style=flat-square&logo=github)](https://github.com/upeka200163)

<div align="center">

⭐ If you like this project, consider giving it a star!

*Made with ❤️ for pets and the people who love them.*

</div>
