# About Torqata

Torqata is a Flask-based web application for browsing, reviewing, and managing movie information. It provides a simple catalog interface where users can register accounts, sign in, view movies, and add new titles to the database.

The application includes a movie library initially populated from a Netflix-style CSV dataset. Each movie record can store details such as title, format, director, cast, country, release year, rating, duration, category, and description.

Torqata also exposes a REST-style API with paginated endpoints for users and movies. API access is protected with basic authentication for token creation and bearer tokens for subsequent protected requests.

The project combines a server-rendered interface built with Flask, Jinja, and Bootstrap-Flask with SQLAlchemy database models and Flask-Migrate. It can run locally with SQLite or inside a Docker container with Gunicorn, making it suitable for development and simple deployments.
