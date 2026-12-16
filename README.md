
<div align="center">

# ✦ A Sky of Promises ✦

### One promise. One star. Forever.

*An interactive digital universe where promises, wishes,
and memories become shining stars.*

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PayPal](https://img.shields.io/badge/PayPal-003087?style=for-the-badge&logo=paypal&logoColor=white)

---

**Every star tells a story. What will yours be?**

</div>

## 🌌 About the Project

**A Sky of Promises** is an interactive digital galaxy
where people can create, personalize, and dedicate
virtual stars to someone special.

Each star represents a promise, a wish, a memory,
or a meaningful moment that deserves to shine.

For just **$1 USD**, users can light up their own
virtual star and become part of a shared digital universe.

More than a website, it is a space for human connection,
hope, love, and meaningful memories.

## ✨ Features

- 🌟 **Interactive Galaxy** — Explore a beautiful animated universe.
- 🎨 **Star Customization** — Personalize colors, points, speed, and orbital rings.
- 💌 **Personal Dedications** — Write meaningful promises for someone special.
- 📅 **Reminder Dates** — Associate a special date with your promise.
- 💳 **PayPal Checkout** — Integrated server-side payment processing.
- 🔐 **Payment Verification** — Stars are registered after successful payment verification.
- ☁️ **Cloud Persistence** — Purchased stars are stored in Supabase.
- 🔍 **Star Search** — Discover stars by number, name, or promise.
- 🌙 **Night Mode Experience** — Enjoy a peaceful celestial animation.
- 🌍 **Multilingual Interface** — English, Spanish, and Portuguese interface controls.
- 🔗 **Shareable Stars** — Share individual stars through dedicated links.
- 📱 **Responsive Design** — Designed for desktop and mobile devices.

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Application structure |
| CSS3 | Styling and responsive design |
| JavaScript | Application logic and interactions |
| Canvas API | Galaxy rendering and animations |
| Supabase | Backend infrastructure |
| PostgreSQL | Persistent star storage |
| Edge Functions | Server-side payment processing |
| PayPal REST API | Payment creation and verification |
| GitHub | Source code and version control |

## 🪐 System Architecture

```mermaid
flowchart TD
    A["🌍 User / Browser"]
    B["✨ Interactive Galaxy"]
    C["⚡ Supabase Edge Functions"]
    D["💳 PayPal REST API"]
    E["🗄️ PostgreSQL Database"]

    A --> B
    B --> C
    C <--> D
    C --> E
    E --> B

    style A fill:#172554,color:#ffffff,stroke:#60a5fa
    style B fill:#312e81,color:#ffffff,stroke:#a78bfa
    style C fill:#064e3b,color:#ffffff,stroke:#34d399
    style D fill:#003087,color:#ffffff,stroke:#60a5fa
    style E fill:#1e293b,color:#ffffff,stroke:#94a3b8
```

## 💫 How It Works

1. Explore the digital galaxy.
2. Design and personalize your virtual star.
3. Write a promise or dedication.
4. Complete the $1 USD PayPal payment.
5. The backend verifies the transaction.
6. Your star is registered in the database.
7. Your promise becomes part of the shared universe.

## ⚡ Backend API

| Function | Method | Description |
|----------|--------|-------------|
| `paypal-create-order` | POST | Creates a PayPal payment order |
| `paypal-capture-order` | POST | Verifies payment and registers a star |
| `stars` | SELECT | Retrieves published stars from Supabase |

## 🗄️ Database

The project uses PostgreSQL through Supabase.

### `stars`

Stores published stars, personal dedications,
visual properties, reminder dates, and payment references.

### `paypal_orders`

Stores payment orders, pending star data,
transaction status, and capture references.

Public visitors can read published stars.
Sensitive payment operations are handled by the backend.

## 🚀 Getting Started

### Clone the repository

```bash
git clone https://github.com/DevArge/a-sky-of-promises.git
cd a-sky-of-promises
```

### Configure Supabase

Create a Supabase project, apply the database migration,
and deploy the required Edge Functions.

Configure your public credentials in the frontend:

```javascript
const SUPABASE_URL = "YOUR_SUPABASE_URL";
const SUPABASE_ANON_KEY = "YOUR_PUBLIC_KEY";
```

### Configure PayPal

Add the following secrets to your Supabase project:

| Environment Variable | Description |
|----------------------|-------------|
| `PAYPAL_CLIENT_ID` | PayPal application Client ID |
| `PAYPAL_CLIENT_SECRET` | Private PayPal application secret |
| `PAYPAL_ENVIRONMENT` | `sandbox` or `live` |

Use Sandbox for development and testing.
Enable Live mode only after verifying the complete payment flow.

### Run the Application

Serve the `index.html` file using a local HTTP server
or deploy it to a static web hosting provider.

No frontend build process is required.

## 🔒 Security

Security is an important part of the project.

- Server-side payment verification.
- Row Level Security (RLS).
- Protected payment order records.
- Backend-only database write operations.
- Duplicate transaction protection.
- Private credentials stored as server-side secrets.

Never expose PayPal Client Secrets, Supabase Service Role
Keys, or database passwords in the frontend or repository.

## 🗺️ Roadmap

- [x] Interactive digital galaxy
- [x] Virtual star customization
- [x] Supabase database integration
- [x] PayPal payment integration
- [x] Server-side payment verification
- [x] Shared star storage
- [ ] PayPal webhook integration
- [ ] Global likes and reactions
- [ ] Automated reminder notifications
- [ ] Digital star certificates
- [ ] Administrative dashboard
- [ ] Advanced content moderation
- [ ] Galaxy themes and special events

## 🤝 Contributing

Ideas, suggestions, and improvements are welcome.

Feel free to open an issue or submit a pull request
to help improve the project.

## 👨‍💻 Author

**DevArge**

[![GitHub](https://img.shields.io/badge/GitHub-DevArge-181717?style=for-the-badge&logo=github)](https://github.com/DevArge)

---

<div align="center">

## ✨ The universe is waiting for your promise.

*Some promises deserve more than words.
They deserve a place among the stars.*

**Made with passion, imagination, and a little stardust.**

⭐ If you like this project, consider giving it a star!

**© 2026 A Sky of Promises**

</div>
