# Frontend-Backend Connection Setup

## Overview
Your frontend and backend are now connected! The frontend will fetch Truth/Dare challenges from the backend API and save player responses.

## What Was Changed

### Frontend Changes (No UI Changes)
1. **TruthDareModal.jsx**: 
   - Now fetches challenges from backend API (`/challenge/{type}`)
   - Saves player responses to backend (`/challenge/response`)
   - Includes fallback to local challenges if backend is unavailable
   - Fixed duplicate modal rendering issue

2. **Minesweeper.jsx**:
   - Removed duplicate TruthDareModal rendering
   - Already had backend integration for game logic

### Backend Changes
1. **CorsConfig.java**: Added CORS configuration to allow frontend (localhost:3000) to communicate with backend (localhost:8080)

## Prerequisites
- Java 17+ installed
- Maven installed
- Node.js and npm installed
- PostgreSQL running on localhost:5432 with database `minesweeperdb`

## How to Run

### 1. Start Backend
```bash
# Option 1: Use the batch file
start-backend.bat

# Option 2: Manual command
cd "demo (2)\demo\demo"
mvn spring-boot:run
```

### 2. Start Frontend
```bash
# Option 1: Use the batch file
start-frontend.bat

# Option 2: Manual command
cd project_apc
npm start
```

## API Endpoints Used

### Backend Endpoints
- `GET /challenge/{type}` - Fetch random truth or dare challenge
- `POST /challenge/response` - Save player response
- `POST /game/start` - Start new minesweeper game
- `GET /game/board` - Get current game board
- `POST /game/reveal` - Reveal a cell
- `POST /game/hitMine` - Register mine hit
- `POST /game/openSafeCell` - Register safe cell opened
- `POST /game/winGame` - Register game win

### Frontend Integration
- Minesweeper game logic connects to backend for board state
- Truth/Dare challenges are fetched from backend database
- Player responses are saved to backend database
- Fallback mechanisms ensure app works even if backend is down

## Database
The backend uses PostgreSQL with the following tables:
- `challenges` - Stores truth and dare questions
- `responses` - Stores player responses to challenges

Sample data is loaded from `data.sql` with 5 truth questions and 5 dare questions.

## Testing the Connection
1. Start both backend and frontend
2. Open http://localhost:3000
3. Enter player names and start the game
4. Click on a mine cell to trigger Truth/Dare modal
5. Choose Truth or Dare - should fetch from backend
6. Submit response - should save to backend

## Troubleshooting
- If challenges don't load: Check backend is running on port 8080
- If CORS errors: Ensure CorsConfig.java is in the backend
- If database errors: Check PostgreSQL is running and database exists
- If frontend doesn't start: Run `npm install` in project_apc directory
