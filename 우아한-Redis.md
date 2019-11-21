# 우아한 Redis

### 다루지 않는것
- Persistence(RDB, AOF)
- Pub/Sub
- Stream
- Module

### 소개
- InMemory Data Structure Store
- OpenSource (BSD License)
- Support data structure
  - String, Set, Sorted-set, hash, list, hiperloglog, bitmap, geolocation ...

### Cache?
- 저장된 데이터를 요청시 빠르게 응답을 하고싶을때 사용
- 

### 접근속도 --> 빠름
```disk - memory - L3 - L2 - L1 - core```

### 아주 추상적인 웹서비스 구조
```client - webServer - DB```
- 전체 요청의 80%는 20%의 사용자가 발생

### Useable pattern
- Look aside (1차 캐시에서 발견 없다면 디비로 응답)
- Write Bak (특정시점마다 디비에 저장)
 - 예) 캐시에 로그를 저장해두다가 얼만큼 쌓이면 디비에 저장

### 