### django-admin startproject first_project
### cd first_project
### python manage.py startapp first_app
----------------------------------------------------------------
in views.py under first_app

    def index(request):
        my_dict={'insert_content':"Hello I am from first_app"}
        return render(request,'first_app/index.html',context=my_dict)

--------------------------------------------------------------
under first_app, creat urls.py file

    from django.conf.urls import url
    from first_app import views

    urlpatterns = [
        url(r'^$', views.index,name='index'),
    ] 
--------------------------------------------------------------------
inside first_project in urls.py

    from django.conf.urls import url,include
    from django.contrib import admin
    from first_app import views

    urlpatterns = [
        url(r'^admin/', admin.site.urls),
        url(r'^$', views.index,name='index'),
        url(r'^first_app/', include(first_app.urls)),
    ]
----------------------------------------------------------------
create new folder under templates under first_project.
inside templates create first_app, inside first_app create index.html

    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Title</title>
    </head>
    <body>
        <h2>{{ insert_content }}</h2>
    </body>
    </html>

-------------------------------------------------------------
in setting.py add

     TEMPLATE_DIR= os.path.join(BASE_DIR,'templates')

and in 'DIRS' add TEMPLATE_DIR

    TEMPLATES = [
        {
            'DIRS': [TEMPLATE_DIR,],
-------------------------------------------------------------


