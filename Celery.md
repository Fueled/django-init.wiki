**Articles:**

- [Step-by-step guide to setup celery in Django][realpython-step-by-step] (Jul, 2015)
- [Celery best practices][balthazar-best-practises] by Balthazar Rouberol (Dec, 2015)
- [Celery in Production][celery-in-production] by Dan Poirier (Sep, 2014)
- [Gotacha with Celery and scheduled tasks][celery-and-scheduled-tasks] (April, 2013)
  - [further clarification][celery-eta-broker-transport-options] (May, 2017)
  - https://github.com/celery/celery/issues/2481 (Feb 3, 2015)
  - https://stackoverflow.com/a/41303598

[balthazar-best-practises]: https://blog.balthazar-rouberol.com/celery-best-practices
[realpython-step-by-step]: https://realpython.com/blog/python/asynchronous-tasks-with-django-and-celery/
[celery-in-production]: https://www.caktusgroup.com/blog/2014/09/29/celery-production/
[celery-and-scheduled-tasks]: http://giovanni.bajo.it/post/46859364245/celery-and-scheduled-tasks
[celery-eta-broker-transport-options]: http://www.sanyamkhurana.com/blog/celery-eta-broker-transport-options.html

**Tools:**

- [django-post-request-task](https://github.com/mozilla/django-post-request-task) - A celery task class whose execution is delayed until after the request finishes, using request_started and request_finished signals from django.