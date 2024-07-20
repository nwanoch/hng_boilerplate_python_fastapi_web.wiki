## CI pipeline Configuration.

This guide explains the `ci.yml` configuration for setting up a continuous integration (CI) pipeline using GitHub Actions for the deployment of a python application. The pipeline is designed to build, test, run migrations and tests the application with `PostgreSQL` as the database.

### Triggering the Workflow.

The workflow is triggered by `push` and `pull_request` events on the `main`, `staging`, and `dev branches`.

```bash
name: CI

on:
  push:
    branches: [main, staging, dev]
  pull_request:
    branches: [main, staging, dev]
```

### Jobs Configuration.

The workflow consists of a single job, `build-and-test`, which runs on the `ubuntu-latest` environment.

```bash
jobs:
  build-and-test:
    runs-on: ubuntu-latest
```

### Services.

The job sets up a `PostgreSQL` service within the `ubuntu-latest` environment for the database.

```bash
       services:
      postgres:
        image: postgres:latest
        env:
          POSTGRES_USER: ${{ secrets.POSTGRES_USER }}
          POSTGRES_PASSWORD: ${{ secrets.POSTGRES_PASSWORD }}
          POSTGRES_DB: ${{ secrets.POSTGRES_DB }}
        ports:
          - 5432:5432
```

Attach the variables `POSTGRES_USER`, `POSTGRES_PASSWORD` and `POSTGRES_DB` to secrets and input the secret variables.

### Steps:

1. Checkout Code

Checks out the repository code.

```bash
steps:
   - name: Checkout code
     uses: actions/checkout@v2
```

The `checkout@v2` has other versions like the `v1` which is the initial release version and `v3` which is the latest version.

2. Set Up Python

Sets up a Python environment.

```bash
   - name: Set up Python
     uses: actions/setup-python@v4
     with:
       python-version: "3.9"
       virtual-environment: venv
```

This sets up a python virtual environment in the `ubuntu-latest` environment where the dependencies will be installed, .env.sample file copied to .env and the migration and test occurs as well.

3. Install Dependencies
   
Installs the required Python dependencies.

```bash
   - name: Install dependencies
     run: |
       pip install -r requirements.txt
```

This step uses `pip`, the Python package installer, to install all the packages listed in `requirements.txt`. This ensures a consistent and reproducible environment for running the application and tests.

4. Copy Environment Files

Copies environment files from .env.sample to .env

```bash
   - name: Copy env file
     run: cp .env.sample .env
```

In the CI pipeline, environment files (`.env` files) contain configuration settings like database credentials, API keys, and other environment-specific variables.

5. Run Migrations

Runs database migrations using Alembic.

```bash
   - name: Run migrations
     run: |
       activate
       alembic upgrade head
```

Running database migrations using `Alembic` involves applying changes to your database schema. Alembic is a lightweight database migration tool for use with `SQLAlchemy` and `Python SQL toolkit`. Migrations can include creating, modifying, or deleting tables and columns, as well as other database schema changes. This step ensures that the database schema is up to date with the latest changes in the application code.

6. Run Tests

Executes the test suite using pytest.

```bash
   - name: Run tests
     run: |
       activate
       pytest
```

`Pytest` is a popular testing framework for Python that makes it easy to write scalable test cases for your Python code. In this CI pipeline, running tests with `Pytest` ensures the code is working as expected and helps catch any bugs or issues before the code is deployed to the `dev`, `staging`, or `main` branches.

### Summary
This CI pipeline ensures that code changes are automatically tested and validated, maintaining the integrity and reliability of the application.
