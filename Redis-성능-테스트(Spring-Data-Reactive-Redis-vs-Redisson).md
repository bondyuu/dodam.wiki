# Performance Test
# build.gradle
![](https://i.imgur.com/NZtZGCW.png)


# test code
![](https://i.imgur.com/jtAcIcu.png)


# result
![](https://i.imgur.com/aQTvIAU.png)<br>
- SpringDataRedis를 적용할 경우 작업 완료까지 평균 81618.7ms(약 1분 21.6초) 걸렸다.
- Redisson을 적용할 경우 작업 완료까지 평균 62553.3ms(약 1분 2.6초) 걸렸다.
- 결론적으로 Redisson이 SpringDataRedis보다 19초 정도 빠르게 작업을 완료했다.
- 대용량 트래픽을 고려할 때 Redisson이 SpringDataRedis보다 작업 속도 성능을 향상시킬 수 있다. 