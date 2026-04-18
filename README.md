# BlogHub - Full-Stack Blogging Platform

A modern, feature-rich blogging platform built with **Python/Django** and **Tailwind CSS**. This platform includes user authentication, a public blog feed, and a complete user dashboard for managing blog posts.

## Tech Stack

- **Backend**: Django 6.0.4
- **Database**: SQLite (built-in with Django)
- **Frontend**: Django Templates with Tailwind CSS
- **Python Version**: 3.14.3

## Features

### ✅ Implemented

#### Public Features
- **Public Feed**: View all published blog posts
- **Post Detail Page**: Read individual blog posts with full content
- **Responsive Design**: Modern UI with Tailwind CSS

#### Authentication
- **User Registration**: Create new user accounts
- **User Login**: Secure login system
- **User Logout**: Session management
- **Permission-Based Access**: Only authors can edit/delete their posts

#### User Dashboard
- **Dashboard**: View all your published posts
- **Create Posts**: Write new blog posts with title and content
- **Edit Posts**: Update your existing posts
- **Delete Posts**: Remove posts (with confirmation)
- **Auto Slug Generation**: URLs are automatically generated from post titles

#### Admin Panel
- **Django Admin**: Full administrative interface at `/admin/`
- **Post Management**: Manage posts from the admin panel
- **Search & Filter**: Quickly find posts by title, author, or content

## Project Structure

```
Blogging Platform/
├── venv/                          # Virtual environment
├── blog/                          # Blog app
│   ├── migrations/                # Database migrations
│   ├── templates/blog/            # Django templates
│   │   ├── base.html              # Base template with navigation
│   │   ├── feed.html              # Public blog feed
│   │   ├── post_detail.html       # Single post view
│   │   ├── login.html             # Login page
│   │   ├── register.html          # Registration page
│   │   ├── dashboard.html         # User dashboard
│   │   ├── create_post.html       # Create post form
│   │   ├── edit_post.html         # Edit post form
│   │   └── confirm_delete.html    # Delete confirmation
│   ├── models.py                  # Post model with fields
│   ├── views.py                   # View functions
│   ├── admin.py                   # Admin configuration
│   ├── urls.py                    # App URL routing
│   └── apps.py                    # App configuration
├── blogplatform/                  # Project settings
│   ├── settings.py                # Django settings
│   ├── urls.py                    # Main URL routing
│   ├── wsgi.py                    # WSGI application
│   └── asgi.py                    # ASGI application
├── manage.py                      # Django management script
└── db.sqlite3                     # SQLite database
```

## Installation & Setup

### Prerequisites
- Python 3.14.3 or higher
- Git (optional)

### Step 1: Navigate to Project Directory
```bash
cd "Blogging Platform"
```

### Step 2: Activate Virtual Environment
```bash
# Windows
.\venv\Scripts\Activate.ps1

# macOS/Linux
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install django python-slugify
```

### Step 4: Database Setup (Already Done)
Migrations have been created and applied. If needed, run:
```bash
python manage.py makemigrations
python manage.py migrate
```

### Step 5: Create Superuser (Already Done)
Admin credentials have been created:
- **Username**: Deepak
- **Email**: dpnrj0305@gmail.com
- **Password**: Deepak

To create another superuser:
```bash
python manage.py createsuperuser
```

## Running the Application

### Start Development Server
```bash
python manage.py runserver
```

The application will be available at: **http://127.0.0.1:8000/**

### Access Admin Panel
Visit **http://127.0.0.1:8000/admin/** and log in with your superuser credentials.

## URL Routes

### Public Routes
| URL | View | Purpose |
|-----|------|---------|
| `/` | feed | Display all blog posts |
| `/post/<slug>/` | post_detail | View a single post |
| `/register/` | register | User registration |
| `/login/` | user_login | User login |
| `/logout/` | user_logout | User logout |

### Authenticated Routes
| URL | View | Purpose |
|-----|------|---------|
| `/dashboard/` | dashboard | User's dashboard |
| `/create/` | create_post | Create new post |
| `/post/<slug>/edit/` | edit_post | Edit post |
| `/post/<slug>/delete/` | delete_post | Delete post |

