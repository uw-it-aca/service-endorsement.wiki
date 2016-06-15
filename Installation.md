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

  2. From within the new service-endorsement directory, switch to develop branch 
     > $ `git checkout develop` 

  3. Make your service-endorsement directory into a virtualenv:
     >$ `virtualenv service-endorsement` 

  4. Activate your virtualenv:
     >$ `cd service-endorsement`

     >$ `source bin/activate`

  5. Install required Python packages with pip:
     >$ `pip install -r requirements.txt`

  6. Create a django project in service-endorsement directory:
     >$ `django-admin.py startproject project .`
  
     That '.' at the end is important!
    
     Make manage.py runable:
     >$ `chmod 755 manage.py`

  7. Modify at least the following settings in project/settings.py:
     Add to your INSTALLED_APPS: 
     
     > `'compressor',`

     > `'restclients',`

     > `'templatetag_handlebars',`

     > `'endorsement',` 

     > `'userservice',`

     > `'django_client_logger',`

     > `'supporttools'`
   
    Add:
    > `DEFAULT_INDEX_TABLESPACE = ''`

    > `MIGRATION_MODULES = {`
    > `   'endorsement': 'endorsement.migrations'`
    > `}`


    MIDDLEWARE_CLASSES  = [
     
    ...
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    > `'django.contrib.auth.middleware.PersistentRemoteUserMiddleware',`
    'django.contrib.auth.middleware.SessionAuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    >`'django_mobileesp.middleware.UserAgentDetectionMiddleware',`
    >`'userservice.user.UserServiceMiddleware',`
   ]

   AUTHENTICATION_BACKENDS = [

   > `'django.contrib.auth.backends.RemoteUserBackend',`
   > `'django.contrib.auth.backends.ModelBackend',`

   ]


   Add to TEMPLATES,  'context_processors': [
   >
 
   > `          'supporttools.context_processors.supportools_globals',`

   > `           'endorsement.context_processors.has_less_compiled'`
 
  >
   ]

    Add:

     > `AUTHZ_GROUP_BACKEND = 'authz_group.authz_implementation.all_ok.AllOK'`

     > `USERSERVICE_ADMIN_GROUP = ''`

     > `RESTCLIENTS_ADMIN_GROUP=''`

     > `RESTCLIENTS_DAO_CACHE_CLASS='restclients.cache_implementation.NoCache'`
       
    Change: 
     > TIME_ZONE = 'America/Los_Angeles'

     > `USE_TZ = True`

     > `MEDIA_URL = 'http://ipe.cac.washington.edu:your-port/media/'`

     > `STATIC_URL = 'http://ipe.cac.washington.edu:your-port/static/'`


  8. Update project/urls.py:
     
     >`from django.conf.urls import include, url`

     > `urlpatterns = [`

     >     `url(r'^support', include('userservice.urls')),`

     >     `url(r'^restclients', include('restclients.urls')),`

     >     `url(r'^logging/', include('django_client_logger.urls')),`

     >     `url(r'^support/', include('supporttools.urls')),`

     >     `url(r'^', include('endorsement.urls')),`

     > `]`

  9. Set the environment variable
     >$ `export DJANGO_SETTINGS_MODULE=project.settings`

  10. Set up the database
     >$ `./manage.py migrate --run-syncdb`

     >$ `./manage.py migrate endorsement`

  10. Run your development server:
     >$ `export REMOTE_USER=jstaff`

     >$ `./manage.py runserver 0.0.0.0:<your port>`
 