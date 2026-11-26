\# Crypto Currency Tracker



A full-stack cryptocurrency tracking application built using the MERN stack. It allows users to explore cryptocurrency markets, monitor price movements, visualize historical trends, and manage their personal watchlists and portfolios.



\## Features



\- \*\*Live Cryptocurrency Data:\*\* Fetch cryptocurrency market information using the CoinGecko API.

\- \*\*Interactive Price Charts:\*\* Visualize cryptocurrency price trends using Recharts.

\- \*\*Search Coins:\*\* Search and explore different cryptocurrencies.

\- \*\*User Authentication:\*\* Secure registration and login using JWT authentication and password hashing.

\- \*\*Watchlist Management:\*\* Save and track your favourite cryptocurrencies.

\- \*\*Portfolio Management:\*\* Maintain a personal cryptocurrency portfolio and monitor performance.

\- \*\*Protected Routes:\*\* Restrict personal watchlist and portfolio operations to authenticated users.

\- \*\*Responsive Interface:\*\* React-based user interface styled with Tailwind CSS.



\## Tech Stack



\### Frontend

\- React.js

\- Vite

\- Tailwind CSS

\- React Router

\- Axios

\- Recharts



\### Backend

\- Node.js

\- Express.js

\- MongoDB

\- Mongoose

\- JWT Authentication

\- Bcrypt.js



\### API

\- CoinGecko Cryptocurrency API



\## Project Structure



```text

crypto-currency-tracker/

├── client/

│   ├── src/

│   │   ├── components/

│   │   ├── context/

│   │   ├── hooks/

│   │   ├── pages/

│   │   └── utils/

│   └── package.json

│

├── server/

│   ├── config/

│   ├── middleware/

│   ├── models/

│   ├── routes/

│   ├── index.js

│   └── package.json

│

├── .gitignore

├── package.json

└── README.md

```



\## Installation and Setup



\### 1. Clone the repository



```bash

git clone https://github.com/Harini0306/crypto-currency-tracker.git

cd crypto-currency-tracker

```



\### 2. Install dependencies



```bash

npm install

cd client \&\& npm install

cd ../server \&\& npm install

```



\### 3. Configure environment variables



Create a `.env` file inside the server directory.



```env

PORT=5000

MONGO\_URI=your\_mongodb\_connection\_string

JWT\_SECRET=your\_jwt\_secret

```



Use the actual variable names expected by the backend configuration.



\### 4. Start the application



From the root directory:



```bash

npm run dev

```



The frontend and backend will start together.



\## Learning Outcomes



\- Full-stack application development using the MERN stack.

\- REST API integration and development.

\- Authentication and authorization using JWT.

\- MongoDB database modelling and management.

\- Building interactive data visualizations.

\- Managing frontend and backend communication.



\## Author



\*\*Harini Bethapuri\*\*



GitHub: \[Harini0306](https://github.com/Harini0306)



\---



\*Developed as a full-stack web development project.\*

