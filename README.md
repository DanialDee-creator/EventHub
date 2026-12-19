# EventHub Backend (Django 5.x + DRF)

## Windows / PowerShell setup

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python manage.py makemigrations accounts events
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

If activation is blocked: `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`

Admin: http://127.0.0.1:8000/admin/

Create a Category in admin, then create an Event. The organizer is a user account. Register another user with the registration endpoint if you need an attendee.

## API

| Method | URL | Purpose |
|---|---|---|
| GET | `/api/events/` | List |
| POST | `/api/events/` | Create |
| GET | `/api/events/1/` | Retrieve |
| PUT/PATCH | `/api/events/1/` | Update |
| DELETE | `/api/events/1/` | Delete |
| GET | `/api/categories/` | List categories |
| POST | `/api/accounts/register/` | Register email user |
| GET | `/api/events/?category__slug=webdev` | Filter category |
| GET | `/api/events/?price__lt=50` | Filter price |
| GET | `/api/events/?search=python` | Search |
| GET | `/api/events/active/` | Active events with related details |
| GET | `/api/events/affordable-or-webdev/` | Price under 50 OR webdev |
| GET | `/api/events/over-capacity/` | Attendees exceed capacity |

## Example event JSON

Use existing database IDs for `category` and `organizer`:

```json
{
  "title": "Django API Workshop",
  "description": "Build REST APIs with Django REST Framework.",
  "category": 1,
  "organizer": 1,
  "start_at": "2027-02-10T09:00:00+07:00",
  "end_at": "2027-02-10T16:00:00+07:00",
  "location": "Bangkok",
  "price": "35.00",
  "max_capacity": 50,
  "attendees": [],
  "is_active": true
}
```

## Task 3 explanation

`select_related("category", "organizer")` joins foreign-key records; `prefetch_related("attendees")` batches the many-to-many attendee query. `Q(price__lt=50) | Q(category__slug="webdev")` expresses the required OR. `Count("attendees", distinct=True)` counts attendees, and `F("max_capacity")` compares that count to the capacity field in SQL.

Shell checks:

```python
from events.models import Event
Event.objects.active_with_details()
Event.objects.affordable_or_webdev()
Event.objects.over_capacity()
```

## Postman and GitHub submission

Import `EventHub_API_Tests.postman_collection.json`. Set `base_url` to `http://127.0.0.1:8000`. Create a category and an event first; adjust collection IDs if your database IDs differ. Expected statuses: GET/PUT/PATCH 200, POST 201, DELETE 204, invalid data 400, missing object 404.

Git commands:

```powershell
git init
git add .
git commit -m "Build EventHub Django REST backend"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/EventHub.git
git push -u origin main
```

Create the public GitHub repository first and replace the remote URL. For the PDF report, capture actual screenshots of `accounts/models.py`, `events/models.py`, `events/serializers.py`, `events/views.py`, `events/urls.py`, `eventhub/urls.py`, plus actual Postman responses. Save as `<StudentID>_midterm_practical.pdf`.

## Practical/security note

This starter keeps permissions open and uses SQLite so the CRUD endpoints are straightforward to test for the practical. Do not deploy it as-is. Production should use environment-based secrets, HTTPS, restricted permissions, a production database, and a token/JWT strategy if required. Email is the authentication identifier (`USERNAME_FIELD = "email"`).
