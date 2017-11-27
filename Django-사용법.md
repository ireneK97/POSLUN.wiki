django 기초
=================================
# 1. Model
참고 사이트 : [django document - Models](https://docs.djangoproject.com/ko/1.11/topics/db/models/)
## 1.1. model?
django에서 각 모델은 데이터베이스의 테이블과 매핑됨. 
* 각 모델은 python 클래스이며, django.db.models.Model의 서브클래스임.
* 각 모델의 속성은 데이터베이스의 field를 나타냄. (클래스의 각 멤버변수는 데이터베이스의 field)

## 1.2. Data01에서의 모델
> *  .data01.models
>     ```python
>     #django.db 에서 models 클래스 불러오기
>     from django.db import models
>     # 데이터 베이스 쿼리셋을 담을 클래스 생성
>     class PosterData(models.Model):
>        title = models.CharField(max_length=10, default='default title')
>        name = models.TextField(default='default name')
>        (...)
>     # 문자열화? python에서 print(PosterData) 하면 name이 출력됨
>     def __str__(self):
>        return self.name
>     ``` 
>     

# 2. URL
참고 사이트 : [django document - URL dispatcher](https://docs.djangoproject.com/ko/1.11/topics/http/urls/)
(URL 패턴 설계 문법이 담겨있음.)

URL은 파이썬의 정규표현식을 사용함([참고 사이트](https://wikidocs.net/4308))
## 2.1 django에서의 URL 설계
Django는 URLconf 파이썬 모듈을 통해 URL을 설계함. 특정 URL 패턴과 파이썬 함수를 매핑해주는 모듈임. 

## 2.2. webserver01에서의 urls.py
> *  .webserver01.urls
>     ```python
>     from django.conf.urls import url, include
>     from django.contrib import admin
>     # url 패턴 생성
>     urlpatterns = [
>         # (주소)/admin 입력시 admin site로 이동. 
>         url(r'^admin/', admin.site.urls),
>         # 'data01.urls'에서 처리함. 
>         url(r'', include('data01.urls')),
>     ]
>     ``` 
> *  .data01.urls
>     ```python
>     from django.conf.urls import url
>     #동일 디렉토리에 있는 views.py를 모두 import
>     from . import views
>     # url 패턴 생성
>     urlpatterns = [
>         # (주소)/test_title 입력시 views.py에 있는 test_title 함수 호출
>         url(r'^test_title',views.test_title),
>         # (주소)/test_title 입력시 views.py에 있는 test함수 호출
>         url(r'^test',views.test),
>     ]
>     ``` 
>     

# 3. View & Template
[참고자료](https://docs.djangoproject.com/ko/1.11/intro/tutorial03/)
## 3.1 views.py 
파라미터들에 따라 데이터를 가져오며 템플릿을 로드하고 템플릿을 가져온 데이터로 렌더링함. 즉, view에 함수가 존재하고, 함수에 전달된 인자에 따라 적절한 데이터를 데이터베이스에서 가져와 html에 붙여넣어준다. 

view의 기능은 크게 두가지로 나뉨.
* [HttpResponse](https://docs.djangoproject.com/ko/1.11/ref/request-response/#httprequest-objects) 객체 반환
* Http404 와 같은 예외를 발생시킴.

> HttpResponse 개요
> 
> django는 시스템간의 통신에서 request 객체와 response 객체를 사용함. 
> 
> 페이지가 요청되면, [메타데이터](https://ko.wikipedia.org/wiki/%EB%A9%94%ED%83%80%EB%8D%B0%EC%9D%B4%ED%84%B0)를 포함하는 django는 HttpRequest 객체를 생성함. 그 후, django는 view 함수에 HttpRequest 객체를 전달한다. view 함수는 HttpResponse 객체를 반환하여 페이지를 출력한다.

### 3.1.1 data01 에서의 views
> *  .data01.urls
>     
>     참고 자료 : [django shortcut functions - render()](https://docs.djangoproject.com/ko/1.11/topics/http/shortcuts/#render)
>     ```python
>     # HttpResponse 객체를 반환하는 render 함수를 import
>     from django.shortcuts import render
>     # data01 import
>     from data01.models import PosterData
>     
>     #test.html 출력용 샘플 함수
>     def test(request):
>         return render(request,'data01/test.html',{})
> 
>     # posterdata 로부터 title을 출력함
>     def test_title(request):
>         # Poster_list : python 변수, PosterData.object의 exclude 메소드를 통해 title이 ''(공백)인 객체를 제외하고 불러옴
>         Poster_list=PosterData.objects.exclude(title__exact='')
>         # render 함수호출, test_title.html 출력.
>         # test_title.html에서 {{Poster_list}}로 표현된 변수는 test_title에서 정의된 Poster_list 변수로 대치됨.
>         return render(request,'data01/test_title.html',{'Poster_list':Poster_list})
>     ``` 
>     *  .data01.templates.data01.test_title.html
>     ```html
>    <html>
>      <head>
>    
>      </head>
>      <body>
>        {% for PosterData in Poster_list %}
>        <!-- PosterData의 name 속성을 출력 -->
>        title = {{PosterData.name}}
>        <br />
>        {% endfor %}
>      </body>
>    </html>
>     ``` 
## 3.2 template
django는 html 출력을 위해 template를 사용함. 


# 4. Static file 처리
참고 사이트 : [django document - Managing static files (e.g. images, JavaScript, CSS)](https://docs.djangoproject.com/ko/1.11/howto/static-files/)
