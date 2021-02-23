## npm run start 시에 한번에 자동 watch하기 (sass 컴파일, webpack 번들링, 서버 실행)

+ 이전 포스팅에서 npm run start시에 한번에 묶어서 실행이 되게 하였는데 watch가 되지 않아 계속 서버를 껏다가 켰었다

+ 그래서 이번에는 nodemon ,concurrently 를 이용하여 한번에 watch 하여 실행되게 하였다
(서버를 껏다킬 필요가 없어졌다) (～￣▽￣)～

### 방법

+ ```npm install -g nodemon``` 
노드몬을 전역에 설치 하고
+ ```npm install concurrently```
concurrently를 설치하였다

<br>
<br>

+ webpack 은 webpack.config.js에 watch: true로 바꾸었고 (자동 반영)

![image](https://user-images.githubusercontent.com/61257242/108867307-68987480-7638-11eb-8650-c23dbe36a3e6.png)
<br>

+ 


![image](https://user-images.githubusercontent.com/61257242/108867829-eceaf780-7638-11eb-9808-ea5ba799e465.png)

