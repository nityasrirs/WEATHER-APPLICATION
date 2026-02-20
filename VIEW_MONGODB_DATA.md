# How to View Your MongoDB Data

## Method 1: MongoDB Atlas Web Interface (Recommended)

### Step-by-Step:

1. **Go to MongoDB Atlas**
   - Visit: https://cloud.mongodb.com
   - Log in with your credentials

2. **Navigate to Your Cluster**
   - You should see "Cluster0" in your dashboard
   - Click on the cluster name

3. **Browse Collections**
   - Click the **"Browse Collections"** button
   - This opens the Data Explorer

4. **View Your Data**
   You'll see your database: **weatherly**
   
   With 3 collections:
   
   **a) users**
   ```json
   {
     "_id": "ObjectId",
     "name": "John Doe",
     "email": "john@example.com",
     "password": "hashed_password",
     "createdAt": "2024-02-19T...",
     "updatedAt": "2024-02-19T..."
   }
   ```
   
   **b) favorites**
   ```json
   {
     "_id": "ObjectId",
     "userId": "ObjectId",
     "cityName": "Mumbai",
     "lat": 19.0760,
     "lon": 72.8777,
     "createdAt": "2024-02-19T...",
     "updatedAt": "2024-02-19T..."
   }
   ```
   
   **c) searchhistories**
   ```json
   {
     "_id": "ObjectId",
     "userId": "ObjectId",
     "cityName": "Chennai",
     "temperature": 28.5,
     "weatherCondition": "Clear",
     "searchedAt": "2024-02-19T...",
     "createdAt": "2024-02-19T...",
     "updatedAt": "2024-02-19T..."
   }
   ```

5. **Actions You Can Do**
   - Click on any document to view full details
   - Edit documents directly
   - Delete documents
   - Filter and search
   - Export data

---

## Method 2: MongoDB Compass (Desktop GUI)

### Installation:
1. Download: https://www.mongodb.com/try/download/compass
2. Install the application

### Connect:
1. Open MongoDB Compass
2. Paste your connection string:
   ```
   mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/weatherly
   ```
3. Click "Connect"

### Browse:
- Left sidebar shows databases
- Click "weatherly" database
- Click on any collection to view documents
- Use filters, sorting, and search

---

## Method 3: VS Code Extension

### Installation:
1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X)
3. Search for "MongoDB for VS Code"
4. Install the official MongoDB extension

### Connect:
1. Click MongoDB icon in left sidebar
2. Click "Add Connection"
3. Paste your connection string
4. Browse your data directly in VS Code

---

## Method 4: Command Line (mongosh)

### Install MongoDB Shell:
```bash
# Windows (using chocolatey)
choco install mongodb-shell

# Or download from:
# https://www.mongodb.com/try/download/shell
```

### Connect:
```bash
mongosh "mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/weatherly"
```

### Useful Commands:
```javascript
// Show all databases
show dbs

// Switch to weatherly database
use weatherly

// Show all collections
show collections

// View all users
db.users.find()

// View users in readable format
db.users.find().pretty()

// View specific user by email
db.users.findOne({ email: "john@example.com" })

// View all favorites
db.favorites.find().pretty()

// View search history (latest first)
db.searchhistories.find().sort({ searchedAt: -1 }).limit(10)

// Count documents
db.users.countDocuments()
db.favorites.countDocuments()
db.searchhistories.countDocuments()

// View history for specific user
db.searchhistories.find({ userId: ObjectId("user_id_here") })

// Delete all history (careful!)
db.searchhistories.deleteMany({})

// Find searches with temperature > 30
db.searchhistories.find({ temperature: { $gt: 30 } })
```

---

## Quick Tips:

### In MongoDB Atlas Web Interface:
- **Filter**: Use the filter bar to search (e.g., `{ "cityName": "Mumbai" }`)
- **Sort**: Click column headers to sort
- **Export**: Click "Export Collection" to download as JSON/CSV
- **Indexes**: View indexes in the "Indexes" tab

### Common Queries:
```javascript
// Find user by email
{ "email": "john@example.com" }

// Find favorites for a user
{ "userId": ObjectId("user_id_here") }

// Find recent searches (last 24 hours)
{ "searchedAt": { "$gte": new Date(Date.now() - 24*60*60*1000) } }

// Find searches with rain
{ "weatherCondition": { "$regex": "Rain", "$options": "i" } }
```

---

## Troubleshooting:

**Can't see data?**
- Make sure your app is running and you've created some data
- Check that you're connected to the correct database
- Verify your connection string is correct

**Collections don't exist?**
- MongoDB creates collections automatically when first document is inserted
- Register a user and search for weather to create data

**Connection timeout?**
- Check your IP is whitelisted in Network Access
- Verify your username and password are correct
