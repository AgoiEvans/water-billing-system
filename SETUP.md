# Water Billing System - Setup Guide

## Quick Start with Docker

The easiest way to get started is using Docker Compose:

```bash
docker-compose up --build
```

This will start:
- PostgreSQL database on port 5432
- Flask API on port 5000
- React frontend on port 3000

Access the application at: http://localhost:3000

## Manual Setup

### Backend Setup

1. **Create Python virtual environment:**
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. **Install dependencies:**
```bash
pip install -r requirements.txt
```

3. **Create .env file:**
```bash
cp .env.example .env
```

4. **Initialize database:**
```bash
flask db upgrade
```

5. **Run the Flask app:**
```bash
flask run
```

The API will be available at: http://localhost:5000

### Frontend Setup

1. **Install dependencies:**
```bash
cd frontend
npm install
```

2. **Create .env file (optional):**
```
REACT_APP_API_URL=http://localhost:5000/api
```

3. **Start the development server:**
```bash
npm start
```

The application will be available at: http://localhost:3000

## First Steps

1. **Create an Admin Account:**
   - Register with role: admin
   - Use this account to manage the system

2. **Create Customer Accounts:**
   - Register with role: customer
   - Or admin can create customer records

3. **Set Up Meters:**
   - Admin adds meters for customers
   - Record meter readings over time

4. **Generate Bills:**
   - Admin creates bills based on meter readings
   - System calculates consumption and amounts

5. **Track Payments:**
   - Customers can record payments
   - Admin can track all transactions

## Default Configuration

- Database: PostgreSQL (or SQLite for development)
- JWT Token Expiry: 1 hour
- Admin users: Can manage all system data
- Customer users: Can only view their own data

## Troubleshooting

### Database Connection Error
- Ensure PostgreSQL is running
- Check DATABASE_URL in .env file
- Verify database credentials

### CORS Issues
- Make sure backend is running
- Check REACT_APP_API_URL in frontend
- Backend has CORS enabled for all origins

### Port Already in Use
- Change ports in docker-compose.yml or when running Flask/npm
- Kill existing processes on those ports

## Production Deployment

For production:
1. Set strong JWT_SECRET_KEY
2. Use PostgreSQL (not SQLite)
3. Enable HTTPS
4. Set appropriate CORS origins
5. Use environment-specific .env files
6. Implement proper logging
7. Set up database backups
