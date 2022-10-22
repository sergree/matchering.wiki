This page tells about our **[Matchering WEB](https://github.com/sergree/matchering-web)**.

Being designed and optimized for home and in-house use, it is not suitable for public use in terms of security and scalability. This is a list of reasons (which we were able to find) why you should not host this app on the Internet:

> _Django, SQLite, Redis and Matchering 2.0 worker are all in the same container._

Yes, this is a Docker anti-pattern, but it is made for the convenience of the app's end user, not the developers.

> _Non-scalable SQLite is used._

This is done to reduce resource consumption on the end user's computer, so as not to run a separate service for the database, such as PostgreSQL.

> _Static files are served by Django, Django DEBUG = True, [production web servers](https://docs.djangoproject.com/en/3.0/howto/deployment/) are not used._

This is also done for the convenience of the end user, so as not to mess with Docker Compose.

> _[Django deployment checklist](https://docs.djangoproject.com/en/3.0/howto/deployment/checklist/) failed. All Django MIDDLEWARE and unused INSTALLED_APPS are removed from the settings.py._

See above. The reasons are the same.

***

So to make sure that your public web service will not be hacked or subjected to a DDoS attack, you need to do this at a minimum:
- Fix all cases from the above list
- Rewrite the file delivery module to get rid of direct file paths
- Use nginx with [X-Accel-Redirect](https://www.nginx.com/resources/wiki/start/topics/examples/x-accel/) or Apache with [X-Sendfile](https://tn123.org/mod_xsendfile/) to distribute media files
- Implement a chunk uploader or forget about third-party CDNs (for example, [CloudFlare Free and Pro plans](https://www.cloudflare.com/plans/#compare-features) only accept 100 MB of client maximum upload size) and think about how to protect yourself from DDoS attacks
- *(Optional) Implement user authorization and a personal area with file storage*
- Something else we couldn't remember

[A good guide that solves some of these cases](https://testdriven.io/blog/dockerizing-django-with-postgres-gunicorn-and-nginx/).