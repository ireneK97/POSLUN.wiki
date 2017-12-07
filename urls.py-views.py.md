두 파일을 매우 긴밀하게 연결되어 있다. 그리고 template 상의 만들어진 html파일들도 긴밀하게 연결되어 있다.
urls.py는 어떠한 주소를 불러올 때 어떠한 함수를 불러올지를 선언해 준다.
url(r'^test',views.test),는 상위 주소에다 test를 붙이면 views의 test를 가져온다.

url(r'^about',views.about, name='about'), 뒤의 name='about'은 이 url에 대해서 이름을 붙여 두는 건데 구분하는데 도움을 준다.
다른 곳에서 참조해올때 url을 다 쓰지 않고 미리 만든 name만 불러도 url을 불러오게 된다.

url(r'^feedback/$', views.feedback_index), 는 상위주소에 feedback하고 $는 url가 끝났다는 표시이다.

정규표현식을 쓰는데 이 부분은 feedback을 구현할 때나 리스트형태로 url의 변화가 필요할 때 사용하면 좋다. 검색해서 쓰자

views.py는 이제 함수를 선언하고 완료했을 때 전해주는 url을 결정한다.
urls.py에서 views.function으로 부를 때 request를 하는 것이며 views.py의 함수들은 이 request를 받으면 작동하고 request한 url로 미리 선언해둔 html파일을 전달해 준다. pk는 불러올 때 추가적인 정보를 가져 오는 것으로 주로 id를 가져와서 사용하기도 한다. 이때 가져온 pk정보로 어떤 객체에 접근하고 싶은지 알 수 있고 우리도 함수를 그 특정 객체에 대해 할 수 있게 된다.

