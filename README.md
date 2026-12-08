💰 AI-Powered Loan Assistant & Debt Optimizer

An intelligent financial management platform designed to help users make smarter loan repayment decisions. The application combines AI-powered financial analysis, multi-agent verification, deterministic loan calculations, and interactive visualizations to help users optimize debt repayment strategies and understand their financial position.

🚀 Key Features

1. AI-Powered Debt Optimization

- Generates personalized loan repayment strategies.
- Analyzes outstanding loan amounts and interest rates.
- Provides recommendations to reduce interest burdens.
- Uses Groq AI with the Llama 3.3 70B model.

2. Multi-Agent AI Verification

- Lead Strategist: Generates structured debt repayment recommendations.
- Expert Critic: Reviews AI-generated strategies for mathematical inconsistencies and unreliable information.
- Generates a confidence score to evaluate recommendations.

3. Scam & Risk Detection

- Identifies suspicious or potentially misleading financial scenarios.
- Flags high-risk recommendations.
- Provides a human-advisor handoff when confidence is too low.

4. Loan & EMI Calculations

- Calculates remaining EMIs.
- Estimates principal paid.
- Calculates estimated interest paid.
- Uses deterministic JavaScript calculations rather than relying on AI for exact financial mathematics.

5. Financial Dashboard

- Displays financial information through interactive charts.
- Visualizes CIBIL score trends.
- Provides loan and credit-related insights.
- Supports dark and light themes.

6. Firebase Integration

- Firebase Firestore integration for data persistence.
- Supports user profile and chat-history storage.

7. AI Training Data Pipeline

- Logs verified AI interactions in JSONL format.
- Maintains a dataset for future model experimentation and fine-tuning.

🛠️ Technology Stack

Category| Technologies
Frontend| React.js, Vite
Programming| JavaScript, TypeScript
Styling| CSS
Backend| Node.js, Express.js
AI Integration| Groq API, Llama 3.3 70B
Database| Firebase Firestore
Charts| Recharts
Icons| Lucide React
Markdown| React Markdown

📂 Project Structure

Loan-Assistance/
│
├── loan-assistant-main/
│   ├── api/
│   ├── public/
│   ├── src/
│   ├── server.js
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.ts
│
└── README.md

⚙️ Installation & Setup

Prerequisites

- Node.js and npm
- Git
- Groq API key
- Firebase project credentials

Step 1: Clone the Repository

git clone https://github.com/PriyankaSenapati10/Loan-Assistance-.git

Step 2: Navigate to the Application Folder

cd Loan-Assistance-/loan-assistant-main

Step 3: Install Dependencies

npm install

Step 4: Configure Environment Variables

Create a ".env" file in the application folder.

GROQ_API_KEY=your_groq_api_key
VITE_FIREBASE_API_KEY=your_firebase_api_key

Configure any additional Firebase settings required by your application.

Important: Never upload real API keys, passwords, or private credentials to GitHub.

Step 5: Start the Backend

Open a terminal and run:

node server.js

The Express backend runs on port "3001" according to the project configuration.

Step 6: Start the Frontend

Open another terminal and run:

npm run dev

The Vite development server will provide a local URL, normally:

http://localhost:5173

Open that URL in your browser.

🏗️ Build for Production

To create a production build:

npm run build

To preview the production build:

npm run preview

🔐 Security & Financial Disclaimer

- Keep API keys and credentials in environment variables.
- Validate financial inputs before processing.
- AI-generated recommendations should be independently reviewed.
- Credit-bureau integration and regulatory compliance must be properly implemented and verified before production use.
- This application is intended as a financial assistance and educational tool, not a replacement for professional financial advice.

🎯 Project Objective

The main objective of this project is to combine Artificial Intelligence and financial technology to make loan management easier, improve financial awareness, identify potentially risky recommendations, and help users make informed debt repayment decisions.

👩‍💻 Author

Priyanka Senapati

GitHub: "PriyankaSenapati10" (https://github.com/PriyankaSenapati10)

📜 License

A license has not yet been specified for this repository. Please contact the repository owner for reuse permissions.