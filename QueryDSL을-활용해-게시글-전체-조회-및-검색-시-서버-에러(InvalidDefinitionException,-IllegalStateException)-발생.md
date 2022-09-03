# Trouble Shooting
# Problem 1
- InvalidDefinitionException 발생.<br>
![](https://i.imgur.com/btHiHzR.png)


# Cause of the Problem 1
- FetchType은 DB에서 객체의 정보를 가져올 때 해당 객체에 매핑되어 있는 다른 객체의 정보를 어느 시점에서 가져올 지 정하는 옵션이다. 현재 프로젝트에서 모든 객체들의 FetchType이 Lazy로 설정되어 있다. 매핑되어 있는 객체의 정보를 serialize하기 전에 Proxy로 감싸져있는 hibernateLazyInitializer를 serialize하면서 문제가 발생했다. 무한 순환 참조 문제도 복합적으로 발생했다.<br>

# Solution of the Problem 1
- 아래 그림과 같이 @JsonIgnoreProperties({"hibernateLazyInitializer", "handler"}), @JsonBackReference, @JsonManagedReference를 붙였다. <br>@JsonBackReference는 양방향 관계에서 역방향(부모->자식) 참조되는 변수에 어노테이션으로 붙이며 직렬화에서 제외시킨다.<br>@JsonManagedReference은 양방향 관계에서 정방향(자식->부모) 참조할 변수에 어노테이션으로 붙이며 직렬화에 포함시킨다.<br>
![](https://i.imgur.com/tTIP4jv.png)<br>
![](https://i.imgur.com/Ct0fm3f.png)<br>
![](https://i.imgur.com/LxOx7dy.png)<br>
![](https://i.imgur.com/fp3XPBm.png)

# Result of the Problem 1
- InvalidDefinitionException은 해결되었지만, IllegalStateException이 발생했다.

# Reference of the Problem 1
- [@youns1121:velog](https://velog.io/@youns1121/JPA-java.lang.IllegalStateException-Cannot-call-sendError-after-the-response-has-been-committed) 
- [No serializer found for class org.hibernate.proxy.pojo.bytebuddy.ByteBuddyInterceptor:stackoverflow](https://stackoverflow.com/questions/52656517/no-serializer-found-for-class-org-hibernate-proxy-pojo-bytebuddy-bytebuddyinterc)

# Problem 2
- IllegalStateException 발생.<br>
![](https://i.imgur.com/OiYgPsr.png)

# Cause of the Problem 2
- 변수 posts는 양방향 관계를 포함하고 있다. posts를 controller에서 그대로 return하면서 문제가 발생했다.<br>
![](https://i.imgur.com/gX0L7AO.png)

# Solution of the Problem 2
- ResponseDto에 담아 return한다.<br>
![](https://i.imgur.com/Rw1ZKpH.png)


# Result of the Problem 2
- 아래 그림과 같이 application/json 타입으로 정상 출력된다.<br>
![](https://i.imgur.com/TatqgiM.png)

# Reference of the Problem 2
- [@youns1121:velog](https://velog.io/@youns1121/JPA-java.lang.IllegalStateException-Cannot-call-sendError-after-the-response-has-been-committed) 