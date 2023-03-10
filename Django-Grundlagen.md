[Home](Home)

## Installation

- virtual env sollte bereits erstellt und aktiviert sein
- Django, sowie Django stubs installieren (**sollte nach Einrichtung des venvs bereits vorhanden sein**)

```bash
pip install django django-stubs
```

- in den Ornder gehen, in dem sich die `manage.py` befindet
- Migrationen ausführen

```bash
python manage.py makemigrations
python manage.py migrate
```
- Webserver starten

```bash
python manage.py runserver
```

- Webserver mit anderem Port Starten

```bash
python manage.py runserver 7000
```
- zum abbrechen `strg + c`
- Superuser erstellen
```bash
python manage.py createsuperuser
```
