### Set up virtual environment

Install virtual environment:
```
$ pip3 install virtualenv
```
activate virtualenv:
```
$ source venv/bin/activate
(venv) $
```
__WhiteNoise__:
Radically simplified static file serving for Python web apps

With a couple of lines of config WhiteNoise allows your web app to serve its own static files, making it a self-contained unit that can be deployed anywhere without relying on nginx, Amazon S3 or any other external service. (Especially useful on Heroku, OpenShift and other PaaS providers.)

- add this line to your settings.py:
```
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
```
