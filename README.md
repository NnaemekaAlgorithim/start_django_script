# Django Project Generator Script

A comprehensive bash script that creates a production-ready Django project with modern best practices, including Django REST Framework, JWT authentication, API documentation, custom middleware, and more.

## 🚀 Features

- **Modern Django Setup**: Django 5.2.2 with structured settings
- **API Ready**: Pre-configured Django REST Framework with JWT authentication
- **API Documentation**: Automatic OpenAPI documentation with Redoc served at root URL
- **Environment Management**: Separate development and production settings
- **Custom Middleware**: User tracking and API response standardization
- **Cloud Ready**: Pre-configured for Cloudinary media storage
- **Authentication**: Social authentication (Google, Facebook) with Djoser
- **Async Support**: Celery configuration for background tasks
- **Caching**: Redis integration for caching and Celery broker
- **Payment Ready**: Stripe integration setup
- **Security**: Production-ready security settings
- **Deployment Ready**: Includes deployment script for Ubuntu servers

## 📋 Prerequisites

- Python 3.8+
- pip (Python package manager)
- Git (optional, for version control)

## 🛠 Installation & Usage

### Quick Start

1. **Clone or download the script**:
   ```bash
   git clone https://github.com/NnaemekaAlgorithim/start_django_script.git
   cd start_django_script
   ```

2. **Make the script executable**:
   ```bash
   chmod +x start_django.sh
   ```

3. **Run the script**:
   ```bash
   ./start_django.sh your_project_name
   ```

4. **Start development server**:
   ```bash
   # Navigate to your project directory
   cd your_project_name
   
   # Activate virtual environment
   source venv/bin/activate
   
   # Run the server
   python manage.py runserver
   ```

5. **Access your project**:
   - **API Documentation**: http://127.0.0.1:8000/dev/
   - **Admin Panel**: http://127.0.0.1:8000/dev/admin/
   - **API Schema**: http://127.0.0.1:8000/dev/api/schema/

## 📁 Project Structure

The script creates a well-organized project structure:

```
your_github_repository_name/
├── your_project_name/              # Main project package
│   ├── your_project_name/          # Core Django settings and config
│   │   ├── settings/               # Modular settings
│   │   │   ├── __init__.py
│   │   │   ├── base_settings.py    # Base configuration
│   │   │   ├── dev_settings.py     # Development settings
│   │   │   └── prod_settings.py    # Production settings
│   │   ├── __init__.py             # Celery app initialization
│   │   ├── urls.py                 # URL routing with prefix support
│   │   ├── wsgi.py                 # WSGI configuration
│   │   ├── asgi.py                 # ASGI configuration
│   │   └── celery.py               # Celery configuration
│   ├── apps/                       # Custom Django apps
│   │   ├── __init__.py
│   │   └── common/                 # Shared utilities and models
│   │       ├── __init__.py
│   │       ├── admin.py
│   │       ├── apps.py
│   │       ├── models.py           # Base models and mixins
│   │       ├── filters.py          # DRF filter classes
│   │       ├── permissions.py      # Custom permission classes
│   │       ├── pagination.py       # Custom pagination
│   │       ├── tests.py
│   │       └── views.py
│   └── configurations.py           # Environment variables configuration
├── middlewares/                    # Custom middleware
│   ├── __init__.py
│   ├── user_middleware.py          # Current user tracking
│   └── response_middleware.py      # API response standardization
├── templates/                      # Django templates
│   └── email_templates/            # Email templates
├── static/                         # Static files (CSS, JS, Images)
├── media/                          # User uploaded files
├── logs/                           # Application logs
├── venv/                           # Python virtual environment
├── manage.py                       # Django management script
├── requirements.txt                # Python dependencies
├── .env                            # Environment variables (created)
├── .env.sample                     # Environment variables template
├── deploy.sh                       # Production deployment script
└── .gitignore                      # Git ignore rules
```

## 🔧 Key Components Explained

### Settings Architecture

The project uses a modular settings approach:

- **`base_settings.py`**: Contains all common settings shared across environments
- **`dev_settings.py`**: Development-specific settings (SQLite, console email backend)
- **`prod_settings.py`**: Production settings (PostgreSQL, real email backend)
- **`configurations.py`**: Centralizes environment variable loading using python-decouple

### Custom Middleware

#### 1. **User Middleware (`user_middleware.py`)**
```python
# Provides thread-local user access throughout the application
from middlewares.user_middleware import get_current_user

# Use anywhere in your code to get the current user
current_user = get_current_user()
```

**Use Cases**:
- Automatic audit logging (who created/modified records)
- User-specific business logic in models or utilities
- Tracking user actions across the application

#### 2. **Response Middleware (`response_middleware.py`)**
Standardizes all API responses to follow this format:
```json
{
    "response_status": "success|error",
    "response_description": "Human readable message",
    "response_data": { ... }
}
```

**Features**:
- Automatically handles validation errors (400)
- Standardizes permission errors (403)
- Converts all responses to consistent format
- Maintains original status codes

### Common App (`apps/common/`)

A shared utilities app that provides reusable components:

#### **Models (`models.py`)**
- **`BaseModel`**: Abstract model with auto-generated IDs and timestamps
- **`TimestampMixin`**: Adds created_at/updated_at fields
- **`SoftDeleteMixin`**: Adds soft delete functionality
- **`StatusChoices`**: Common status options for models
- **`CommonSettings`**: Key-value settings storage

```python
# Example usage
from your_project.apps.common.models import BaseModel, TimestampMixin

class YourModel(BaseModel, TimestampMixin):
    name = models.CharField(max_length=100)
    # Automatically gets: id, created_at, updated_at
```

