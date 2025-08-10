# Nucleus Login Application

A modern login/authentication system built with Node.js, Express, and MySQL, featuring the Nucleus design system.

## Features

- 🔐 User authentication (login/register)
- 🗄️ MySQL database integration
- 🔒 Password hashing with bcrypt
- 📱 Responsive design
- 🎨 Modern UI with Nucleus design system
- 🔄 Session management
- ✨ Form validation
- 📊 User dashboard

## Prerequisites

- Node.js (v14 or higher)
- MySQL (v5.7 or higher)
- npm or yarn

## Installation

1. **Clone or download the project**
   ```bash
   cd login_session6
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up MySQL database**
   
   Create a new MySQL database:
   ```sql
   CREATE DATABASE nucleus_db;
   ```
   
   The application will automatically create the `users` table when it starts.

4. **Configure environment variables**
   
   Update the `.env` file with your MySQL credentials:
   ```env
   DB_HOST=localhost
   DB_USER=your_mysql_username
   DB_PASSWORD=your_mysql_password
   DB_NAME=nucleus_db
   PORT=3000
   ```

## Running the Application

1. **Start the server**
   ```bash
   npm start
   ```
   
   Or for development with auto-restart:
   ```bash
   npm run dev
   ```

2. **Access the application**
   
   Open your browser and navigate to: `http://localhost:3000`

## Usage

### Registration
1. Click "Sign up" on the login page
2. Enter your email and password (minimum 6 characters)
3. Confirm your password
4. Click "Sign up"

### Login
1. Enter your registered email and password
2. Optionally check "Remember sign in details"
3. Click "Log in"
4. You'll be redirected to the dashboard upon successful login

### Dashboard
- View your account information
- Access various features and statistics
- Logout when done

## API Endpoints

- `GET /` - Serve login page
- `POST /login` - Authenticate user
- `POST /register` - Register new user
- `GET /dashboard` - Protected dashboard page
- `POST /logout` - Logout user
- `GET /api/user` - Get current user info

## Database Schema

### Users Table
```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Security Features

- Password hashing using bcrypt
- Session-based authentication
- SQL injection prevention with parameterized queries
- Input validation and sanitization
- Secure session configuration

## File Structure

```
login_session6/
├── server.js              # Main server file
├── package.json           # Dependencies and scripts
├── .env                   # Environment variables
├── README.md             # This file
└── public/               # Static files
    ├── index.html        # Login/signup page
    ├── dashboard.html    # User dashboard
    ├── styles.css        # CSS styles
    └── script.js         # Client-side JavaScript
```

## Troubleshooting

### Database Connection Issues
- Ensure MySQL is running
- Check your database credentials in `.env`
- Verify the database `nucleus_db` exists

### Port Already in Use
- Change the PORT in `.env` file
- Or kill the process using the port: `lsof -ti:3000 | xargs kill`

### Dependencies Issues
- Delete `node_modules` and `package-lock.json`
- Run `npm install` again

## Development

To contribute or modify:

1. Make your changes
2. Test thoroughly
3. Update documentation if needed
4. Follow the existing code style

## License

MIT License - feel free to use this project for learning and development purposes.