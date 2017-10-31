#Welcome to the beacon wiki!
### Getting started Guide
To get your system ready cd into the src folder (where manage.py is located)
```python
$ python manage.py makemigrations signups
$ python manage.py migrate
$ python manage.py runserver
```

You can now access the page in your browser via localhost:8000/ with the following extentions
- /    **API front end**
- home/    **landing page**
- accounts/register/    **registration page**
- profile/   **user's profile page**

### Accessing db from the terminal
We are using Sqlite for our local databases
Again, in the src folder (where manage.py is located)
```python
$ python manage.py dbshell
sqlite>
```

### Accessing db from the terminal
We are using Sqlite for our local databases
Again, in the src folder (where manage.py is located)
```python
$ python manage.py dbshell
sqlite>
```

### Superuser/admin login
- Username: dagan
- password: pass123

### Creating a page/view for Beacon
1. URL - Add the url of your page to skillshare/src/beacon_landing/urls.py
2. Model - Link the model to your soon to be created html page
3. HTML - Create the html page in in skillshare/static/templates/

### Creating the HTML page
#### Base.html
- This is the core flow/template of each every page
- Each page extends the base with {% extends 'base.html' %}
- The base contains the navbar, a jumbotron block, a content block, and footer

#### Entering content to jumbotron or content block
```python
{% block jumbotron %}
# Enter Html text which will be entered into the jumbotron
{% end block %}
```
```python
{% block content %}
# Enter Html text which will be entered into the content
{% end block %}
```

#### Registered user content
To add information which is either user specific or only for logged in users, please include the CSRF token
```python
{% csrf_token %}
```
To add user specific information
```python
# information shown to any user

{% if not request.user.is_authenticated %}

# information shown to not logged in users

{% endif %}
{% if request.user.is_authenticated %}

# information only shown to logged in users

{% endif %}
# information shown to any user
```

#### gather information from database
simply access information using request (view this in skillshare/src/signups/views.py)
```python
request.user
request.user.first_name
```