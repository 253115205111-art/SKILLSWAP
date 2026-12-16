# SkillSwap

**Teach what you know. Learn what you don't.**

SkillSwap is a peer-to-peer learning platform where college students exchange skills instead of paying for courses. A student who knows Java can swap sessions with a student who knows Guitar.

This project was built as a college project (Object Oriented Programming / Data Structures course, IT Department, Meenakshi Sundararajan Engineering College).

## Features

- **Accounts:** sign up and log in with a college email and password.
- **Discover:** browse students, search by name or skill, and filter by category and skill level.
- **Smart matches:** students are ranked by mutual exchange. A match scores 50% for each side where one person offers what the other wants.
- **Swap requests:** pick the skill you will teach, the skill you want to learn, and a date and time. Partners can accept or decline incoming requests.
- **Sessions and ratings:** mark a swap as complete and rate your partner from 1 to 5 stars. Average ratings are shown on profiles.
- **Messaging:** chat with swap partners in a conversation list with unread counts. Each swap has its own chat thread.
- **Profile:** add or remove skills you offer and want, edit your details, and earn badges as you complete swaps.
- **Notifications:** a bell icon shows requests, acceptances, ratings and new messages.
- **Dark mode** and a responsive layout for phones, tablets and desktops.

## Demo

The app is a single HTML file, so you can run it without installing anything.

- Live demo: https://claude.ai/artifact/L3qU2nsDbGvabHPJBkaJ1u
- Or open `SkillSwap_v2.html` in any modern browser.

### Demo accounts

| Email | Password | Notes |
|---|---|---|
| arun@college.edu | demo | Has sample swaps and messages |
| priya@college.edu | demo | Sample student profile |

Any other student in the sample data also uses the password `demo`. You can also sign up with a new account.

## Getting Started

1. Clone or download this repository.
2. Open `SkillSwap_v2.html` in Chrome, Edge, Firefox or Safari.
3. Log in with a demo account, or sign up.

No build step, server, or package installation is needed.

## Project Structure

```
SkillSwap/
├── SkillSwap_v2.html   # The complete app (HTML, CSS and JavaScript in one file)
├── SkillSwap.html      # First static version (home, discover, matches, about)
└── README.md
```

## Tech Stack

- HTML5
- CSS3 (custom properties for theming, responsive grid layout)
- Vanilla JavaScript (no frameworks or libraries)
- Browser `localStorage` for saving data between visits

## How Data Is Stored

All data is saved in the browser's `localStorage` under the key `skillswap-v2`. This includes users, swaps, messages and notifications. Clearing the browser data resets the app to the sample data.

## Limitations

This project is a front-end prototype for demonstration.

- **No server or database.** Data lives only in one browser. Two people cannot chat with each other across different computers.
- **Replies are simulated.** Sample students reply and accept requests automatically.
- **Passwords are not secure.** They are stored in plain text in the browser. Do not use a real password you use elsewhere.
- **No email verification** or real college-email check.

## Possible Future Work

- Back-end server (Node.js or Python) with a database such as MySQL, PostgreSQL or Firebase
- Real-time chat with WebSockets
- Password hashing and proper authentication
- Calendar integration and video session links
- Push notifications and email reminders
- Recommendation engine for better matches

## License

Add a license of your choice (for example, MIT) or remove this section.

## Acknowledgements

Thanks to the faculty guide and project coordinator for their support.
