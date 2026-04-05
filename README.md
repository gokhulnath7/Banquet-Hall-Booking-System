# Banquet Hall Booking System v2.0

A complete full-stack web application for browsing and booking banquet halls with admin management capabilities.

## Features

### User Features
- ✅ User registration and login with JWT authentication
- ✅ Browse halls with real-time availability
- ✅ Search and filter halls by location, capacity, and price
- ✅ View detailed hall information with packages
- ✅ Create and manage bookings
- ✅ Cancel bookings
- ✅ View booking history
- ✅ Receive notifications
- ✅ Manage user profile

### Admin Features
- ✅ Dashboard with key statistics
- ✅ View all bookings and update status
- ✅ Manage hall availability
- ✅ View all registered users
- ✅ Revenue analytics by date range
- ✅ Per-hall performance metrics
- ✅ Booking approval system

## Technology Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript (No frameworks - lightweight & fast)
- **Backend**: Python Flask with Flask-JWT-Extended
- **Database**: SQLite
- **Authentication**: JWT (JSON Web Tokens)
- **API**: RESTful architecture with CORS support

## Project Structure

```
e:\NM Project2/
├── backend/
│   ├── routes/
│   │   ├── auth.py           # Authentication endpoints
│   │   ├── halls.py          # Hall management endpoints
│   │   ├── bookings.py       # Booking management endpoints
│   │   ├── admin.py          # Admin endpoints
│   │   └── notifications.py  # Notification endpoints
│   ├── utils/
│   │   ├── validators.py     # Password & email validation
│   │   └── responses.py      # API response helpers
│   ├── app.py                # Main Flask application
│   ├── config.py             # Configuration settings
│   ├── database.py           # Database initialization & seeding
│   └── requirements.txt      # Python dependencies
│
└── frontend/
    ├── index.html            # Main HTML file
    ├── css/
    │   ├── styles.css        # Main stylesheet
    │   └── responsive.css    # Mobile responsive styles
    └── js/
        ├── config.js         # App configuration
        ├── api.js            # API client & endpoints
        ├── auth.js           # Authentication logic
        ├── router.js         # Simple routing system
        ├── pages.js          # Page components
        └── app.js            # Main app logic & event handlers
```

## Installation & Setup

### Prerequisites
- Python 3.8+
- pip (Python package manager)
- Modern web browser

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Start the Flask server:
```bash
python app.py
```

The backend will run on `http://localhost:5000`

First run automatically:
- Creates database schema
- Creates admin account
- Seeds sample halls and bookings

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Start a simple HTTP server:
```bash
python -m http.server 8000
```

Or use any other method:
- Node.js: `npx http-server`
- PHP: `php -S localhost:8000`

3. Open `http://localhost:8000` in your browser

## Default Credentials

### Demo User
- Email: `demo@banquet.com`
- Password: `demo123`

### Admin User
- Email: `admin@banquet.com`
- Password: `admin123`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Create new user
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user profile
- `PUT /api/auth/me/update` - Update profile

### Halls
- `GET /api/halls` - Get all halls (supports filters)
- `GET /api/halls/<id>` - Get hall details
- `GET /api/halls/<id>/availability?date=YYYY-MM-DD` - Check availability
- `POST /api/halls` - Create hall (admin)
- `PUT /api/halls/<id>` - Update hall (admin)

### Bookings
- `POST /api/bookings` - Create booking
- `GET /api/bookings/me` - Get user's bookings
- `GET /api/bookings/<id>` - Get booking details
- `PATCH /api/bookings/<id>/cancel` - Cancel booking
- `PATCH /api/bookings/<id>/update-status` - Update status (admin)

### Notifications
- `GET /api/notifications` - Get user notifications
- `PATCH /api/notifications/<id>/mark-read` - Mark as read
- `PATCH /api/notifications/mark-all-read` - Mark all as read
- `DELETE /api/notifications/<id>` - Delete notification

### Admin
- `GET /api/admin/bookings` - Get all bookings
- `GET /api/admin/users` - Get all users
- `GET /api/admin/analytics/revenue` - Revenue analytics
- `GET /api/admin/analytics/hall-performance` - Hall performance
- `GET /api/admin/analytics/dashboard` - Dashboard stats
- `POST /api/admin/halls/<id>/toggle-availability` - Toggle hall availability

## Features & Functionality

### User Registration & Login
- Strong password validation (min 8 chars, uppercase, numbers)
- Email validation
- JWT token-based authentication
- Session persistence with localStorage

### Hall Browsing
- List all available halls
- Filter by location, capacity, minimum price
- View detailed hall information
- Check package options
- Real-time availability checking

### Booking System
- Create bookings with package selection
- Select event type, date, time, guest count
- Add special notes
- Cancel bookings (pending/confirmed status)
- View full booking history with status

### Notifications
- Real-time booking notifications
- Status update notifications
- Mark as read/unread
- Delete notifications
- Notification badge counter

### Admin Dashboard
- Key statistics (users, bookings, revenue, etc)
- Booking management with status updates
- User management
- Hall availability control
- Revenue analytics by date range
- Per-hall performance metrics

## Code Organization

### Modular Architecture
- Separate route files for each feature
- Utility modules for reusable functions
- Responsive page components
- Clear separation of concerns

### Error Handling
- Comprehensive API error responses
- Frontend error alerts
- Try-catch blocks for async operations
- HTTP status codes for API responses

### Security
- Password hashing with bcrypt
- JWT authentication for protected routes
- CORS enabled for cross-origin requests
- Input validation on frontend and backend
- SQL injection prevention with parameterized queries

## Database Schema

### Tables
- **users** - User accounts (role: user/admin)
- **halls** - Banquet hall venues
- **hall_packages** - Package offerings per hall
- **bookings** - User bookings with status tracking
- **notifications** - User notifications
- **analytics** - Booking analytics (optional)

## Configuration

Edit `backend/config.py` to customize:
- JWT secret key
- Token expiration time
- Database path
- CORS allowed origins
- Debug mode

## Troubleshooting

### Port Already in Use
- Backend: Change port in `app.py` - modify `app.run(port=5001)`
- Frontend: Change port - `python -m http.server 9000`

### CORS Errors
- Ensure backend is running on port 5000
- Check CORS_ORIGINS in `config.py`
- Add origin to allowed list if needed

### Database Errors
- Delete `banquet_booking.db` to reset database
- Run backend again to recreate schema and seed data

### Cannot Login
- Check credentials against defaults above
- Ensure backend is running
- Check browser console for API errors

## Performance Considerations

- Lightweight frontend (vanilla JS, no build process)
- Efficient database queries
- JWT tokens for stateless authentication
- Proper indexing on frequently queried fields
- CORS configuration for optimal requests

## Future Enhancements

- Email notifications
- Payment integration
- Calendar view for availability
- Advanced search and filters
- Image upload for halls
- Reviews and ratings
- User dashboard with analytics
- Mobile app version
- Real-time updates with WebSockets

## Notes

- All times in 24-hour format
- Dates in YYYY-MM-DD format
- Currency in dollars ($)
- Database file created on first run
- Default admin/demo accounts created automatically
- Sample halls and bookings seeded on first run

## Support

For issues or questions:
1. Check the browser console for detailed errors
2. Review API response messages
3. Verify backend is running on port 5000
4. Ensure all dependencies are installed
5. Check database file exists in backend directory

## License

This project is provided as-is for educational and development purposes.

---

**Version 2.0** - Complete rewrite with modular architecture, better error handling, and improved code organization.
