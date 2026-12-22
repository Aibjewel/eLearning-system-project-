# eLearning System

This Django project explores how students can browse a course catalog and request enrollment in an online learning system.

## Project features

- Browse active courses and view course descriptions and images.
- Create student profiles and view enrolled courses.
- Submit course requests and save their status in the database.
- Return course and enrollment information through JSON endpoints.

The Django models connect students, courses and course requests. The interface uses HTML templates, CSS and JavaScript. The project also includes JWT-based sign-in code.

## Files

- [courses/models.py](courses/models.py): database models and relationships.
- [courses/views.py](courses/views.py): page views, course information and student request logic.
- [courses/urls.py](courses/urls.py): routes for pages and JSON endpoints.
- [templates/](templates/): the web interface.
- [requirements.txt](requirements.txt): Django, Pillow, PyJWT and django-cors-headers.

## Current status

This is an earlier development prototype, not a finished learning platform. Setup and enrollment have not been retested in the current documentation review. The sign-in and account handling need further security work before deployment. Use fictional data only when exploring the code locally.
