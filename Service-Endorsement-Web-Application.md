## Build Your Development Environment:

### Prerequisites: A Python installation (2.7 or greater), pip or easy_install, git
### Step-by-step:
  If you don't have it already, install virtualenv:
     `$ pip install virtualenv`
  If you don't have pip, you may be able to:
     `$ easy_install virtualenv`

  1. Checkout the master branch of the project repository into your service-endorsement directory:

     >$ `git clone git@github.com:uw-it-aca/service-endorsement.git` OR 
     >             `https://github.com/uw-it-aca/service-endorsement.git`

  2. Make your service-endorsement directory into a virtualenv:
     >$ `virtualenv service-endorsement` 

  3. Activate your virtualenv:
     >$ `cd service-endorsement`

     >$ `source bin/activate`

  4. Install required Python packages with pip:
     >$ `pip install -r requirements.txt`

     If you receive errors with the above, ensure you have 
     lib32z1-dev, libxslt1-dev, libxml2-dev, and python-dev installed. 

  5. Create a django project in service-endorsement directory:
     >$ `django-admin.py startproject project .`
  
     That '.' at the end is important!

  6. Modify at least the following settings in project/settings.py:
     Add to your INSTALLED_APPS: 
     > `'south', `

     > `'compressor',`

     > `'restclients',`

     > `'templatetag_handlebars',`

     > `'service-endorsement',`
     
     > `'userservice',`

     > `'django_client_logger',`

     > `'supporttools'`

     Add to your MIDDLEWARE_CLASSES:
     >`'userservice.user.UserServiceMiddleware',`

     Add to TEMPLATE_CONTEXT_PROCESSORS (may not exist in current django versions, so entire list):
     >  `TEMPLATE_CONTEXT_PROCESSORS = (`

     >  `'django.contrib.auth.context_processors.auth',`

     >  `'django.core.context_processors.debug',`

     >  `'django.core.context_processors.i18n',`

     >  `'django.core.context_processors.media',`

     >  `'django.core.context_processors.static',`

     >  `'django.core.context_processors.tz',`

     >  `'django.contrib.messages.context_processors.messages',`

     >  `'django.core.context_processors.request',`

     >  `'service-endorsement.context_processors.has_less_compiled'`

     >  `)`

    Add:
     > `AUTHZ_GROUP_BACKEND = 'authz_group.authz_implementation.all_ok.AllOK'`

     > `USERSERVICE_ADMIN_GROUP = ''`

     > `RESTCLIENTS_ADMIN_GROUP=''`

     > `RESTCLIENTS_SWS_USE_V5 = True`

     > `RESTCLIENTS_DAO_CACHE_CLASS='restclients.cache_implementation.NoCache'`
       
    Change TIME_ZONE to: 
     > TIME_ZONE = 'America/Los_Angeles'

  7. Update project/urls.py:
     > `from django.conf.urls import patterns, include, url`
     >
     > `urlpatterns = patterns('',`

     >     `url(r'^support', include('userservice.urls')),`

     >     `url(r'^restclients', include('restclients.urls')),`

     >     `url(r'^logging/', include('django_client_logger.urls')),`

     >     `url(r'^support/', include('supporttools.urls')),`

     >     `url(r'^', include('service-endorsement.urls'))`

     > `)`

  8. Set up the database
     >$ `python manage.py syncdb`
     >$ `python manage.py migrate`

  9. Run your development server:
     >$ `python manage.py runserver 0.0.0.0:<your port>`
 