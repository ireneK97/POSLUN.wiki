django 기초
=================================
# 1. Model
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
## 2.1 django에서의 URL 설계

# 3. View
## 3.1 views.py 
## 3.2 template

# 3. Static file 처리

