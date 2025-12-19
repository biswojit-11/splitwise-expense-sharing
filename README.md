# 💰 Splitwise - Expense Sharing Application

A full-stack expense sharing application that allows users to split expenses among friends and track balances. Built with Spring Boot (Backend) and React (Frontend).

![Splitwise Demo](https://img.shields.io/badge/Status-Active-success)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)
![React](https://img.shields.io/badge/React-18-blue)

## 📋 Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [Screenshots](#screenshots)
- [Design Patterns](#design-patterns)
- [Author](#author)

---

## ✨ Features

### Core Functionality
- ✅ **User Management** - Create, view, update, and delete users
- ✅ **Group Management** - Create groups and manage members
- ✅ **Expense Tracking** - Record expenses with multiple split types
  - Equal Split: Divide equally among participants
  - Exact Amount Split: Specify exact amounts for each person
  - Percentage Split: Split based on percentage shares
- ✅ **Balance Calculation** - Automatic calculation of who owes whom
- ✅ **Settlement Recording** - Track payments between users
- ✅ **Group & Personal Expenses** - Support for both group and individual expenses

### Technical Features
- 🔄 RESTful API architecture
- 🎨 Responsive UI design
- 🔐 Data validation and error handling
- 💾 H2 in-memory database
- 🏗️ Strategy Pattern for expense split calculations
- 🔗 Proper JPA entity relationships

---

## 🛠️ Technology Stack

### Backend
- **Framework:** Spring Boot 3.x
- **Language:** Java 17
- **Database:** H2 (In-Memory)
- **ORM:** Hibernate/JPA
- **Build Tool:** Maven
- **Architecture:** MVC Pattern

### Frontend
- **Library:** React 18
- **Build Tool:** Vite
- **HTTP Client:** Axios
- **Styling:** CSS3 (Custom)
- **State Management:** React Hooks

---

## 📁 Project Structure

splitwise-expense-sharing/
│
├── credresolv-backend/ # Spring Boot Backend
│ ├── src/main/java/com/credresolv/
│ │ ├── controller/ # REST Controllers
│ │ ├── entity/ # JPA Entities
│ │ ├── repository/ # JPA Repositories
│ │ ├── service/ # Business Logic
│ │ ├── strategy/ # Split Strategy Pattern
│ │ └── config/ # Configuration
│ ├── src/main/resources/
│ │ └── application.properties
│ └── pom.xml
│
└── credresolv-frontend/ # React Frontend
├── src/
│ ├── components/ # React Components
│ │ ├── User/
│ │ ├── Group/
│ │ ├── Expense/
│ │ ├── Balance/
│ │ └── Layout/
│ ├── pages/ # Page Components
│ ├── services/ # API Services
│ └── App.jsx
├── public/
└── package.json

text

---

## 🚀 Installation & Setup

### Prerequisites
- Java 17 or higher
- Node.js 16+ and npm
- Git

### Backend Setup

Navigate to backend directory
cd credresolv-backend

Build the project
./mvnw clean install

Run the application
./mvnw spring-boot:run

text

Backend will start on [**http://localhost:8080**](http://localhost:8080)

**H2 Console:** http://localhost:8080/h2-console
- JDBC URL: `jdbc:h2:mem:credresolv`
- Username: `sa`
- Password: (leave empty)

### Frontend Setup

Navigate to frontend directory
cd credresolv-frontend

Install dependencies
npm install

Start development server
npm run dev

text

Frontend will start on [**http://localhost:3000**](http://localhost:3000)

---

## 📖 Usage

### 1. Create Users
- Navigate to **Users** tab
- Add users with name and email
- Example: Alice (alice@example.com), Bob (bob@example.com)

### 2. Create Groups
- Go to **Groups** tab
- Create a group (e.g., "Trip to Goa")
- Add members to the group

### 3. Add Expenses
- Navigate to **Expenses** tab
- Fill in expense details:
  - Description
  - Amount
  - Who paid
  - Group (optional)
  - Split type (Equal/Exact/Percentage)
- Select participants

### 4. Check Balances
- Go to **Balances** tab
- Select a user to view their balances
- See who owes them and whom they owe

### 5. Settle Balances
- Navigate to **Settle** tab
- Record a payment between users
- Balances update automatically

---

## 🔌 API Endpoints

### Users
GET /api/users - Get all users
GET /api/users/{id} - Get user by ID
POST /api/users - Create new user
PUT /api/users/{id} - Update user
DELETE /api/users/{id} - Delete user

text

### Groups
GET /api/groups - Get all groups
GET /api/groups/{id} - Get group by ID
POST /api/groups - Create new group
POST /api/groups/{groupId}/members/{userId} - Add member
DELETE /api/groups/{groupId}/members/{userId} - Remove member
DELETE /api/groups/{id} - Delete group

text

### Expenses
GET /api/expenses - Get all expenses
GET /api/expenses/{id} - Get expense by ID
POST /api/expenses - Create new expense
GET /api/expenses/group/{groupId} - Get group expenses
GET /api/expenses/user/{userId} - Get user expenses
DELETE /api/expenses/{id} - Delete expense

text

### Balances
GET /api/balances/user/{userId} - Get user balances
GET /api/balances/group/{groupId}/user/{userId} - Get group balances
POST /api/balances/settle - Settle balance

text

---

## 📸 Screenshots

### Home Page
*Users can manage their profile and view all users in the system*

### Groups Management
*Create groups and add/remove members easily*

### Add Expense
*Support for three split types: Equal, Exact, and Percentage*

### Balance View
*Automatic calculation showing who owes whom*

### Settle Balance
*Record payments and update balances*

---

## 🎨 Design Patterns

### Strategy Pattern
Used for implementing different expense split strategies:
- **EqualSplitStrategy** - Divides amount equally
- **ExactSplitStrategy** - Custom amounts for each person
- **PercentageSplitStrategy** - Percentage-based split

### Factory Pattern
- **SplitStrategyFactory** - Returns appropriate strategy based on split type

### Repository Pattern
- JPA Repositories for data access abstraction

---

## 🧪 Testing

### Sample Test Data

**Users:**
- Alice - alice@example.com
- Bob - bob@example.com
- Charlie - charlie@example.com
- Diana - diana@example.com

**Test Scenarios:**
1. Create a trip group with 4 members
2. Add hotel expense (₹12,000) with equal split
3. Add flight tickets (₹15,000) with exact split
4. Add dinner (₹2,000) with percentage split
5. Check balances for each user
6. Settle partial payments

---

## 🐛 Known Issues

- None currently

---

## 🔮 Future Enhancements

- [ ] User authentication and authorization
- [ ] Email notifications for balance reminders
- [ ] Export balance reports as PDF
- [ ] Mobile responsive design improvements
- [ ] Activity history/timeline
- [ ] Multi-currency support
- [ ] Recurring expenses
- [ ] Dark mode theme

---

## 👨‍💻 Author

**Your Name**
- Email: sahoobiswojit2001@gmail.com
- GitHub: [@yourusername](https://github.com/biswojit-11)
- LinkedIn: [Your Profile](https://www.linkedin.com/in/biswojitsahoo11/)

---

## 📄 License

This project is created for educational purposes as part of a full-stack development assignment.

---

## 🙏 Acknowledgments

- Spring Boot Documentation
- React Documentation
- Design inspiration from Splitwise

---

## 📞 Support

For any queries or issues, please contact: sahoobiswojit2001@gmail.com

---

**⭐ If you found this project helpful, please give it a star!**
