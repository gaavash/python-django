🐍 Django CRUD Blog Application

A simple and efficient CRUD (Create, Read, Update, Delete) web application built using Python and the Django framework. This project demonstrates the fundamentals of backend web development, database management, and dynamic content handling using Django’s MVT architecture.
The application allows users to create, view, update, and delete blog posts through a clean and structured interface.
🚀 Features
✅ Create new blog posts
📖 View all stored posts
✏️ Update existing posts
❌ Delete posts
🗄️ SQLite database integration
⚡ Django ORM for database operations
🧩 Modular Django app structure
🔐 Admin panel support
📂 Organized project architecture
📁 Project Structure
testPro/
│
├── blog/              # Main application
│   ├── migrations/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── views.py
│
├── mypro/             # Project settings
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│
├── posts/             # Stored files/posts
├── db.sqlite3         # Database
├── manage.py
🛠️ Technologies Used
Python
Django
HTML
CSS
SQLite
Django ORM
▶️ How to Run the Project
# Clone repository
git clone <repository-url>

# Navigate to project folder
cd testPro

# Install Django
pip install django

# Run migrations
python manage.py migrate

# Start server
python manage.py runserver
Open your browser and visit:
http://127.0.0.1:8000/
🎯 Learning Outcomes
Through this project, I learned:
Django project setup
CRUD operation implementation
Database modeling with Django ORM
URL routing and views
Template rendering
Backend development fundamentals
MVC/MVT architecture concepts
📌 Future Improvements
User authentication system
Search and filtering
Image upload support
REST API integration
Responsive frontend UI
Deployment to cloud platforms
