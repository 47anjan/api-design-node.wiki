```markdown
# Getting Started

This guide will help you set up and run the api-design-node project on your local machine.

## Prerequisites

Before you begin, make sure you have the following installed:

- **Node.js** (v14.0.0 or higher) - [Download here](https://nodejs.org/)
- **npm** or **yarn** - Package manager (comes with Node.js)
- **MongoDB** - Database ([MongoDB Atlas](https://www.mongodb.com/cloud/atlas) for cloud or local installation)
- **Git** - Version control
- A code editor like **VS Code**

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/47anjan/api-design-node.git
cd api-design-node
```

### 2. Install Dependencies

Using npm:
```bash
npm install
```

Or using yarn:
```bash
yarn install
```

### 3. Environment Configuration

Create a `.env` file in the root directory:

```env
# Server Configuration
PORT=3000
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/api-design-node
# Or for MongoDB Atlas:
# MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/database

# JWT Secret
JWT_SECRET=your_super_secret_key_change_this_in_production

# Other configurations
JWT_EXPIRE=7d
```

### 4. Start the Server

Development mode (with auto-reload):
```bash
npm run dev
```

Production mode:
```bash
npm start
```

You should see:
```
Server running on port 3000
MongoDB connected successfully
```

### 5. Test the API

Open your browser or use a tool like Postman/Insomnia:

```
http://localhost:3000/api
```

You should get a response confirming the API is running!

## Project Structure

```
api-design-node/
├── src/
│   ├── config/          # Configuration files
│   ├── controllers/     # Route controllers
│   ├── models/          # Database models
│   ├── routes/          # API routes
│   ├── middleware/      # Custom middleware
│   ├── utils/           # Helper functions
│   └── server.js        # Entry point
├── tests/               # Test files
├── .env                 # Environment variables
├── .gitignore
├── package.json
└── README.md
```

## Common Issues

### MongoDB Connection Error

**Problem:** `MongoNetworkError: failed to connect to server`

**Solution:**
- Make sure MongoDB is running locally, or
- Check your MongoDB Atlas connection string
- Verify your network allows database connections

### Port Already in Use

**Problem:** `Error: listen EADDRINUSE: address already in use :::3000`

**Solution:**
```bash
# Find and kill the process using port 3000
# On Mac/Linux:
lsof -ti:3000 | xargs kill -9

# On Windows:
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

### Module Not Found

**Problem:** `Cannot find module 'express'`

**Solution:**
```bash
# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

## Next Steps

Now that you have the project running:

1. ✅ Check out the [API Documentation](API-Documentation) to learn about available endpoints
2. ✅ Read [Best Practices](Best-Practices) for coding guidelines
3. ✅ Start building your own features!

## Helpful Commands

```bash
# Install a new package
npm install package-name

# Run tests
npm test

# Check for code issues
npm run lint

# Format code
npm run format
```