# User Types

1. Lurkers: those who are not logged in can see all content that is not hidden behind a verification block
2. Authenticated users: A user who has registered for the service and logged in. Contend for all logged in users are hidden behind the following 
'''Python 
{% if request.user.is_authenticated %}
# content for the specific logged in user provided by the request
{% endif %}
'''

'''Python 
{% if request.user.is_authenticated and request.user.is_staff %}
# content for the specific logged in super user admin
{% endif %}
'''

