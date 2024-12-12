# Prerequisites
* Node.js: v20.17.0 or higher
* MongoDB: Cloud-hosted instance

# Installation
1. Clone the Repository:
```
git clone https://github.com/KyryloKozlovskyi/MERN-Task-Tracker.git
```
2. Navigate to the project directory:
```
cd MERN-Task-Tracker
```
3. Install Dependencies:
```
npm install
```
4. Configure Environment Variables:
* Create a .env file in the project root and Replace "Your MongoDB Connection String" with your database connection URI.
```
MONGO_URL="Your MongoDB Connection String"
SERVER_PORT=4000
```

5. Start the backend server:
```
cd backend
nodemon server.js
```
6. Start the frontend:
```
npm start
```

7. Access the App: 
* Open your browser and navigate to http://localhost:3000.
