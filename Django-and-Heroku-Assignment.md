## 0. Setup: Install a virtual environment to develop with Django and Heroku.
### Installing Dependencies:
`sudo apt-get install`
* python-dev
* libpq-dev
* python3-pip
* python3-venv

### Creating Virtual Environment
Create venv:

     python3 –m venv venv

Start virtualenv

     source venv/bin/activate

Upgrade pip:

     (venv)$ pip install --upgrade pip

Install packages:

     (venv)$ pip install django

Check Django Version:

     (venv)$ which django-admin.py

## 1. Create a html file for the webpage, css for design, and javascript for functionality.
TIP: Get the webapp working locally using a IDE such as [Brackets](http://brackets.io/) to see the live site before staring Django the part.
Remember when implementing the google maps part you need the api key which you can get from [here](https://developers.google.com/maps/documentation/javascript/get-api-key)

Once you're finished, the webpage should look similar to [this demo](https://djangodemo1.herokuapp.com/)

## 2. Create a Django app with the existing working app above.
TIP: You can follow [this](https://www.youtube.com/playlist?list=PLQVvvaa0QuDeA05ZouE4OzDYLHY-XH-Nd) tutorial found on Youtube.

- Make sure all Python and Django versions are up to date.
- (Urls.py is different in Django 1.10)

## 3. Create the Heroku app once you can locally deploy with Django
Basically you will need to create 3 main files.
- /requirements.txt
- /runtime.txt
- /Procfile

Here are some good guides:

- https://devcenter.heroku.com/articles/deploying-python

- https://devcenter.heroku.com/articles/django-app-configuration

- https://simpleisbetterthancomplex.com/tutorial/2016/08/09/how-to-deploy-django-applications-on-heroku.html


Problems I ran into:

- Django App not working and giving me import errors.

  - Fix: Check the wgsi file and make sure all dependencies are also installed.

- Heroku app was not deploying. Forgot to install whitenoise and caused a error. Errors will prevent you from deploying.

#### Django and Heroku deployment configuration guide
---
NOTE: If you successfully deploy to heroku, you may ignore this section. Many new members might have problems with the deployment to heroku. So, this is a guide to help you figure out what is wrong with your deployment settings.

This guide was developed based on [this youtube video](https://www.youtube.com/watch?v=8Qcqh0jl5YU&t=490s) and [Heroku documentation](https://devcenter.heroku.com/articles/deploying-python#deployment-of-python-applications).

Deployment challenges:

You need to focus on how your files are organized and how you are routing to each of the necessary files in your `settings.py`

##### 1. Log in to heroku
to log in simply
```
heroku login: <your Heroku user name>
```

to specify the name of your app. your app will be created under *your_app_name.herokuapp.com*
```
heroku create: <your_app_name>
```
