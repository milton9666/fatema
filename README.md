# Proposal Web Application

A beautiful, personalized proposal web application built with Flask and vanilla JavaScript.

## Features

- **Personalized Proposal Journey**: A multi-section journey showcasing memories and feelings
- **Interactive Elements**: Trait cards, timeline, and relationship highlights
- **Decision Recording**: Users can respond with yes or wait, and add a personal message
- **Admin Dashboard**: View all decisions and messages in a secure admin panel
- **Responsive Design**: Works on all devices, from mobile to desktop
- **Modern UI**: Clean, elegant design with smooth animations

## Project Structure

```
proposal-web-app/
├── backend/
│   ├── app.py              # Main Flask application
│   ├── proposal.db         # SQLite database
│   └── view_data.py        # Utility to view database contents
├── frontend/
│   ├── index.html          # Main HTML file
│   ├── script.js           # JavaScript functionality
│   └── styles.css          # CSS styling
├── Procfile                # Render deployment configuration
├── requirements.txt        # Python dependencies
└── README.md              # This file
```

## Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

### Local Development

1. **Clone the repository** (if not already done)

2. **Create a virtual environment** (optional but recommended):
   ```bash
   python -m venv venv
   # Activate on Windows
   venv\Scripts\activate
   # Activate on macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**:
   ```bash
   # Run the Flask development server
   python backend/app.py
   ```

5. **Access the application**:
   - Open your browser and go to `http://localhost:5000`

### Admin Access

- **Login**: Double-tap the top of the page to access the admin login
- **Credentials**: 
  - Username: `admin`
  - Password: `mohona123` (change this in production!)

## Deployment

### Deploying to Render

1. **Create a Render account** at [render.com](https://render.com)

2. **Create a new Web Service**:
   - Connect your repository
   - Select Python as the runtime
   - Set the build command: `pip install -r requirements.txt`
   - Set the start command: `gunicorn backend.app:app`
   - Render will automatically detect the Procfile

3. **Configure environment variables** (optional but recommended):
   - Add `SECRET_KEY` with a secure random value
   - Add `ADMIN_USERNAME` and `ADMIN_PASSWORD` if you want to change defaults

4. **Deploy**
   - Click "Create Web Service" to start deployment
   - Wait for the build to complete
   - Access your application at the URL provided by Render

### Deploying to Other Platforms

#### Heroku

1. Install the Heroku CLI
2. Create a Heroku app: `heroku create your-app-name`
3. Push code: `git push heroku main`
4. Set environment variables: `heroku config:set SECRET_KEY=your-secret-key`

#### Vercel

1. Create a Vercel account
2. Import your repository
3. Configure as a Python project
4. Set the command: `gunicorn backend.app:app`

## Database Management

### View Database Contents

```bash
python backend/view_data.py
```

### Reset Database

1. Delete the `proposal.db` file in the backend directory
2. Restart the application - it will automatically create a new database

## Customization

### Personalize the Content

Edit the following files to customize the proposal content:

- **index.html**: Update text, images, and sections
- **script.js**: Modify animations and interactive behavior
- **styles.css**: Change colors, fonts, and layout

### Change Admin Credentials

Edit `backend/app.py` and update these lines:

```python
ADMIN_USERNAME = 'admin'  # Change to your desired username
ADMIN_PASSWORD_HASH = hashlib.sha256('mohona123'.encode()).hexdigest()  # Generate new hash for your password
```

To generate a new password hash:

```python
import hashlib
password = "your-new-password"
hashed = hashlib.sha256(password.encode()).hexdigest()
print(hashed)
```

## Security Considerations

- **Change Default Credentials**: Always change the default admin password in production
- **Use HTTPS**: Ensure your deployment uses HTTPS for secure communication
- **Environment Variables**: Store sensitive information in environment variables, not in code
- **Database Backup**: Regularly backup your database in production

## Troubleshooting

### Application Won't Start

- Check if all dependencies are installed: `pip install -r requirements.txt`
- Ensure the database file has write permissions
- Check the terminal for error messages

### Admin Panel Not Accessible

- Make sure you're double-tapping the very top of the page
- Check if the admin credentials are correct
- Verify the backend server is running

### CORS Errors

- The backend is configured to allow all origins (`*`)
- If you still encounter CORS issues, check your browser console for details

## Contributing

Feel free to submit issues and enhancement requests!

## License

This project is open source and available under the MIT License.
