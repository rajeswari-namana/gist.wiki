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

