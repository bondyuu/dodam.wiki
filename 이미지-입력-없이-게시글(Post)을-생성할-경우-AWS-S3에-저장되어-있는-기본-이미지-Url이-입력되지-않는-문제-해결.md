# Trouble Shooting
# Problem 1
- 이미지 입력 없이 게시글(Post)을 생성할 경우 AWS S3에 저장되어 있는 기본 이미지 Url이 입력되지 않는 문제 발생<br><br>
![](https://i.imgur.com/8RqfXb6.png)<br>

# Cause of the Problem 1
- imageFileList에 사진 파일을 입력하지 않을 경우, Postman에서 반환하는 값과 현재 프로젝트의 프론트에서 반환하는 값이 달랐다.
- Postman의 경우 imageFileList에 사진 파일을 입력하지 않더라도 size = 1로 인식한다. 현재 프로젝트의 프론트에서 반환하는 값과 달랐다.<br><br>
![](https://i.imgur.com/ecEdZMs.png)<br><br>
![](https://i.imgur.com/BYk4RSC.png)<br><br>
![](https://i.imgur.com/3LAAGi3.png)<br>

# Solution of the Problem 1
- FE, BE 모두 기존의 코드를 아래와 같이 수정했다.
- FE의 기존의 코드<br><br>
![](https://i.imgur.com/HmQXYNX.png)<br><br>
- FE의 수정한 코드<br><br>
![](https://i.imgur.com/aTKChsG.png)<br><br>
- BE의 기존의 코드<br><br>
![](https://i.imgur.com/0oAFRJ3.png)<br><br>
![](https://i.imgur.com/x0EbLvu.png)<br><br>
- BE의 수정한 코드<br><br>
![](https://i.imgur.com/vZEyOc7.png)<br>

# Result of the Problem 1
- 이미지 입력 없이 게시글(Post)을 생성할 경우 AWS S3에 저장되어 있는 기본 이미지 Url이 입력되고(게시글 **이미지업로드[dodam4]**에 해당), 이미지를 5개 이하 입력할 경우에도 입력된다.<br><br>
![](https://i.imgur.com/rE9HzJ2.png)<br>

# Reference of the Problem 1
- 없음