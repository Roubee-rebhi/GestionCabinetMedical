# Gestion des rendez-vous d'un cabinet médical

Étude de cas Django 5.2 LTS (UP Web, 2026-2027), classe 3A23.

## Applications
- **AccountApp** : `User` (hérite de `AbstractUser`), `Doctor` et `Patient` (héritent de `User`), `Specialty`.
- **AppointmentApp** : `Appointment` (rendez-vous entre un médecin et un patient).

## Installation
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Administration : http://127.0.0.1:8000/admin/
