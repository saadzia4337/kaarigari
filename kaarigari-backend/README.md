# Kaarigari Backend

Node.js and MongoDB backend API for Kaarigari application.

## Setup Instructions

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Create environment file**
   ```bash
   cp .env.example .env
   ```

3. **Configure environment variables**
   Update `.env` file with your actual values:
   - `PORT`: Server port (default: 5000)
   - `MONGO_URI`: Your MongoDB connection string
   - `JWT_SECRET`: Your JWT secret key

4. **Start the server**
   ```bash
   # Development mode
   npm run dev
   
   # Production mode
   npm start
   ```

## API Endpoints

- `GET /` - API health check
- `POST /api/auth/signup` - User registration
- `POST /api/auth/login` - User login

## Project Structure

```
kaarigari-backend/
├── controllers/
│   └── authController.js
├── middleware/
│   └── uploadMiddleware.js
├── models/
│   └── User.js
├── routes/
│   └── auth.js
├── .env
├── .env.example
├── package.json
├── server.js
└── README.md
```
