# User Management Web Application

## Project Overview
This is a full-stack web application built using Python Flask, HTML, CSS, and SQLite. It allows users to add and view user details through a clean web interface with permanent data storage.

## Technologies Used

### Backend
- **Python**: Core programming language
- **Flask**: Lightweight web framework for routing and server logic
- **SQLite**: Database for storing user records

### Frontend
- **HTML5**: Structure and content
- **CSS3**: Styling and responsive design

### Tools
- VS Code (or any text editor)
- Web Browser (Chrome, Firefox, etc.)

## Project Structure
```
user-management-app/
│
├── app.py                  # Main Flask application
├── database.db             # SQLite database (auto-created)
├── templates/
│   └── index.html          # Frontend HTML template
└── static/
    └── style.css           # CSS styling
```

## Features
1. ✅ Add new users through a web form
2. ✅ Store user data permanently in SQLite database
3. ✅ Display all registered users in a table
4. ✅ Clean and responsive UI design
5. ✅ Form validation
6. ✅ Professional gradient design

## Project Flow

### 1. **User Interaction (Frontend)**
- User opens the web application in a browser
- Fills out the form with name, email, phone, and address
- Clicks "Add User" button

### 2. **Backend Processing (Flask)**
- Flask receives the POST request at `/add_user` route
- Extracts form data (name, email, phone, address)
- Connects to SQLite database
- Inserts user data into the `users` table
- Redirects back to home page

### 3. **Database Storage (SQLite)**
- Data is permanently stored in `database.db`
- Table structure:
  - `id`: Auto-incremented primary key
  - `name`: User's full name
  - `email`: Email address
  - `phone`: Phone number
  - `address`: Full address

### 4. **Display Users (Frontend)**
- Flask queries all users from database
- Passes user data to HTML template
- Template renders users in a styled table
- If no users exist, displays a message

## Installation & Setup

### Prerequisites
- Python 3.7 or higher installed
- pip (Python package manager)

### Steps to Run

1. **Install Flask**
   ```bash
   pip install flask
   ```

2. **Navigate to project directory**
   ```bash
   cd user-management-app
   ```

3. **Run the application**
   ```bash
   python app.py
   ```

4. **Open in browser**
   ```
   http://127.0.0.1:5000/
   ```

## How It Works

### Database Initialization
When you run the application for the first time:
- `init_db()` function creates `database.db`
- Creates `users` table if it doesn't exist
- Table is ready to store user records

### Adding Users
1. User fills the form and submits
2. POST request sent to `/add_user`
3. Data extracted from `request.form`
4. SQL INSERT query adds record to database
5. Page refreshes showing the new user

### Viewing Users
1. Home route (`/`) queries all users
2. Data fetched using SQL SELECT query
3. Users list passed to template
4. Template loops through users and displays in table

## Database Schema

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT NOT NULL,
    phone TEXT NOT NULL,
    address TEXT NOT NULL
)
```

## Code Highlights

### Flask Routes
- `@app.route('/')` - Home page (GET)
- `@app.route('/add_user', methods=['POST'])` - Add user (POST)

### Database Operations
- **Connection**: `sqlite3.connect('database.db')`
- **Cursor**: Execute SQL queries
- **Commit**: Save changes
- **Close**: Close connection

### Template Rendering
- Uses Jinja2 templating engine
- Dynamic content with `{{ }}` and `{% %}`
- Loops through users with `{% for user in users %}`

## Learning Outcomes
After completing this project, you will understand:
- ✅ How frontend, backend, and database work together
- ✅ Flask routing and request handling
- ✅ SQLite database operations (CRUD)
- ✅ HTML form handling and POST requests
- ✅ Template rendering with Jinja2
- ✅ CSS styling and responsive design
- ✅ Full-stack web development workflow

## Future Enhancements
- Add update/edit user functionality
- Add delete user feature
- Implement search and filter
- Add user authentication
- Input validation and error handling
- Deploy to cloud (Heroku, PythonAnywhere)

## Troubleshooting

### Port Already in Use
If you get an error that port 5000 is in use, change the port:
```python
app.run(debug=True, port=5001)
```

### Module Not Found
If Flask is not found:
```bash
pip install --upgrade flask
```

## Credits
Developed as part of Python Full Stack Web Development Internship Task 1

## Contact & Support
For questions or issues, refer to:
- Flask Documentation: https://flask.palletsprojects.com
- SQLite Documentation: https://www.sqlite.org/docs.html
- Python Documentation: https://docs.python.org/3/

---

**Happy Coding! 🚀**
