
# Do this steps from the command-line:
# Django documentation can be found at https://www.djangoproject.com/



## install dependensies
sudo apt-get install git python-django sqlite3

## clone the repository
git clone https://github.com/perhenrik90/authorit/

## go the the new repository
cd authorit/

## make database migrations
python manage.py makemigrations cbuilder default export

## apply the migration
python manage.py migrate

## crate a super-user
python manage.py createsuperuser

## start the test environment
python manage.py runserver

paste 127.0.0.1:8000 in the browser and login.