Starting with the name of the project and why i had choosen this name ?

So, the name of my project is COLLEGE_CONNECT. I had choose this name because it is totally based on my college. It is about my college that when it is established, who established, picture of my college and what the courses it provide, reviews by the students, contact page as well as alumni page and also contain login page as well as registration page.

This project is made with the help of many programming languages like--
 HTML, CSS, JS, PYTHON, DJANGO.
 But our main focus is on PYTHON and DJANGO.

So, firstly we have to download python and django in our vs code.
Then make all the folders and files.
I use HTML for making all the pages.
Then we use CSS for the designing of the project.

we have to open our teminal and write pip install django for downloading django
then django-admin startproject (name of the project)
after installing we will see there are many pages like-- setting.py, urls.py and many more...
then type in terminal-cd djangoproject
then run - python manage.py runserver , to check that it is running or not.

Then type python manage.py makemigrations
then python manage.py migrate

Then i created a superuser/ admin panel-
run- python manage.py createsuperuser
type- username-mariya
type- password-mariya175

In setting.py make changes-
firstly we have to open the setting.py file and import OS
then write on last line add MEDIA_URL=/'media'/
MEDIA_ROOT= os.path.join(BASE_DIR,'media')
STATIC_URL='static/'
STATICFILES_DIRS=[OS.path.join(BASE_DIR,'static')] it is used to join the path in static.

In urls.py-
add in last- static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)

Then we will discuss how to create app?
write in terminal Python manage.py Startapp (name of the app)
after making we will see there are many pages like-- views.py, urls.py, models.py and many more.

So, in views.py we will render or import about the home page/ contact page/ about the project.....by using python and django

In urls.py we have to give path an import views

Then run the project using python manage.py runserver

Make folder named templates as it contains all the html files
and make another folder name named static which contains all the css and js files
we will made another folder named media it contains all the pictures or photoes which i used in this project.




