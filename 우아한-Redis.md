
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

### Collection
- 자료구조가 Atomic 하기때문에, 해당 race condition 을 피할수 있다.
- 여러자료구조가 제공되고 있기때문에 개발에 집중할수 있다.

### 콜렉션 주의사항
- 하나의 콜렉션에 너무 많은 아이템을 담으면 좋지않음
- expire는 collection의 item 개별로 걸리지 않고 전체 collection에 대해서만 걸림

## Redis 운영
- 메모리 관리를 잘하자
- O(N)관련 명령어를 조심하자

#### 메모리 관리를 잘하자
- swap이 발생하면 계속 그곳에서 읽으므로 성능이 떨어짐
 - 더이상 in-memory로서의 장점을 잃음
- max memory를 설정하더라도 그 이상을 사용할 가능성이 큼 (믿지마라)
- RSS 값을 모니터링 해야함
- 큰 메모리를 사용하는 instance 하나보다는 적은 메모리를 사용하는 instance 여러개가 안전함
  - write시 메모리의 fork가 잃어나기때문애 메모리를 그만큼 크게 사용하게된다
- 다양한 사이즈를 가지는 데이터 보다는 유사한 크기의 데이터를 가지는게 유리 (메모리의 파편화를 최소화 할수 있음)

#### 메모리가 부족할떄?
- 좀더 많은 memory 장비로 이전
- 데이터를 줄이자 필요없는거 제거

#### 메모리르 ㄹ줄이기 위한 설정
- hash -> hashTable을 하나더 사용
- sortedSet -> skiplist와 hashTable를 이용
- set -> hashTable사용
- 해당 자료구조들은 메모리를 많이 사용함
- ziplist 사용

#### Ziplist 사용
- inMemory 특성상 적은 개수라면 선형탐색을 하더라도 빠르다 (선형으로 저장해버림)
- 기능을 설정하는것과 안하는게 20% 정도 차이가 발생

#### O(n) 조심
- single thread (한번에 하나의 명령어만 실행)
- 금지 명령어
  - keys (모든 키 출력)
    - sacn명령어로 대체 가능 cursor로 가져옴
  - flushall, flushdb (데이터 사요나라~)
  - delete collections (양이 적으면 문제가 없으나 많다면 그만큼 처리시간 소요)
  - get all collections
    - 작은 여러개의 collection으로 나누어서 관리 (관리 포인트 증가)
- spring security 과거 버전에는 redis store 에서 list를 사용하여 부하가 발생했음 (현재 set으로 변경됨)


#### replication
- secondary 'slaveOf' -> fork -> dump -> replication 
- replication for 가 발생하므로 메모리 부족이 발생할수 있다
- 많은 replica 를 두고 있다면 네트웍 이슈나 사람의 작업우로 동시에 replication이 재시도 되도록 하면 문제가 발생할수 있음

## 권장설정
- max client 설정을 높게 설정 (50000)
- rdb/aof설정 off
- 특정 command disable
  - keys
  - aws는 이미되어잇음
- 적절한 ziplist 설정하기

## 데이터 분산 방법
- consistent hashing
 - scale out 되더라도 데이터의 이동량을 최소화하기 위해서 키의 hash의 값이 가장가까운 서버로 할당

## sharding
- 데이터를 어떻게 나누고 찾을것인가?
- Range (1~5000) (5001~10000) ~
  - 확장이 편하나 서버마다 데이터 보유의 편차가 심할수 있다
  - 서버 데이터의 이동이 쉽지 않다
- Indexed
  - 해당 key가 어디에 저장되어야할 관리서버다 따로 존재

## Cluster
- hash 기반으로 slot 16384로 구분
- slot = crc16(key) % 16384
- Library의 의존성이 있음
- slot 단위의 데이터관리

단점
- 메모리 사용령이 더 많음
- migration 자체는 관리자가 시점을 결정해야함
- library 구현이 필요함

## Fail Over
- coordinator
  - zookeeper 이용 health checker
  - 해당 기능을 이용하도록 개발이 필요하다
- VIP/DNS
  - 가상IP/DNS를 할당하여 어디로 갈지 알려준다
- cluster

## Monitoring
- Redis Info
  - RSS
  - used memory
  - connection 수 (single thread 이기 떄문에 잦은 connection 이슈일 가능성)
  - 초당 처리 요청수
- System
  - cpu
  - disk
  - network rx/tx

## CPU가 100%를 칠경우
- 처리량이 매우 많다면 스펙업
- monitor 명령어를 통해 특정 패턴을 파악하는 것이 필요

* 앞단에서 cache가 있지만 혹시나 서비스가 불가능하게되더라도 DB에서 받아줄수 있어야한다
* RDB/AOF가 필요하다면 Secondary에서만 구동