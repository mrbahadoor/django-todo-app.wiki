### 1. In Main project folder `todo_main` > urls.py<br/>
`from . import views`<br/>
`urlpatterns = [`<br/>
   `path('', views.home, name='home')`<br/>
`]`

### 2. Create views.py file in main project folder<br/>
`from django.shortcuts import render`<br/>
`def home(request):`<br/>
   `return render(request, 'home.html')`

### 3. Create templates folder in root of project
In settings.py: <br/>
`TEMPLATES = [`<br/>
   `{`<br/>
      `'DIRS': ['templates'],`<br/>
   `}`<br/>
  `]`






