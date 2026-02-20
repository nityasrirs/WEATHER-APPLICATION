# Weatherly - Full-Stack Weather Forecast Application

A modern weather forecast application with user authentication, Google Maps integration, and smart weather recommendations.

## Features

- User authentication (Register/Login with JWT)
- Search weather by city name or current location
- Google Maps integration with markers
- Save favorite cities
- Search history tracking
- 5-day weather forecast
- Temperature unit toggle (Celsius/Fahrenheit)
- Smart weather recommendations
- Weekly temperature analytics with Chart.js
- Responsive glassmorphism UI

## Tech Stack

**Frontend:**
- React.js with Hooks
- React Router
- Context API
- Axios
- Tailwind CSS
- Chart.js

**Backend:**
- Node.js & Express.js
- MongoDB & Mongoose
- JWT Authentication
- bcrypt

**APIs:**
- OpenWeather API
- Google Maps JavaScript API
- Google Geocoding API
- Google Places API

## Installation

### Prerequisites
- Node.js (v14+)
- MongoDB (Local installation OR MongoDB Atlas cloud account)
- API Keys:
  - OpenWeather API key
  - Google Maps API key (with Maps, Geocoding, and Places APIs enabled)

### MongoDB Setup

**Option 1: MongoDB Atlas (Cloud - Recommended)**
1. Create free account at https://www.mongodb.com/cloud/atlas
2. Create a free cluster
3. Get connection string and update MONGODB_URI in server/.env

**Option 2: Local MongoDB**
1. Download from https://www.mongodb.com/try/download/community
2. Install and start MongoDB service
3. Use: `MONGODB_URI=mongodb://localhost:27017/weatherly`

### Backend Setup

```bash
cd server
npm install
```

Create `.env` file in server directory:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/weatherly
JWT_SECRET=your_generated_secret_key
OPENWEATHER_API_KEY=your_openweather_api_key
GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

**Generate JWT_SECRET:**
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

**Get API Keys:**
- OpenWeather API: https://openweathermap.org/api (Free tier available)
- Google Maps API: https://console.cloud.google.com/apis/credentials
  - Enable: Maps JavaScript API, Geocoding API, Places API

Start the server:
```bash
npm start
```

### Frontend Setup

```bash
cd client
npm install
```

Create `.env` file in client directory:
```
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

Start the development server:
```bash
npm start
```

## API Endpoints

### Authentication
- POST `/api/auth/register` - Register new user
- POST `/api/auth/login` - Login user

### Weather
- GET `/api/weather/current?city=CityName` - Get current weather
- GET `/api/weather/forecast?lat=LAT&lon=LON` - Get 5-day forecast
- GET `/api/weather/geocode?city=CityName` - Convert city to coordinates

### Favorites
- GET `/api/favorites` - Get user's favorite cities
- POST `/api/favorites` - Add favorite city
- DELETE `/api/favorites/:id` - Remove favorite city

### Search History
- GET `/api/history` - Get user's search history
- POST `/api/history` - Add search to history

## Project Structure

```
/client
  /src
    /components
    /context
    /pages
    /services
    /utils
/server
  /controllers
  /middleware
  /models
  /routes
  server.js
```

## License

MIT
