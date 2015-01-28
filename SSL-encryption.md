When using a back-end in a live enviroment, SSL encryption is recommended. We added the [django-sslserver](https://github.com/teddziuba/django-sslserver) module, so we can easily setup our SSL connection. For more information on how the setup this module, see the [readme](https://github.com/teddziuba/django-sslserver).

Because our Django project is in DEBUG mode by default, the SSL encryption is turned off. When turning off DEBUG mode, the SSL encryption is enabled.

If you do not wish to have SSL encryption, you can delete the django-sslserver module. Be sure to delete the `ssl-server` entry from the `INSTALLED_APPS` part of the `settings.py` in the Django project. This however is not recommended.