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

# 3. View
## 3.1 views.py 

## 3.2 template

# 3. Static file 처리

