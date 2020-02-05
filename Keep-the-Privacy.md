This page tells about our **[Matchering WEB](https://github.com/sergree/matchering-web)**.

Being designed and optimized for home and in-house use, it is not suitable for public use in terms of security and scalability. List of reasons (which we found) why you should not host this app on the Internet:

> _Django, SQLite, Redis and Matchering 2.0 worker in one container._

Yes, this is a Docker anti-pattern, but it is made for the convenience of the app's end user, not the developers.

> _Non-scalable SQLite is used._

This is done to reduce resource consumption on the end user's computer, so as not to run a separate service for the database, such as PostgreSQL.

> _Static files are served by Django, Django DEBUG = True, [production web servers](https://docs.djangoproject.com/en/3.0/howto/deployment/) are not used._

This is also done for the convenience of the end user, so as not to mess with Docker Compose.

> _All Django middleware is removed, [Django deployment checklist](https://docs.djangoproject.com/en/3.0/howto/deployment/checklist/) failed._

See above. The reasons are the same.

***

So to make sure that you will not be hacked or subjected to a DDoS attack, you need to do this at a minimum: