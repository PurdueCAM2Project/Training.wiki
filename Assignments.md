# Setup
Setup: Install a virtual environment to develop with Django and Heroku.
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

# I. Experience Django Project structure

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

### Configuration problems, tips, and guides
<hr>

It is recommended to check [this](https://github.com/PurdueCAM2Project/Training/wiki/Django-Heroku-direct-configuration-training) for a better understanding of Django projects config.

Problems occurred in the past:

- Django App not working and giving me import errors.

  - Fix: Check the wgsi file and make sure all dependencies are also installed.

- Heroku app was not deploying. Forgot to install whitenoise and caused a error. Errors will prevent you from deploying.

&nbsp;
&nbsp;
# II. Using Restful APIs
sample: [time-map](https://time-map7-1.herokuapp.com/) with additional content

API source: [ipstack.com](https://ipstack.com/)

General Overview:<br/>
part of the webUI team responsibility involved delivering products to the front end. These products often relied on API that ease the access to the providers' database. Thus, we use a lot of different APIs that were built in different ways. This is an introduction to you in using an API and deliver it to front end so you may have an exposure to how a Django project is structured.

Minimum Requirements:
- You have done the "Experience Django Project Structure" first assignment.
- display the following data: ```ip```, ```city```, ```capital```, ```native```
- Continue on the time-map site of the first assignment.

Useful tools: [postman API development environment](https://www.getpostman.com/).<br/>
&nbsp; &nbsp; &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;
 &nbsp; the postman is a very useful tool to test the response of an API.

 # III. Travis CI integration
 coming soon...

 # IV. API authentication
 coming soon...

 # V. Data encoding and decoding in Django project
 coming soon...

 # VI. Development workflow in Git
 coming soon...
