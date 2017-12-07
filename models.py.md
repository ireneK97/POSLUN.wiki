DB에서 사용될 데이터 형태에 대해서 구조체 비슷하게 미리 데이터 구조를 만들어 두는 파일이다.
파일에 변경이 가해졌다면 python manage.py makemigrations, python manage.py migrate 로 DB를 업데이트 해줘야 한다.
django local 서버에서는 db.sqlite3에 이 항목들이 반영된다.

pd1_time은 연습용

pd2는 
행사의 성격, 제목, 날짜, 하루에 끝나는 행사가 아니라면 끝나는 날짜, 시작시간, 끝나는 시간, 주제, 강연자(주최단체), 장소, 참가신청하는 법, 창가신청 url, 포스터 이미지 url(물리적 주소도 가능), 상품 유무
(kind, title, startdate, enddate, starttime, endtime, theme, who, where, addway, addurl, imgurl, gift)

pd2 def __str__(self)는 표시할 때 가장 상위에 보이는 항목을 결정해 준다.

feedbackpost는 피드백을 구현하기 위해서 base가 되는 게시물이다.
feedback방식을 구현하는데 있어 사용자가 피드백할 항목이 있는 게시물에 들어가서 그 게시물에 feedback을 하는 방식으로 
admin에서 feedbackpost를 만들어 두면 사용자는 feedback으로 게시물에 댓글형식으로 단다.

feedback은 feedbackpost를 foreignkey로 받고 있어서 feedbackpost의 id를 가져올 수 있어서 연결된 구조를 갖는다.
피드백 하는 사람 이름, 피드백 내용을 name message에 넣으면 되고 사용자의 입력을 받는 부붑은 form.py에서 구현하였다.