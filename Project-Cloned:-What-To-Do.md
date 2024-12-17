## Welcome to the Mysterium Project! 
Follow these steps to set up and run the project locally after cloning the repository.

## Prerequisites
- Python 3.9+ (Check with python --version)
- Docker Desktop and Dockerhub Repository (For containerized deployment)
- Git (To clone the repository)
- AWS CLI (Optional but recommended for AWS S3 bucket access)
- PostgreSQL Client (To connect to the AWS RDS instance)

## Environment Variables (.env File)
- Since the project uses sensitive credentials for AWS RDS and S3, these values are not hardcoded in settings.py. 
- They are managed via a .env file which is not on repository.
- If you want to have your own .env file to run project:
   - Create a .env file in the root directory of the project.
   - Add the following keys with your credentials (example):
   ```.env
   AWS_ACCESS_KEY_ID=your_aws_access_key
   AWS_SECRET_ACCESS_KEY=your_aws_secret_key
   AWS_STORAGE_BUCKET_NAME=your_s3_bucket_name

   POSTGRES_NAME=your_db_name
   POSTGRES_USER=your_db_user
   POSTGRES_PASSWORD=your_db_password
   POSTGRES_HOST=your_rds_endpoint
   POSTGRES_PORT=5432
   SECRET_KEY=your_django_secret_key
   DEBUG=True
   ```
**Note:** Reach out to the project owner if original credentials are required.

## Install Dependencies
Run the following command to install all required packages:
```bash
pip install -r requirements.txt
```
## Run Database Migrations
Apply database migrations to set up the PostgreSQL schema:
```bash
python manage.py migrate
```

## Create a Superuser
To access the Django Admin panel, create a superuser account:
```bash
python manage.py createsuperuser
```

## Collect Static Files
Since static files are served from AWS S3, run the following command to collect them:
```bash
python manage.py collectstatic
```

## Run the Project
Start the Django development server on your local machine:
```bash
python manage.py runserver
```

