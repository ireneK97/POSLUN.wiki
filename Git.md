참고자료 : https://git-scm.com/book/ko/v2/Git-브랜치-리모트-브랜치 

리모트 브랜치를 로컬로 가져와서 트래킹하도록 하기
>    $ git checkout --track origin/브랜치이름

이러면 브랜치가 생김
> $ git branch --v 해보면 알 수 있음

다른 이름으로 만들고 싶으면 
>    $ git checkout -b 다른이름 origin/브랜치이름
>
>    Branch 다른이름 set up to track remote branch 브랜치이름 from origin.
>
>    Switched to a new branch '다른이름'