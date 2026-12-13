<div align="center">

# LedgerWise

**A smarter way to manage your money.**

A full-stack digital wallet platform: a secure ASP.NET Core API, a Next.js web app, and a React Native mobile app, with an AI financial assistant in development.

![.NET](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

</div>

---

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/login.png" width="240" alt="Sign in screen"/><br/><b>Sign in</b></td>
    <td align="center"><img src="docs/screenshots/home.png" width="240" alt="Wallet home screen"/><br/><b>Wallet home</b></td>
    <td align="center"><img src="docs/screenshots/history.png" width="240" alt="Transaction history screen"/><br/><b>Transaction history</b></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/pay.png" width="240" alt="QR pay and receive screen"/><br/><b>QR pay & receive</b></td>
    <td align="center"><img src="docs/screenshots/transfers.png" width="240" alt="Incoming transfer requests"/><br/><b>Transfer requests</b></td>
    <td align="center"><img src="docs/screenshots/marketplace.png" width="240" alt="Home screen with marketplace"/><br/><b>Marketplace</b></td>
  </tr>
</table>

---

## Features

### Authentication & Security
- Secure registration and sign-in
- JWT-based authentication and authorization
- BCrypt password hashing
- Protected API endpoints; tokens stored with Expo SecureStore on mobile

### Digital Wallet
- Personal USD wallet with live balance
- Deposits and withdrawals
- Peer-to-peer transfers with **incoming / sent requests** that the recipient can **accept or reject**
- Notifications for pending transfer requests

### Transaction History
- Full activity feed grouped by month
- Filters for **Deposits**, **Withdrawals** and **Transfers**
- Money in / money out summary at a glance

### Mobile App
- Cross-platform (iOS & Android) with React Native and Expo
- **Scan to pay** with the camera, plus a personal **payment QR code** to receive money
- QR-based payment validation
- In-app marketplace

### AI Financial Assistant *(in development)*
- Conversational financial assistance
- Personalized spending insights and transaction analysis
- Savings recommendations
- Unusual transaction detection

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | C#, ASP.NET Core, Entity Framework Core |
| **Database** | PostgreSQL |
| **Web** | Next.js, TypeScript |
| **Mobile** | React Native, Expo, Expo Router, TypeScript |
| **Mobile data & state** | TanStack Query, Axios |
| **Mobile storage** | Expo SecureStore |
| **Styling** | NativeWind |
| **Auth** | JWT, BCrypt |
| **AI services** *(planned)* | Python, FastAPI, LangGraph, Gemini |

---

## Architecture

The web and mobile clients talk to one central ASP.NET Core API over REST. The AI service will sit behind the same API.

```text
        ┌──────────────┐        ┌──────────────────┐
        │  Web Client  │        │  Mobile Client   │
        │   Next.js    │        │ React Native/Expo│
        └──────┬───────┘        └────────┬─────────┘
               │        REST + JWT       │
               └───────────┬─────────────┘
                           ▼
                 ┌───────────────────┐
                 │  ASP.NET Core API │
                 └─────────┬─────────┘
               ┌───────────┴────────────┐
               ▼                        ▼
      ┌─────────────────┐     ┌────────────────────┐
      │   PostgreSQL    │     │    AI Service      │
      │ (EF Core)       │     │ FastAPI · LangGraph│
      └─────────────────┘     │ Gemini  (planned)  │
                              └────────────────────┘
```

---

## Project Structure

```text
LedgerWise/
├── LedgerWise.Api/          # ASP.NET Core REST API
│   ├── Controllers/
│   ├── Models/
│   ├── Data/                # EF Core DbContext
│   └── Services/
├── LedgerWise.Client/       # Next.js web app
├── LedgerWise.Mobile/       # React Native + Expo app
│   ├── app/                 # Expo Router screens
│   ├── components/
│   └── services/            # API calls
├── docs/screenshots/
└── README.md
```

---

## Getting Started

### Prerequisites

- [.NET SDK](https://dotnet.microsoft.com/download)
- [Node.js](https://nodejs.org/) and npm
- [PostgreSQL](https://www.postgresql.org/download/)
- [Expo Go](https://expo.dev/go) on your phone, or an Android/iOS emulator

### Clone the repository

```bash
git clone https://github.com/RalphKahkedjian/LedgerWise.git
cd LedgerWise
```

### Configure and run the API

Set your PostgreSQL connection string and JWT settings in `LedgerWise.Api/appsettings.json` (or with user secrets), for example:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=ledgerwise;Username=postgres;Password=yourpassword"
  },
  "Jwt": {
    "Key": "a-long-random-secret-key",
    "Issuer": "LedgerWise",
    "Audience": "LedgerWise"
  }
}
```

Then apply migrations and start the API:

```bash
cd LedgerWise.Api
dotnet restore
dotnet ef database update
dotnet run
```

Swagger UI is available at `https://localhost:<port>/swagger` in development.

### Run the web app

```bash
cd LedgerWise.Client
npm install
npm run dev
```

### Run the mobile app

```bash
cd LedgerWise.Mobile
npm install
npx expo start
```

Scan the QR code with Expo Go, or press `a` / `i` to open an Android or iOS emulator.

> **Tip:** On a physical device, point the app's API base URL at your computer's local IP address (e.g. `http://192.168.1.10:<port>`), not `localhost`.

---

## Security

- JWT authentication on every protected endpoint
- Passwords hashed with BCrypt, never stored in plain text
- Wallet operations scoped to the authenticated user
- Tokens kept in encrypted storage on the device (Expo SecureStore)

---

## Roadmap

- [x] Authentication (JWT + BCrypt)
- [x] Wallet, deposits and withdrawals
- [x] Peer-to-peer transfers with accept / reject
- [x] Transaction history with filters
- [x] QR pay & receive
- [x] Marketplace UI
- [ ] AI financial assistant (FastAPI, LangGraph, Gemini)
- [ ] Spending insights and savings recommendations
- [ ] Unusual transaction detection

---

## Vision

LedgerWise brings classic digital-wallet features together with modern mobile development and AI-driven insight. The goal is to grow beyond basic wallet operations into a platform that helps people understand their spending, make better decisions, and stay in control of their money.

---

## Author

**Ralph Kahkedjian** · Software Engineer · Full-Stack & AI Engineering

[![GitHub](https://img.shields.io/badge/GitHub-RalphKahkedjian-181717?style=flat&logo=github)](https://github.com/RalphKahkedjian)

---

<div align="center">

**LedgerWise** · Your money. Your insights. Your control.

</div>
