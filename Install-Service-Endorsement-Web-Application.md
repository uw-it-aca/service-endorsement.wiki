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

  5. Create a django project in service-endorsement directory:
     >$ `django-admin.py startproject project .`
  
     That '.' at the end is important!

  6. Modify at least the following settings in project/settings.py:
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
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.locale.LocaleMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    > `'django.contrib.auth.middleware.PersistentRemoteUserMiddleware',`
    'django.contrib.auth.middleware.SessionAuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    'django_mobileesp.middleware.UserAgentDetectionMiddleware',
    >`'userservice.user.UserServiceMiddleware',`
   ]

   TEMPLATES = [
     {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.core.context_processors.i18n',
                'django.core.context_processors.media',
                'django.core.context_processors.static',
                'django.core.context_processors.tz',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'supporttools.context_processors.supportools_globals',
                'endorsement.context_processors.has_less_compiled'
            ],
        },
    },
]

    
     > `AUTHENTICATION_BACKENDS = [`
     > `'django.contrib.auth.backends.ModelBackend',`
     > `]`

    Add:
     > `AUTHZ_GROUP_BACKEND = 'authz_group.authz_implementation.all_ok.AllOK'`

     > `USERSERVICE_ADMIN_GROUP = ''`

     > `RESTCLIENTS_ADMIN_GROUP=''`

     > `RESTCLIENTS_DAO_CACHE_CLASS='restclients.cache_implementation.NoCache'`
       
    Change TIME_ZONE to: 
     > TIME_ZONE = 'America/Los_Angeles'

  7. Update project/urls.py:
     
     >`from django.conf.urls import include, url`

     > `urlpatterns = [`

     >     `url(r'^support', include('userservice.urls')),`

     >     `url(r'^restclients', include('restclients.urls')),`

     >     `url(r'^logging/', include('django_client_logger.urls')),`

     >     `url(r'^support/', include('supporttools.urls')),`

     >     `url(r'^', include('endorsement.urls')),`

     > `]`

  8. Set up the database
     >$ `python manage.py migrate --run-syncdb`

  9. Run your development server:
     >$ `python manage.py runserver 0.0.0.0:<your port>`
 