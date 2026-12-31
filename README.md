# Myself Website

## About

Myself is a personal lifestyle management website designed to help users organise and manage their daily activities more efficiently.

It provides a convenient place to create notes, manage daily to-do lists, track tasks and organise everyday activities, helping users stay productive and keep their lives organised.

## Main Features

- User need to insert email and password to login.
- If active, user need to insert OTP password to pass the second verification.
- User can add, update, delete and track the daily/spesific to-do list.
- User can view the to-do list which is checked out from the user previously.
- User can add, update, and delete the important/not-important notes.
- User can add new friends with another user and they can share their notes each other.
- In settings, users can update their account password, modify the second verification setting and delete their account permanently.

## Technologies Used

- Frontend: React.js, Tailwind CSS, HTML5, CSS3, JavaScript.
- Backend: Node.js, JavaScirpt.
- Database: Prisma, MySQL, SQL.
- Framework: Next.js.

## Project Structure

```bash
├── lib/                  # Shared libraries and utilities
├── prisma/               # Database schema and configuration
├── public/               # Static assets
├── src/
│   └── app/              # Application pages and routing
├── .gitignore
├── eslint.config.mjs
├── jsconfig.json
├── next.config.mjs
├── package-lock.json
├── package.json
├── postcss.config.mjs
└── README.md
```

## How to Run Locally

1.Clone the Repository

```bash
git clone https://github.com/NicholasTan2001/myself.git
cd myself
```

2.Install Dependencies

```bash
npm install
```

3.Configure Environment Variables

Create a .env file in the root directory and configure the required database connection and application environment variables.

4.Start the Development Server

```bash
npm run dev
```

## Author

Nicholas Tan Kae Jer 

