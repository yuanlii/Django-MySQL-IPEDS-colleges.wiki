## Create superuser in Django
check out this [official documentation](https://docs.djangoproject.com/en/2.2/topics/auth/default/):
```
$ python manage.py createsuperuser --username=yuanli --email=yuanlii@umich.edu
```

## Create API
### Create Auth token for selected user in Django admin
First log in Django admin site, under `Auth Token`, select a user and add a new token. It will generate a key for you.

### Django REST framework

- access Django REST framework admin page: `http://localhost:8000/colleges/api/rest-auth/registration/`
- fill in the form and register, which will get a key in return
  - the key will then be used for access data via API, e.g., swagger, postman, etc.

### API CLI
- Swagger
- Postman



