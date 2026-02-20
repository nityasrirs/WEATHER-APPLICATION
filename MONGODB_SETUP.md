# MongoDB Atlas Setup Guide

## You Already Have a Cluster! Follow These Steps:

### Step 1: Get Connection String
1. In MongoDB Atlas dashboard, click **"Connect"** button on Cluster0
2. Select **"Connect your application"**
3. Copy the connection string (looks like):
   ```
   mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```

### Step 2: Create Database User
1. Click **"Database Access"** in left sidebar (under SECURITY)
2. Click **"Add New Database User"**
3. Choose username and password (SAVE THESE!)
4. Select **"Read and write to any database"**
5. Click **"Add User"**

### Step 3: Whitelist IP Address
1. Click **"Network Access"** in left sidebar (under SECURITY)
2. Click **"Add IP Address"**
3. Click **"Allow Access from Anywhere"** (for development)
   - Or add your current IP address
4. Click **"Confirm"**

### Step 4: Update server/.env File
Replace the MONGODB_URI in your `server/.env` file:

```env
MONGODB_URI=mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/weatherly?retryWrites=true&w=majority
```

**Replace:**
- `YOUR_USERNAME` → your database username from Step 2
- `YOUR_PASSWORD` → your database password from Step 2
- `cluster0.xxxxx.mongodb.net` → your actual cluster URL from Step 1
- Keep `weatherly` as the database name

**Example:**
```env
MONGODB_URI=mongodb+srv://john:SecurePass123@cluster0.abc123.mongodb.net/weatherly?retryWrites=true&w=majority
```

### Step 5: Test Connection
Run your server:
```bash
cd server
npm install
npm start
```

You should see: **"MongoDB connected successfully"**

## Troubleshooting

**Error: "Authentication failed"**
- Check username and password are correct
- Make sure password doesn't contain special characters like @, :, / (use URL encoding)

**Error: "Connection timeout"**
- Check Network Access whitelist
- Make sure your IP is allowed

**Error: "User not found"**
- Create a database user in Database Access section

## Need Help?
- MongoDB Atlas Docs: https://docs.atlas.mongodb.com/
- Connection String Format: https://docs.mongodb.com/manual/reference/connection-string/
