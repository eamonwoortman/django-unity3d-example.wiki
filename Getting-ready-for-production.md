### Getting ready for production

This project is using the Django debug server by default. In order to get ready for production, a few things need to be done.

### Configuration
The first thing you have to do is to disable the debug mode in the settings.py file.
So open settings.py, find the line `Debug = True` and set it to False.
This will set the server mode to production. 

*NOTE: Django's production server does  NOT serve the static(css, js, ..) or media files(uploads and such), this means you have to serve the files yourself.*

### Serving the static and media files
In order to get the website working you need to run it as a WSGI application. One way of doing this is to run Apache with mod_wsgi. Information on this topic can be found at Django's [documentation website](https://docs.djangoproject.com/en/1.7/howto/deployment/wsgi/modwsgi/)


