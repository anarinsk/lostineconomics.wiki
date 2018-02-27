Welcome to the lostineconomics wiki!

위키를 구축하면서 기술적으로 배우게 내용을 정리해두고자 합니다. 블로그 운영을 위해 필요한 내용을 정리합니다. 

# 2018-02-27 

## [THIS](http://lostineconomics.netlify.com/post/2018/02/28/panel-data-analysis-of-u.s.-mobile-games/)

### 포스팅의 위치 

  * `post/` 하위 디렉토리를 만들고 그 안에 본문이 있어도 잘 제너레이션 된다. 
  * 과거처럼 앞에 글을 따로 빼둘 필요가 없다. 
  * 디렉토리 이름으로 관리하면 관리도 상대적으로 용이할 듯. 

### html 파일 링크(**SOLVED**)

  * (문제) 링크할 html파일의 상대 디렉토리를 잘 찾지 못하더라. 
  * 더구나 링크 페이지가 github에서 md 문법으로 링크를 걸면 페이지가 보이지 않는다. `http://htmlpreview.github.io/`로 해결 

```{}
[LINK](http://htmlpreview.github.io/?https://github.com/anarinsk/lostineconomics/blob/master/html_link/panel_US/basic_summary.htm)
```

### html 파일 삽입(**SOLVED**)

  * 같은 디렉토리 안에 삽입할 html 파일이 있는 경우에는 blogdown이 이녀석까지 렌더링해버린다. 그래서 인덱스에 더미 인덱스가 생성 
  * 해결책은 `/posting`, `/note` 하위에 이 파일들을 두지 않는 것이다. 

```{}
THREE{r, echo=FALSE}
htmltools::includeHTML("../../../html_link/panel_US/FRD_2015_us_iOS.html")
```
  * `../`한번 마다 상위디렉토리로 거슬러올라간다. 