## Post Model

The `Post` model includes:
- **title**: CharField (max 200 characters)
- **slug**: SlugField (auto-generated from title, unique)
- **author**: ForeignKey to User (auto-deletes posts when user is deleted)
- **body**: TextField (unlimited content)
- **created_on**: DateTimeField (auto-set on creation)
- **updated_on**: DateTimeField (auto-updated on save)

The model automatically:
- Generates URL-friendly slugs from titles
- Orders posts by creation date (newest first)
- Maintains relationships with user accounts

## User Authentication

### Registration
1. Click "Sign Up" on the navigation bar
2. Enter username, email, and password
3. Confirm password and submit
4. Automatically logged in after registration

### Login
1. Click "Log In" on the navigation bar
2. Enter username and password
3. Redirected to dashboard on success

### Logout
1. Click "Logout" in the navigation bar
2. Redirected to the public feed

## Creating & Managing Posts

### Create a Post
1. Log in to your account
2. Click "New Post" in the navigation bar or dashboard
3. Enter title and content
4. Click "Publish Post"
5. Post automatically gets a URL slug

### Edit a Post
1. Go to your dashboard
2. Click "Edit" on any of your posts
3. Modify title or content
4. Click "Save Changes"

### Delete a Post
1. Go to your dashboard
2. Click "Delete" on any of your posts
3. Confirm the deletion
4. Post is permanently removed

## Styling

The application uses **Tailwind CSS** for modern, responsive design:
- Clean, minimal navigation bar
- Card-based layout for posts
- Form styling with focus states
- Responsive grid layouts
- Color scheme: Indigo primary, gray accents

Tailwind CSS is loaded via CDN from: `https://cdn.tailwindcss.com`

## Permissions & Security

### Post Permissions
- **Public**: All users can view posts and the feed
- **Authors**: Only post authors can edit or delete their posts
- **Admin**: Django admin users have full control

### Authentication Required
The following views require login:
- Dashboard
- Create post
- Edit post
- Delete post

Unauthenticated users are redirected to the login page.

## Commands Reference

### Common Django Commands
```bash
# Run development server
python manage.py runserver

# Create database migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Access Django shell
python manage.py shell

# Collect static files (for production)
python manage.py collectstatic

# Run tests
python manage.py test
```

## Development Notes

### Database
- Using SQLite for simplicity (suitable for development)
- Database file: `db.sqlite3`
- For production, consider PostgreSQL or MySQL

### Static Files
- Currently not configured (using Tailwind CDN)
- For production, configure static files properly

### Security Notes
- `DEBUG = True` in settings (development only)
- Change `SECRET_KEY` before production
- Set `ALLOWED_HOSTS` for production
- Use environment variables for sensitive data

## Future Enhancements

Potential features to add:
- [ ] Rich text editor for post content
- [ ] User profiles with bio and avatar
- [ ] Comments on posts
- [ ] Post categories and tags
- [ ] Search functionality
- [ ] Pagination for feed
- [ ] Email notifications
- [ ] Social media sharing
- [ ] Draft posts
- [ ] Post scheduling

## Troubleshooting

### Virtual Environment Not Activating
```bash
# Try full path
C:\path\to\venv\Scripts\Activate.ps1
```

### Port 8000 Already in Use
```bash
# Use a different port
python manage.py runserver 8001
```

### Template Not Found Error
- Ensure `APP_DIRS = True` in settings.py
- Check template paths are correct
- Verify app is in INSTALLED_APPS

### Database Migration Issues
```bash
# Reset migrations (development only)
rm db.sqlite3
python manage.py migrate
```

## Support

For Django documentation, visit: https://docs.djangoproject.com/
For Tailwind CSS documentation, visit: https://tailwindcss.com/docs

---

**Created**: April 17, 2026  
**Framework**: Django 6.0.4  
**Status**: ✅ Ready for Development
