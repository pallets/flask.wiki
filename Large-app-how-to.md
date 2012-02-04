This document is an attempt to describe the first step of a large project structure with flask and some basic modules:

* SQLAlchemy
* WTF (What The Form)

Please feel free to fix and add you own tips.

# Installation

## Flask
[http://flask.pocoo.org/docs/installation/](Flask Installation)
I recommend using virtual env: easy and allow multiple environment on the same machine and doesn't even require you to have super user right on the machine (as the libs are localy installed).



## Flask-SQLAlchemy
SQL provide an easy and advanced way to serialize your object to different type of relational database. In your virutal env, install SQLAlchemy from pip:

    pip install flask-sqlalchemy

[http://packages.python.org/Flask-SQLAlchemy/](More here about SQL Alchemy flask package)

## Flask-WTF
WTF (What the Form) Provides a easy way to handle user's data submission.

    pip install Flask-WTF

[http://packages.python.org/Flask-WTF/](More here about What The Form flask package)

# Overview
Ok, so from now, we should have all the libs ready. Here the folder structures:

    config.py
    run.py
    shell.py 
    app.db
    app/__init__.py
    app/constants.py
    app/static/

For every module (or sub app... ) well have this file structure (here for the users module)

    app/users/__init__.py
    app/users/views.py
    app/users/forms.py
    app/users/constants.py
    app/users/models.py
    app/users/decorators.py

for every module that need templating (jinja) we store those in the templates folder + module directory.

    app/templates/404.html
    app/templates/users/login.html
    app/templates/users/register.html
    ...

for the static file you should serve them with a dedicated http server, but being in at a dev stage, we'll let flask serve them. Flask will automagically serve static files from this static folder. If you want to use another folder... you can read about that here: http://flask.pocoo.org/docs/api/#application-object 

    app/static/js/main.js
    app/static/css/reset.css
    app/static/img/header.png

We'll create 4 modules, a user module (manage user's registration, login, password lost, profile edit and maybe Third party Login/Registration) an emails module intended to be used by a queuing server, and a posts and comments modules

## Config
`run.py` will be used to launch the web server.

    from tol import app
    app.run(debug=True)

`shell.py` will allow you to get a console and enter commands within your flask environment. Maybe not as nice as debugging with pdb, but always usefull (when you will initialize your database)

    #!/usr/bin/env python
    import os
    import readline
    from pprint import pprint

    from flask import *
    from app import *

    os.environ['PYTHONINSPECT'] = 'True'

`config.py` will be storing all the module configurations. Here, the database is setup to use SQLite, because it's a very convenient dev env database. Most likely `config.py` won't be a part of your repository and will be different on your test and production servers.

    import os
    _basedir = os.path.abspath(os.path.dirname(__file__))

    DEBUG = False

    ADMINS = frozenset(['youremail@yourdomain.com'])
    SECRET_KEY = 'SecretKeyForSessionSigning'

    SQLALCHEMY_DATABASE_URI = 'sqlite:///' + os.path.join(_basedir, 'app.db')
    DATABASE_CONNECT_OPTIONS = {}

    THREADS_PER_PAGE = 8

    CSRF_ENABLED=True
    CSRF_SESSION_KEY="somethingimpossibletoguess"

    RECAPTCHA_USE_SSL = False
    RECAPTCHA_PUBLIC_KEY = 'blahblahblahblahblahblahblahblahblah'
    RECAPTCHA_PRIVATE_KEY = 'blahblahblahblahblahblahprivate'
    RECAPTCHA_OPTIONS = {'theme': 'white'}

    del os

* `_basedir` is a trick for you to get the folder where the script runs
* `DEBUG` indicate that it is a dev environment, you'll get the very helpful error page from flask when an error occur.
* `SECRET_KEY` will be use to sign the cookies. Change it and all your user will have to login again.
* `ADMINS`
* `SQLALCHEMY_DATABASE_URI` and `DATABASE_CONNECT_OPTIONS` are SQLAlchemy connection options (hard to guess )
* `THREAD_PAGE` my understanding was 2/core... might be wrong :)
* `CSRF_ENABLED` `CSRF_SESSION_KEY` is protecting against form post fraud
* WTF comes with REPCAPTCHA field ready to use... just need to go to repcatcha website and get your public and private key.

## First module
We'll start with the users modules. In order, we'll define the models, the constants linked to this model, the form and finally the first view and it's template.

### First model (and it's constants.py)
The `models.py`

    from app import db
    from app.users import constants as USER

    class User(db.Model):

        __tablename__ = 'users_user'
        id = db.Column(db.Integer, primary_key=True)
        name = db.Column(db.String(50), unique=True)
        email = db.Column(db.String(120), unique=True)
        password = db.Column(db.String(20))
        role = db.Column(db.SmallInteger, default=USER.USER)
        status = db.Column(db.SmallInteger, default=USER.NEW)

        def __init__(self, name=None, email=None, password=None):
          self.name = name
          self.email = email
          self.password = password

        def getStatus(self):
          return USER.STATUS[self.status]

        def getRole(self):
          return USER.ROLE[self.role]

        def __repr__(self):
            return '<User %r>' % (self.name)

and it's constants in the `constants.py` file:

    # User role
    ADMIN = 0
    STAFF = 1
    USER = 2
    ROLE = {
      ADMIN: 'admin',
      STAFF: 'staff',
      USER: 'user',
    }

    # user status
    INACTIVE = 0
    NEW = 1
    ACTIVE = 2
    STATUS = {
      INACTIVE: 'inactive',
      NEW: 'new',
      ACTIVE: 'active',
    }

First about the constants file, I like to have my constants their  own file and inside my module for 2 main reasons. Your constants will probably be used in your models, forms and views. The second reason is that it's a better organization for you to find them. Also, importing your constants as the module in uppercase indicate the constant type and the module name (like USER for users.constants) will avoid you name conflicts. 

### First form

Now that we've done our object model, time to build the form that goes with it. We'll start with a registration form. The form will request the user's name, email and password. We'll use validators to ensure the user submitted correct values. Finally, a Repcaptcha field (provided by flask) will avoid machine registration. Just in case you plan on having Term of Service, I added a BooleanField called accept_tos. Since this field is required, the user will have to check the checkbox generated by this field on the box.

    from flaskext.wtf import Form, TextField, PasswordField, BooleanField, RecaptchaField
    from flaskext.wtf import Required, Email, EqualTo

    class RegisterForm(Form):
      name = TextField('NickName', [Required()])
      email = TextField('Email address', [Required(), Email()])
      password = PasswordField('Password', [Required()])
      confirm = PasswordField('Repeat Password', [
          Required(),
          EqualTo('confirm', message='Passwords must match')
          ])
      accept_tos = BooleanField('I accept the TOS', [Required()])
      repcaptcha = RecaptchaField()

The first parameters for the field is the label we'll want to display for the field. For example the name field will be labelled as NickName on the form. For the password fields, another useful validator got used here, EqualTo, it compares the data contained in the current field with the data of the other specified field.

Form more details of what can be done with WTF check [http://wtforms.simplecodes.com/docs/dev/]

### First view 

The view is where we'll declare our Blueprint. Using url_prefix will prefix every url you set using route. A nice feature from WTF-Flask is the form.validate_on_submit: it check that the current request is POST and that the form validates.

    from flask import Blueprint, request, render_template, flash, g, session, redirect, url_for
    from werkzeug import check_password_hash, generate_password_hash

    from app import db
    from app.users.forms import RegisterForm
    from app.users.models import User

    mod = Blueprint('user', __name__, url_prefix='/users')

    @mod.route('/me/')
    def home():
      # dummy view just displaying hello
      return "Hello"

    @mod.route('/register/', methods=['GET', 'POST'])
    def register():
      form = RegisterForm(request.form)
      if form.validate_on_submit():
        # create a user instance not yet stored in the database
        user = User(form.name.data, form.email.data, \
          generate_password_hash(form.password.data))
        # Insert the record in our database and commit it
        db.session.add(user)
        db.session.commit()

        # Log user in, as user know has an id
        session['user_id'] = user.id

        # flash will had a message to be displayed to the user
        flash('Thanks for registering')
        # redirect user to the 'home' method of the user module.
        return redirect(url_for('user.home'))
      return render_template("users/register.html", form=form)

## First template

Jinja is integrated within Flask. One of the great feature of Jinja is the inheritance and the logic available (conditional structure, loop, context modification...). We'll create a `base.html` template from which we'll inherit from on each of our template. You can even have more than 1 inheritance (like having your template inheriting from twocolumn.html template which itself inherit from main.html)

    <html>
      <head>
        <title>{% block title %}My Site{% endblock %}</title>
        {% block css %}
        <link rel="stylesheet" href="/static/css/reset-min.css" />
        <link rel="stylesheet" href="/static/css/main.css" />
        {% endblock %}
        {% block script %}
        <script src="src="/static/js/main.js" type="text/javascript"></script>
        {% endblock %}
      </head>
      <body>
        <div id="header>{% block header %}{% endblock%}</div>
        <div id="content>{% block content %}{% endblock%}</div>
        <div id="footer>{% block footer %}{% endblock%}</div>
      </body>
    </html>

Now we won't have to redefine our html structure anymore, and any modification done on `base.py` will be visible on all your child templates. Here is the `/app/templates/users/register.html` template (It's a good habit to use the view name to for the template file name).

    {% extends "base.html" %}
    {% block content %}
      {% from "forms/macros.html" import render_field %}
      <form method="POST" action="." class="form">
        {{ form.csrf }}
        {{ render_field(form.name, class="input text") }}
        {{ render_field(form.email, class="input text") }}
        {{ render_field(form.password, class="input text") }}
        {{ render_field(form.confirm, class="input text") }}
        {{ render_field(form.accept_tos, class="input checkbox") }}
        <label>Repcaptcha</label>
        {{ form.repcaptcha }}
        <input type="submit" value="Register" class="button green">
      </form>
      <a href="{{ url_for('restaurant.register') }}">Register a restaurant</a>
    {% endblock %}

This template will use a macro to automate the construction of html fields. This macro will be stored in `/app/forms/macros.html` (since this macro will be called in different module, we'll store it in a separated file).

    {% macro render_field(field) %}
        <div class="form_field">
        {{ field.label(class="label") }}
        {% if field.errors %}
            {% set css_class = 'has_error ' + kwargs.pop('class', '') %}
            {{ field(class=css_class, **kwargs) }}
            <ul class="errors">{% for error in field.errors %}<li>{{ error|e }}</li>{% endfor %}</ul>
        {% else %}
            {{ field(**kwargs) }}
        {% endif %}
        </div>
    {% endmacro %}


 
## Settings up the app

Here is the `/app/__init__.py` 


    from flask import Flask, render_template
    from flaskext.sqlalchemy import SQLAlchemy

    app = Flask(__name__)
    app.config.from_object('config')

    db = SQLAlchemy(app)

    @app.errorhandler(404)
    def not_found(error):
        return render_template('404.html'), 404

    from app.users.views import mod as usersModule

    app.register_blueprint(usersModule)

