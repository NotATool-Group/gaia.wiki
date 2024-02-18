# Backend

Django web framework in Python 3.10.

## Dependencies

Project dependencies are managed using [Poetry](https://python-poetry.org/).

In order to get started using it for the project:
- Install Poetry: `pipx install poetry` [Reference](https://python-poetry.org/docs/#installation)
- Install project dependencies: `poetry install --no-root` [Reference](https://python-poetry.org/docs/basic-usage/#installing-dependencies)
- Install pre-commit hook: `pre-commit install`. The pre-commit hook will run format checks with [`Black`](https://github.com/psf/black) in the backend files.

## Database

The backend requires a PostgresSQL database to run. 
You can manage your postgres databases using [pgAdmin4](https://www.pgadmin.org/) or `psql` CLI.

Once created the database, set the information in the `.env` file and run [Django migrations](https://docs.djangoproject.com/en/5.0/topics/migrations/) (`poetry run python3 manage.py migrate`)

## Email

During development, you can setup Django to send emails through your gmail account. Follow [this guide](https://github.com/NotATool-Group/gaia/wiki/HOWTO:-Email-setup).