#### **Permissions (`permissions.py`)**
Pre-built permission classes:
- **`IsOwnerOrReadOnly`**: Owner can modify, others read-only
- **`IsAdminOrReadOnly`**: Admin can modify, others read-only
- **`IsSuperUserOnly`**: Superuser access only
- **`DynamicPermission`**: Action-based permissions

```python
# Example usage in views
from your_project.apps.common.permissions import IsOwnerOrReadOnly

class YourViewSet(ModelViewSet):
    permission_classes = [IsOwnerOrReadOnly]
```

#### **Filters (`filters.py`)**
Reusable filter classes for DRF:
- **`BaseFilterSet`**: Common date range and search filters
- **`DateRangeFilter`**: Generic date filtering
- **`StatusFilter`**: Status-based filtering

#### **Pagination (`pagination.py`)**
- **`GenericPagination`**: Standardized pagination with custom response format

### Environment Configuration

The script creates two environment files:

#### **`.env`** (Working environment)
Contains actual values for development, with sensitive values empty:
```env
DEBUG=True
SECRET_KEY=django-insecure-change-this-in-production-#@$%^&*()
DATABASE_URL=  # Empty = uses SQLite
STRIPE_SECRET_KEY=  # Add your keys
```

#### **`.env.sample`** (Template)
Template file showing all available configuration options with example values.

## 🔐 Security Features

- **Environment-based configuration**: Sensitive settings in environment variables
- **CORS protection**: Pre-configured CORS headers
- **CSRF protection**: Enabled with proper token handling
- **JWT Authentication**: Secure token-based authentication
- **SQL Injection protection**: Django ORM prevents SQL injection
- **XSS Protection**: Django's built-in XSS protection

## 📊 API Documentation

The script configures automatic API documentation:

- **Redoc Documentation**: Served at root URL (`/`)
- **OpenAPI Schema**: Available at `/api/schema/`
- **Interactive**: Try API endpoints directly from the documentation

## 🚀 Deployment

The script includes a production deployment script (`deploy.sh`) for Ubuntu servers:

```bash
# Update deployment script with your details
nano deploy.sh

# Run deployment
./deploy.sh
```

**Deployment Features**:
- Automatic dependency installation
- Database migrations
- Static file collection
- Service restarts (Gunicorn, Nginx)
- Redis installation and configuration

## 📦 Included Packages

### Core Framework
- **Django 5.2.2**: Main web framework
- **djangorestframework**: REST API development
- **djangorestframework-simplejwt**: JWT authentication

### Documentation
- **drf-spectacular**: OpenAPI schema generation
- **PyYAML**: YAML parsing for OpenAPI

### Database & Caching
- **psycopg2-binary**: PostgreSQL adapter
- **dj-database-url**: Database URL parsing
- **redis**: Redis client
- **django-redis**: Django Redis integration

### Authentication & Social
- **djoser**: Authentication endpoints
- **social-auth-app-django**: Social authentication
- **social-auth-core**: Social auth core

### File Storage & Processing
- **cloudinary**: Cloud media storage
- **django-cloudinary-storage**: Django Cloudinary integration
- **Pillow**: Image processing

### Background Tasks
- **celery**: Distributed task queue
- **kombu**: Celery message transport
- **billiard**: Celery process pool

### Payments & External Services
- **stripe**: Payment processing
- **requests**: HTTP client library
- **google-auth**: Google authentication

### Utilities
- **python-decouple**: Environment variable management
- **django-filter**: Advanced filtering
- **django-cors-headers**: CORS handling

## 🛠 Customization

### Adding New Apps

```bash
# Activate virtual environment
source venv/bin/activate

# Create new app in apps directory
python manage.py startapp your_app_name your_project_name/apps/your_app_name

# Add to INSTALLED_APPS in base_settings.py
'your_project_name.apps.your_app_name',
```

### Environment Variables

Add new environment variables in three places:

1. **`configurations.py`**: Add the configuration loading
```python
NEW_SETTING = config('NEW_SETTING', default='default_value')
```

2. **`base_settings.py`**: Import and use the setting
```python
from your_project.configurations import NEW_SETTING
```

3. **`.env` and `.env.sample`**: Add the variable

### Custom Middleware

Add custom middleware to the `middlewares/` directory and register in `MIDDLEWARE` setting.

## 🐛 Troubleshooting

### Common Issues

1. **Permission Denied**:
   ```bash
   chmod +x start_django.sh
   ```

2. **Python Version Issues**:
   ```bash
   python3 --version  # Ensure Python 3.8+
   ```

3. **Virtual Environment Issues**:
   ```bash
   # Manually activate if needed
   source venv/bin/activate
   ```

4. **Package Installation Failures**:
   ```bash
   # Update pip
   pip install --upgrade pip
   
   # Install packages individually if needed
   pip install Django==5.2.2
   ```

### Environment Variables Not Loading

1. Check `.env` file exists in project root
2. Verify `python-decouple` is installed
3. Ensure no syntax errors in `.env` file

### Database Issues

1. **SQLite (Development)**: Should work out of the box
2. **PostgreSQL (Production)**: Ensure PostgreSQL is installed and configured

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/NnaemekaAlgorithim/start_django_script/issues)
- **Documentation**: This README
- **Django Documentation**: https://docs.djangoproject.com/

## 🎯 Next Steps After Setup

1. **Configure Environment**: Update `.env` with your specific values
2. **Create Superuser**: Run `python manage.py createsuperuser`
3. **Add Your Apps**: Create new Django apps for your specific features
4. **Configure Social Auth**: Set up Google/Facebook OAuth if needed
5. **Set up Media Storage**: Configure Cloudinary for file uploads
6. **Deploy**: Use the included `deploy.sh` script for production deployment

---

**Happy coding!** 🚀