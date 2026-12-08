# LedgerWise 💳

**A Smarter Way to Manage Your Money.**

LedgerWise is a full-stack digital wallet platform designed to simplify personal finance management. It combines a secure financial backend, a modern web application, and a cross-platform mobile app to provide users with a seamless way to manage their wallets, track transactions, and interact with their finances.

Built with **ASP.NET Core, Next.js, and React Native**, LedgerWise focuses on secure financial operations, scalable architecture, and an intuitive user experience, with AI-powered financial assistance as an evolving part of the platform.

---

## ✨ Features

### 🔐 Authentication & Security
- Secure user registration and login.
- JWT-based authentication and authorization.
- Password hashing using BCrypt.
- Protected API endpoints.

### 💰 Digital Wallet
- Personal wallet and balance management.
- Deposit and withdrawal operations.
- Peer-to-peer money transfers.
- Real-time balance updates.
- Transaction history and tracking.

### 📊 Financial Management
- Transaction categorization.
- Financial activity tracking.
- Organized wallet operations.
- Clear overview of financial activity.

### 📱 Mobile Application
- Cross-platform application built with React Native and Expo.
- Mobile-friendly wallet experience.
- QR code generation and scanning.
- QR-based payment validation.
- Marketplace interface.

### 🤖 AI Financial Assistant
AI-powered financial capabilities are being developed to make LedgerWise more intelligent, including:
- Conversational financial assistance.
- Personalized spending insights.
- Transaction analysis.
- Savings recommendations.
- Unusual transaction detection.

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Backend | C#, ASP.NET Core |
| Web Frontend | Next.js, TypeScript |
| Mobile | React Native, Expo, TypeScript |
| Database | PostgreSQL |
| ORM | Entity Framework Core |
| Authentication | JWT, BCrypt |
| API Communication | REST API, Axios |
| Mobile State & Data | TanStack Query |
| Mobile Navigation | Expo Router |
| Mobile Storage | Expo SecureStore |
| Styling | NativeWind |
| AI Services | Python, FastAPI, LangGraph, Gemini (planned/in development) |

---

## 🏗️ Architecture

LedgerWise follows a multi-client architecture where web and mobile applications communicate with a centralized backend through REST APIs.

```text
                 LEDGERWISE
                     |
          +----------+----------+
          |                     |
      Web Client           Mobile Client
       Next.js             React Native
          |                     |
          +----------+----------+
                     |
                REST API
                     |
               ASP.NET Core
                     |
          +----------+----------+
          |                     |
      PostgreSQL          AI Service
     Entity Framework     (In Development)
                              |
                         FastAPI
                         LangGraph
                         Gemini
```

---

## 📂 Project Structure

```text
LedgerWise/
│
├── LedgerWise.Api/
│   ├── Controllers/
│   ├── Models/
│   ├── Data/
│   ├── Services/
│   └── ...
│
├── LedgerWise.Client/
│   └── Web Application
│
├── LedgerWise.Mobile/
│   ├── app/
│   ├── components/
│   ├── services/
│   └── ...
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- .NET SDK
- Node.js and npm
- PostgreSQL
- Expo Go or Android Emulator (for mobile development)

### 1. Clone the Repository

```bash
git clone https://github.com/RalphKahkedjian/LedgerWise.git

cd LedgerWise
```

### 2. Run the Backend

```bash
cd LedgerWise.Api

dotnet restore
dotnet build
dotnet run
```

Configure your PostgreSQL connection string and JWT settings in your application configuration before running the API.

Swagger documentation may be available at:

```text
https://localhost:<port>/swagger
```

### 3. Run the Web Application

```bash
cd LedgerWise.Client

npm install
npm run dev
```

### 4. Run the Mobile Application

```bash
cd LedgerWise.Mobile

npm install
npx expo start
```

Follow the Expo CLI instructions to launch the application on an emulator or physical device.

---

## 🔒 Security

Security is a core consideration throughout LedgerWise:

- JWT-based authentication.
- BCrypt password hashing.
- Protected wallet operations.
- Authenticated API requests.
- Secure mobile token storage.

---

## 🎯 Project Vision

LedgerWise aims to bring traditional digital wallet functionality together with modern mobile development and AI-driven financial intelligence.

The long-term vision is to evolve beyond basic wallet operations into a smarter financial platform that helps users understand their spending habits, make informed financial decisions, and manage their money more effectively.

---

## 👨‍💻 Author

**Ralph Kahkedjian**

Software Engineer | Full-Stack Development | AI Engineering

- GitHub: [@RalphKahkedjian](https://github.com/RalphKahkedjian)

---

*LedgerWise — Your Money. Your Insights. Your Control.*
