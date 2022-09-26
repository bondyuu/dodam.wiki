# Trouble Shooting
# Redis Data
- Redis에 저장된 데이터는 아래 그림과 같습니다.<br><br>
![](https://i.imgur.com/QYRtnnO.png)<br>

# Problem 1
- Redis에 저장된 데이터를 SpringBoot로 불러올 때  ClassCastException 에러 발생.<br><br>
![](https://i.imgur.com/JRZwJeH.png)<br>

# Cause of the Problem 1
- Jackson은 deserialize할 class에 대한 정보를 충분히 알지 못할 경우 LinkedHashMap을 default(기본값)로 사용해 작업을 수행합니다.

# Solution of the Problem 1
- ObjectMapper를 활용해 Jakson에게 deserialize할 class에 대한 정보를 알려 주어야 합니다.<br><br>
![](https://i.imgur.com/OWERkPU.png)<br>

# Result of the Problem 1
- 작업이 정상적으로 수행되며 list의 Post 객체에서 Content 값을 반환하는 것을 확인할 수 있습니다.<br><br>
![](https://i.imgur.com/MvW7wOE.png)<br>


# Reference of the Problem 1
- [LinkedHashMap cannot be cast to List:tistory](https://tysoso.tistory.com/42)

# Problem 2
- Redis에 저장된 객체 데이터를 불러올 때 에러 발생.<br><br>
![](https://i.imgur.com/6I1vQhl.png)<br><br>
- Multiple back-reference properties with name 'defaultReference' 에러 발생.<br><br>
![](https://i.imgur.com/6siee6f.png)<br>

# Cause of the Problem 2
- 순환 참조 문제를 해결하기 위해 @JsonManagedReference과 @JsonBackReference를 사용했지만, 특정한 이름을 지정해주지 않아 해당 에러가 발생했다.

# Solution of the Problem 2
- @JsonManagedReference과 @JsonBackReference에 아래 그림과 같이 특정한 이름을 지정해준다.<br><br>
[User.java]<br>
![](https://i.imgur.com/MgHF6Wv.png)<br><br>
![](https://i.imgur.com/pwLGWww.png)<br><br>
[Post.java]<br>
![](https://i.imgur.com/HZsLJiX.png)<br><br>
[PostPick.java]<br>
![](https://i.imgur.com/MY8rMdU.png)<br><br>
[Image.java]<br>
![](https://i.imgur.com/B8KHAwA.png)<br><br>
[ChatRoom.java]<br>
![](https://i.imgur.com/N1GQ8G7.png)<br><br>
[ChatMessage.java]<br>
![](https://i.imgur.com/8YBmktU.png)<br>

# Result of the Problem 2
- Redis에서 객체 데이터를 정상적으로 불러와 ChatRoomListResponseDto에 저장하고 반환함.<br>
![](https://i.imgur.com/3tcSE5h.png)


# Reference of the Problem 2
- [Jackson: Multiple back-reference properties with name 'defaultReference':stackoverflow](https://stackoverflow.com/questions/20119142/jackson-multiple-back-reference-properties-with-name-defaultreference)
- [Can not handle managed/back reference 'defaultReference': back reference type (java.util.List) not compatible with managed type (ForumAnswerReplay):codehunter](https://codehunter.cc/a/spring/can-not-handle-managed-back-reference-defaultreference-back-reference-type-java-util-list-not-compatible-with-managed-type-forumanswerreplay)