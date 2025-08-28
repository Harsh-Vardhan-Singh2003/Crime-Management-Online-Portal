# Crime-Management-Online-Portal-in-Django-Jquery-and-Bootstrap
An online complaint registration system for the crime related incidents that happened with you. 

# Setup

1. Clone repo: git clone https://github.com/USERNAME/REPO_NAME.git
2. Create virtual environment:
   python -m venv venv
3. Activate venv:
   - Windows CMD: venv\Scripts\activate.bat
   - PowerShell: venv\Scripts\Activate.ps1
4. Install dependencies: pip install -r requirements.txt
5. Run migrations: python manage.py migrate
6. Run server: python manage.py runserver


Browser access:

Main site: http://127.0.0.1:8000/

Admin panel: http://127.0.0.1:8000/admin/



URL Structure (urls.py)

/ → Home page
/accounts/register/ → User registration
/accounts/login/ → User login
/accounts/dashboard/ → User dashboard
/admin/ → Admin panel
/static/... → Static files
/media/... → Uploaded images/files