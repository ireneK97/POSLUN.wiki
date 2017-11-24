원문 : [django document - Django template language](https://docs.djangoproject.com/ko/1.11/ref/templates/language/#the-django-template-language)
# 1. Template이란?
참조 사이트 (template에 대한 좀 더 깊은 설명)
* [django document - template](https://docs.djangoproject.com/ko/1.11/topics/templates/) 
* [The Django template language: for Python programmers](https://docs.djangoproject.com/ko/1.11/ref/templates/api/)
* [django template 고급 기능](http://greenfishblog.tistory.com/131?category=465008)

장고는 template를 이용하여 HTML을 동적으로 생성한다. template에는 HTML 출력을 위한 **static** 부분과, HTML에 삽입될 **dynamic content**가 존재한다. dynamic content에는 변수, 태그 등이 존재한다.

# 2. Template Language
## 2.1 templatetag
|Argument|Outputs|
|---|---|
|블록 열기|{%|
|블록 닫기|%}|
|변수 열기|{{|
|변수 닫기|}}|
|주석 열기|{#|
|주석 닫기|#}|
|brace열기|{|
|brace닫기|}|
## 2.2 template 변수
템플릿에서 변수는 ```{{ 변수 }}``` 와 같이 생겼다. template 엔진은 변수를 결과로 치환하여 HTML에 출력한다. 
* index_tutorial.html
    
     ```django
     <html>
     <h1>오늘의 행사</h1>
     <div>
       {% for pd1_time in today_list %}
       title={{pd1_time.title}}
       <br />
       where={{pd1_time.where}}
       {# pd1_time클래스의 where 변수 값으로 치환.#}
       <br />
       <br />
       {% endfor %}
     </div>
     </html>
     ```
    
만약 dictionary 타입의 변수를 보낸 경우 dot(".")으로 참조할 수 있음. (즉, dict1.1은 dict1[1]로 매핑된다.) dot은 1. dictionary lookup, 2. class 속성 또는 메소드 lookup, 3. 인덱스 lookup 순으로 실행됨. 

## 2.3 template tag
* for


     ```django
     <html>
     <h1>오늘의 행사</h1>
     <div>
       {# for문 시작 #}
       {% for pd1_time in today_list %}
       {# today_list의 인스턴스에 대해 반복.#}
       title={{pd1_time.title}}
       <br />
       where={{pd1_time.where}}
       <br />
       <br />
       {% endfor %}
       {# for문 끝#}
     </div>
     </html>
     ```
* forloop의 변수

 [django built-in template tags - for](https://docs.djangoproject.com/ko/1.11/ref/templates/builtins/#for) 

|변수|설명|
|---|---|
|forloop.counter|현재 루프 횟수(1부터 시작)|
|forloop.counter0|현재 루프 횟수(0부터 시작)|
|forloop.revcounter|현재 루프 횟수(역순, 1부터 시작)|
|forloop.revcounter0|현재 루프 횟수(역순, 0부터 시작)|
|forloop.first|첫번째 loop에서 true|
|forloop.last|마지막 loop에서 true|
|forloop.parentloop|이중 for문에서 상위 for문의 반복 횟수|

* if문

[django built-in template tags - if](https://docs.djangoproject.com/ko/1.11/ref/templates/builtins/#if) 

> 아래 코드는 index.html에서 오늘의 행사를 표시하는 부분.
> 
> today_list에 있는 instance에 대해 for문 실행. 
> 
> 만약 첫번째 인스턴스인 경우, class를 carousel-item active로, 나머지는 carousel-item으로 지정함.
> 
> 루프 번호를 출력하고 싶다면, {{forloop.counter}} 입력

```django
     <div class="carousel-inner" role="listbox">
       {% for pd2 in today_list %}
       {% if forloop.first %}
       <div class="carousel-item active">
       {% else %}
       <div class="carousel-item">
       {% endif %}
       <img class="d-block img-fluid" src="{{pd2.imgurl}}" alt="{{pd2.title}}">
       {# pd2의 imgurl에 담긴 주소 값을 대입. 이미지 이름은 pd2의 title에 담긴 이름 값을 대입 #}
       </div>
       {% endfor %}
     </div>
```

## 2.4 template filter
https://docs.djangoproject.com/ko/1.11/ref/templates/builtins/#built-in-filter-reference 

## 2.5 template 상속
https://docs.djangoproject.com/ko/1.11/ref/templates/language/#template-inheritance

## 3 Automatic HTML escaping
[XSS](https://en.wikipedia.org/wiki/Cross-site_scripting)를 방지하기 위해 django에서 기본 제공되는 기능.


https://docs.djangoproject.com/ko/1.11/ref/templates/language/#automatic-html-escaping

## 4 Custom template tags and filters
https://docs.djangoproject.com/ko/1.11/howto/custom-template-tags/
