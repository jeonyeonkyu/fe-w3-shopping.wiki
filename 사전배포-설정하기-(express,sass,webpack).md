# 사전배포 설정

### 현재 express 설정, sass설치, webpack설치를 해놓은 상태이다
<br>

▼ express에서 html rendering하는 설정을 위한 설치
+ ```$npm install consolidate```
+ ```$npm install swig```

▼ scss를 css로 컴파일 하기 위한 설치
+ ```$npm install sass```

▼ js모듈을 가능하게 해주는 webpack 설치
+ ```$npm install webpack```
+ ```$npm install webpack-cli```
(이것들은 다 다를 수 있음..)
<br>

### 현재 실행시킬때의 순서가 sass 컴파일 -> webpack 번들링 -> 서버 실행 이렇게 된다
<br>

그래서 sass를 컴파일 하기 위한 명령어는 [참고](https://poiemaweb.com/sass-basics)
+ ```$sass public/stylesheets/scss:public/stylesheets/css```  
+ ▲ public/stylesheets/scss 폴더에 있는 scss파일들을 public/stylesheets/css 폴더에 css로 컴파일 하겠다 라고 실행하는 명령어이고

<br>
