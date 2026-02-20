# Weather App Setup Checklist

## ✅ Prerequisites

- [ ] Node.js installed (v14+)
- [ ] MongoDB Atlas account created
- [ ] Cluster created (Cluster0)

---

## 🔐 Step 1: MongoDB Atlas Setup

### 1.1 Create Database User
- [ ] Go to MongoDB Atlas → Database Access
- [ ] Click "Add New Database User"
- [ ] Username: `weatherly_user` (or your choice)
- [ ] Password: (save this!)
- [ ] Permission: "Read and write to any database"
- [ ] Click "Add User"

### 1.2 Whitelist IP Address
- [ ] Go to Network Access
- [ ] Click "Add IP Address"
- [ ] Click "Allow Access from Anywhere"
- [ ] Click "Confirm"

### 1.3 Get Connection String
- [ ] Click "Connect" on Cluster0
- [ ] Select "Connect your application"
- [ ] Copy connection string
- [ ] It looks like: `mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority`

---

## 🔑 Step 2: Get API Keys

### 2.1 OpenWeather API Key
- [ ] Go to: https://openweathermap.org/api
- [ ] Sign up for free account
- [ ] Go to API Keys section
- [ ] Copy your API key

### 2.2 Google Maps API Key
- [ ] Go to: https://console.cloud.google.com/
- [ ] Create new project or select existing
- [ ] Go to "APIs & Services" → "Credentials"
- [ ] Click "Create Credentials" → "API Key"
- [ ] Enable these APIs:
  - [ ] Maps JavaScript API
  - [ ] Geocoding API
  - [ ] Places API
- [ ] Copy your API key

---

## ⚙️ Step 3: Configure Environment Variables

### 3.1 Generate JWT Secret
```bash
cd server
node generate-secret.js
```
- [ ] Copy the generated secret

### 3.2 Create `server/.env` file
```env
PORT=5000

# MongoDB Atlas Connection String
# Replace: username, password, and cluster URL
MONGODB_URI=mongodb+srv://weatherly_user:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/weatherly?retryWrites=true&w=majority

# JWT Secret (from generate-secret.js)
JWT_SECRET=paste_your_generated_secret_here

# OpenWeather API Key
OPENWEATHER_API_KEY=your_openweather_api_key

# Google Maps API Key
GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

### 3.3 Create `client/.env` file
```env
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

---

## 🚀 Step 4: Install & Run

### 4.1 Install Backend Dependencies
```bash
cd server
npm install
```

### 4.2 Start Backend Server
```bash
npm start
```

**Expected output:**
```
Server running on port 5000
MongoDB connected successfully
```

- [ ] Backend running successfully

### 4.3 Install Frontend Dependencies
Open new terminal:
```bash
cd client
npm install
```

### 4.4 Start Frontend
```bash
npm start
```

**Expected output:**
```
Compiled successfully!
Local: http://localhost:3000
```

- [ ] Frontend running successfully

---

## 🧪 Step 5: Test the Application

### 5.1 Register User
- [ ] Open browser: http://localhost:3000
- [ ] Click "Register"
- [ ] Fill in: Name, Email, Password
- [ ] Click "Create Account"

### 5.2 Test Features
- [ ] Login with your credentials
- [ ] Allow location access when prompted
- [ ] Current location weather should load automatically
- [ ] Search for a city (e.g., "Mumbai")
- [ ] Click on a popular city card
- [ ] Add a city to favorites
- [ ] Check search history

### 5.3 Verify Data in MongoDB
- [ ] Go to MongoDB Atlas
- [ ] Click "Browse Collections" on Cluster0
- [ ] Check **users** collection (should have your user)
- [ ] Check **searchhistories** collection (should have searches)
- [ ] Check **favorites** collection (should have favorites if added)

---

## 🐛 Troubleshooting

### Backend won't start?
- Check if MongoDB connection string is correct
- Verify username and password in connection string
- Make sure IP is whitelisted in Network Access

### Frontend can't connect to backend?
- Check if backend is running on port 5000
- Verify `REACT_APP_API_URL` in `client/.env`

### Location not working?
- Allow location permissions in browser
- Check browser console for errors

### Weather data not loading?
- Verify OpenWeather API key is valid
- Check if you've exceeded free tier limits (60 calls/minute)

### Google Maps not showing?
- Verify Google Maps API key is correct
- Make sure Maps JavaScript API is enabled
- Check browser console for errors

### Data not saving to MongoDB?
- Check MongoDB connection in server logs
- Verify user has write permissions
- Check Network Access whitelist

---

## 📊 Success Indicators

✅ Backend server running without errors
✅ Frontend loads at http://localhost:3000
✅ Can register and login
✅ Current location weather displays
✅ Can search for cities
✅ Popular cities load and are clickable
✅ Can add favorites
✅ Search history shows previous searches
✅ Data visible in MongoDB Atlas

---

## 🎉 You're Done!

Your weather application is now fully functional and connected to MongoDB Atlas!

### Next Steps:
- Customize the UI
- Add more features
- Deploy to production (Vercel, Netlify, Heroku)
- Set up environment-specific configs
