# Trouble Shooting
# Problem 1
- Postman에서 Logout하지 않고 한 번 더 Login했을 때  refresh-token table의 column created_at의 값이 null이 되는 문제가 발생했다.<br>
![](https://i.imgur.com/8lGzU1L.png)


# Cause of the Problem 1
- Timestamped, User, RefreshToken 파일에 필요한 어노테이션이 입력되지 않았다.

# Solution of the Problem 1
- Timestamped에서 @EntityListeners(AuditingEntityListener.class)와 @Column(updatable = false)를 아래 그림과 같이 추가한다.<br>
![](https://i.imgur.com/LBCkeYM.png)<br><br>
- User와 RefreshToken에서 @EntityListeners(AuditingEntityListener.class)를 추가한다.<br>
![](https://i.imgur.com/yzvrgMb.png)<br>
![](https://i.imgur.com/y4N4Qf6.png)

# Result of the Problem 1
- Postman에서 Logout하지 않고 한 번 더 Login했을 때  refresh-token table의 column created_at의 값이 변경되지 않는다.<br>
![](https://i.imgur.com/HBEUnVh.png)

# Reference of the Problem 1
- [@Createdby @CreatedDate are null after entity is updated:stackoverflow](https://stackoverflow.com/questions/64140558/createdby-createddate-are-null-after-entity-is-updated)