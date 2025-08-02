# 🍽️ Bite.AI - AI-Powered Food Discovery Platform

Welcome to Bite.AI, an intelligent food discovery platform that uses AI to enhance your dining experience!

## 🌟 Features

- **AI-Powered Food Categorization**: Smart food recognition and categorization
- **Personalized Recommendations**: Tailored food suggestions based on user preferences
- **Restaurant Details**: Detailed information about restaurants and their offerings
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **User Authentication**: Secure login and signup functionality

## 🛠️ Tech Stack

- **Backend**: Django 4.2.6
- **Frontend**: TailwindCSS
- **Database**: SQLite3
- **Authentication**: Django Auth System
- **Static Files**: WhiteNoise
- **Environment Management**: python-dotenv

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- Git
- pip (Python package manager)

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Bite.AI.git
   cd Bite.AI
   ```

2. **Create and activate virtual environment**
   ```bash
   python -m venv venv
   
   # Windows
   .\venv\Scripts\activate
   
   # Linux/MacOS
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Create .env file**
   ```env
   SECRET_KEY=your_secret_key_here
   DEBUG=True
   ALLOWED_HOSTS=localhost 127.0.0.1
   ```

5. **Run migrations**
   ```bash
   python manage.py migrate
   ```

6. **Create superuser (admin)**
   ```bash
   python manage.py createsuperuser
   ```

7. **Start development server**
   ```bash
   python manage.py runserver
   ```

## 📁 Project Structure

```
Bite.AI/
├── project1/              # Main project directory
│   ├── settings.py        # Project settings
│   ├── urls.py           # Main URL configuration
│   └── wsgi.py           # WSGI configuration
├── test1/                 # Main application
│   ├── templates/        # HTML templates
│   │   ├── base.html    # Base template
│   │   ├── ai.html      # AI interface
│   │   └── navbar.html  # Navigation component
│   ├── models.py        # Database models
│   ├── views.py         # View controllers
│   └── urls.py          # Application URLs
├── media/               # User uploaded files
├── staticfiles/        # Static files
├── manage.py           # Django management script
└── requirements.txt    # Project dependencies
```

## 🔒 Environment Variables

Required environment variables:
- `SECRET_KEY`: Django secret key
- `DEBUG`: Debug mode (True/False)
- `ALLOWED_HOSTS`: List of allowed hosts

## 🌐 API Routes

- `/`: Home page
- `/bite/`: AI interface
- `/login/`: User login
- `/signup/`: User registration
- `/logout/`: User logout
- `/restaurant/<id>/`: Restaurant details
- `/admin/`: Admin interface

## 📤 Deployment

To deploy this project to GitHub:

```bash
# Initialize git repository
git init

# Add all files to git
git add .

# Commit the changes
git commit -m "Initial commit"

# Add remote repository
git remote add origin https://github.com/YOUR_USERNAME/Bite.AI.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## 👥 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details

## 🤝 Support

For support, email support@bite.ai or join our Slack channel.

## 🙏 Acknowledgments

- Django Framework
- TailwindCSS
- All contributors who helped evolve this project

---
Made with ❤️ by the Bite.AI Team
