# Trouble Shooting
# Problem 1
- Postman에서 UserController의 logout 동작 시 서버 에러가 발생했다.<br>
![](https://i.imgur.com/cmRvNIZ.png)

# Cause of the Problem 1
- Request Headers에서 Refresh-Token이 입력되지 않았다.<br>
![](https://i.imgur.com/2vVFqO8.png)

# Solution of the Problem 1
- Postman을 아래 그림과 같이 설정한다.<br>
![](https://i.imgur.com/IWTJ6th.png)<br><br>
![](https://i.imgur.com/VKmL6VE.png)<br><br>
![](https://i.imgur.com/xmBG1HO.png)<br>

# Result of the Problem 1
- Postman에서 UserController의 logout이 정상 작동한다.
![](https://i.imgur.com/eN6LNHX.png)<br><br>
![](https://i.imgur.com/04STloZ.png)


# Reference of the Problem 1
- 없음.