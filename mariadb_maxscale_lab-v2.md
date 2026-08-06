# MariaDB Master-Slave 복제 및 MaxScale Read/Write Split & Failover 실습 가이드

본 가이드는 Docker Compose를 이용하여 **MariaDB Master-Slave 복제 환경**을 구축하고, **MariaDB MaxScale**을 통해 Read/Write 쿼리를 분산 처리(Read/Write Split)하는 실습을 다룹니다.
또한, 마스터 노드 장애 시 자동으로 슬레이브가 마스터로 승격되는 **Auto Failover**, 기존 마스터가 복구되었을 때 자동으로 슬레이브로 편입되는 **Auto Rejoin**, 그리고 수동으로 역할을 전환하는 **Switchover**까지 단계별로 차근차근 진행합니다.

---

## 1단계: 실습 환경 준비 (Docker Compose 및 설정 파일 작성)

MariaDB Master, Slave, 그리고 MaxScale 컨테이너를 함께 띄우기 위해 `docker-compose.yaml` 파일과 MaxScale 설정 파일(`maxscale.cnf`)을 준비합니다. MaxScale의 자동 페일오버(Auto Failover) 및 자동 복구(Auto Rejoin) 기능을 완벽하게 사용하기 위해 **GTID(Global Transaction ID)** 관련 옵션을 추가했습니다.

### 1-1. 작업 디렉토리 생성 및 권한 설정

실습을 진행할 디렉토리를 생성합니다. Docker 볼륨 마운트 시 발생할 수 있는 권한 문제를 방지하기 위해 `sudo`를 사용하여 디렉토리를 생성하고 `chown`으로 소유권을 현재 사용자로 변경합니다.

```bash
# 실습 디렉토리 생성 및 소유권 변경
sudo mkdir mariadb-maxscale-lab
sudo chown -R $USER:$USER mariadb-maxscale-lab

cd mariadb-maxscale-lab

# MaxScale 설정 파일을 담을 디렉토리 생성 및 소유권 변경
sudo mkdir -p maxscale_conf
sudo chown -R $USER:$USER maxscale_conf
```

### 1-2. MaxScale 설정 파일 (`maxscale.cnf`) 생성

MaxScale이 데이터베이스 서버들을 모니터링하고 쿼리를 분산하며, 페일오버를 수행하기 위한 설정 파일입니다. 각 옵션의 역할을 자세히 확인해보세요.

`vi maxscale_conf/maxscale.cnf`

```ini
# maxscale_conf/maxscale.cnf

# [MaxScale 글로벌 설정]
[maxscale]
# MaxScale이 사용할 스레드 수를 CPU 코어 수에 맞게 자동으로 설정합니다.
threads=auto
# 관리자 API 접근을 모든 IP에서 허용합니다. (포트 8989)
admin_host=0.0.0.0
admin_port=8989
# 실습의 편의를 위해 GUI/API 통신에 HTTPS 대신 HTTP를 사용합니다.
admin_secure_gui=false

# [서버 1: Master DB 설정]
[server1]
type=server
# docker-compose에서 정의할 Master 컨테이너 이름
address=mariadb-master
# 통신 포트
port=3306
# MariaDB 백엔드 프로토콜 사용
protocol=MariaDBBackend

# [서버 2: Slave DB 설정]
[server2]
type=server
# docker-compose에서 정의할 Slave 컨테이너 이름
address=mariadb-slave
port=3306
protocol=MariaDBBackend

# [MariaDB 모니터 설정 - 핵심 모듈!]
[MariaDB-Monitor]
type=monitor
# MariaDB 복제 토폴로지를 모니터링하는 모듈
module=mariadbmon
# 모니터링할 서버 목록
servers=server1,server2
# MaxScale이 DB에 접속할 때 사용할 계정
user=maxscale_user
password=maxscale_pass
# 2000ms(2초)마다 서버 상태를 체크합니다.
monitor_interval=2000ms
# 마스터 서버에 장애가 발생하면 슬레이브를 마스터로 자동 승격시킵니다.
auto_failover=true
# 장애가 났던 기존 마스터가 다시 살아나면, 새로운 마스터의 슬레이브로 자동 연결(Rejoin)합니다.
auto_rejoin=true

# [라우터 서비스 설정 - Read/Write Split]
[Read-Write-Service]
type=service
# INSERT/UPDATE/DELETE는 마스터로, SELECT는 마스터나 슬레이브로 자동 분배하는 라우터
router=readwritesplit
servers=server1,server2
# 라우팅 시 백엔드 DB 인증에 사용할 사용자 계정
user=maxscale_user
password=maxscale_pass

# [라우터 리스너 설정 - 애플리케이션 접속 지점]
[Read-Write-Listener]
type=listener
service=Read-Write-Service
protocol=MariaDBClient
# 애플리케이션(클라이언트)은 3306이 아닌 4000번 포트로 접속합니다.
port=4000
```

### 1-3. Docker Compose 파일 작성

Master, Slave 컨테이너 실행 시 명령어(`command`)에 복제와 자동 Rejoin에 필수적인 **바이너리 로그** 및 **GTID 연동** 옵션을 추가하여 구동합니다.

`vi docker-compose.yaml`

```yaml
# docker-compose.yaml
version: "3.8"

services:
  mariadb-master:
    image: mariadb:10.11
    container_name: mariadb-master
    environment:
      MARIADB_ROOT_PASSWORD: root
    ports:
      - "13306:3306"
    # MaxScale의 Auto Rejoin을 위해 log-slave-updates와 binlog-format을 설정합니다.
    command: >
      mariadbd 
      --log-bin=mysql-bin 
      --server-id=1 
      --log-slave-updates=1 
      --binlog-format=ROW 
      --gtid-strict-mode=1

  mariadb-slave:
    image: mariadb:10.11
    container_name: mariadb-slave
    depends_on:
      - mariadb-master
    environment:
      MARIADB_ROOT_PASSWORD: root
    ports:
      - "13307:3306"
    # Slave도 추후 마스터로 승격될 수 있으므로 마스터와 동일한 바이너리 로그 옵션을 갖습니다.
    command: >
      mariadbd 
      --log-bin=mysql-bin 
      --server-id=2 
      --read-only=1 
      --log-slave-updates=1 
      --binlog-format=ROW 
      --gtid-strict-mode=1

  maxscale:
    # image 대신 build 설정을 사용하여 커스텀 이미지를 생성합니다.
    build:
      context: .
      dockerfile: Dockerfile.maxscale
    container_name: maxscale
    depends_on:
      - mariadb-master
      - mariadb-slave
    ports:
      - "4000:4000" # R/W Split 접속 포트
      - "8989:8989" # MaxScale REST API 및 관리 포트
    volumes:
      - ./maxscale_conf/maxscale.cnf:/etc/maxscale.cnf:ro
```

```bash
vi dockerfile.yaml
```

``` dockerfile
# 1. 공식 이미지 사용
FROM mariadb/maxscale:23.08

# 2. 패키지 설치를 위해 루트 권한으로 전환
USER root

# 3. yum을 사용하여 procps-ng 설치
# Red Hat 계열(UBI) 이미지는 보통 yum을 패키지 매니저로 가집니다.
RUN yum update -y && \
    yum install -y procps-ng && \
    yum clean all

# 4. 다시 maxscale 사용자로 복구
USER maxscale
```

### 1-4. 컨테이너 실행

```bash
docker compose up -d
```

실행 후 `docker ps`로 `mariadb-master`, `mariadb-slave`, `maxscale` 3개의 컨테이너가 잘 떠 있는지 확인합니다.

---

## 2단계: MariaDB Master - Slave 복제 설정

### 2-1. Master DB 설정 (복제 계정 및 MaxScale 계정 생성)

마스터 컨테이너에 접속하여 슬레이브가 접근할 복제 계정과, MaxScale이 모니터링할 계정을 만듭니다.

```bash
docker exec -it mariadb-master mariadb -u root -proot
```

```sql
-- 1. 복제용 계정 (Slave가 사용할 계정)
CREATE USER IF NOT EXISTS 'repl'@'%' IDENTIFIED BY 'repl';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';

-- 2. MaxScale 모니터링 및 라우팅용 계정
CREATE USER IF NOT EXISTS 'maxscale_user'@'%' IDENTIFIED BY 'maxscale_pass';

-- [중복 제거 및 통합] mysql DB의 시스템 테이블들에 대한 조회 권한
GRANT SELECT ON mysql.* TO 'maxscale_user'@'%';

-- [중복 제거 및 통합] 글로벌 모니터링 권한 (MariaDB 전용 모니터링 권한 포함)
GRANT SHOW DATABASES, REPLICATION CLIENT, REPLICATION SLAVE, BINLOG MONITOR, SLAVE MONITOR ON *.* TO 'maxscale_user'@'%';

-- 3. root 계정 외부 접속 허용 (MaxScale을 통한 접속용)
-- GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'root' WITH GRANT OPTION;
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'root';

-- 3. 권한 적용
FLUSH PRIVILEGES;

-- 4. 현재 마스터의 GTID 상태 확인 (이전 방식인 파일명/포지션 대신 GTID를 사용하면 관리가 훨씬 편합니다)
SELECT @@global.gtid_current_pos;
-- 이 값을 통해 Slave가 연결될 예정입니다. (실제로는 빈 값이 나올 수 있지만 설정 후 자동으로 채워집니다)
```

입력이 끝났으면 `exit`로 빠져나옵니다.

### 2-2. Slave DB 복제 연결

슬레이브 컨테이너에 접속하여 마스터를 바라보게 설정합니다. GTID 기반 복제를 사용합니다.

```bash
docker exec -it mariadb-slave mariadb -u root -proot
```

```sql
-- GTID 기반으로 Master에 연결하도록 설정합니다. (auto_rejoin 등에 훨씬 유리함)
CHANGE MASTER TO
  MASTER_HOST='mariadb-master',
  MASTER_USER='repl',
  MASTER_PASSWORD='repl',
  MASTER_USE_GTID=slave_pos;  -- 파일 위치 대신 GTID를 기준으로 데이터를 가져옵니다.

-- 복제 시작
START SLAVE;

-- 상태 확인 (Slave_IO_Running과 Slave_SQL_Running이 모두 'Yes'인지 확인합니다)
SHOW SLAVE STATUS\G
```

`exit`로 빠져나옵니다.

---

## 3단계: MaxScale 상태 확인 및 Read/Write 분산 테스트

이제 MaxScale이 두 데이터베이스를 제대로 인식하고 라우팅하는지 확인합니다.

### 3-1. MaxScale 서버 상태 확인 (maxctrl)

MaxScale 컨테이너 내부의 관리 CLI 도구인 `maxctrl`을 사용하여 현재 토폴로지를 확인합니다.

```bash
docker exec -it maxscale maxctrl list servers
```

**[정상적인 출력 결과 예시]**

```text
┌─────────┬────────────────┬──────┬─────────────┬─────────────────┬──────────────┐
│ Server  │ Address        │ Port │ Connections │ State           │ GTID         │
├─────────┼────────────────┼──────┼─────────────┼─────────────────┼──────────────┤
│ server1 │ mariadb-master │ 3306 │ 0           │ Master, Running │ 0-1-1        │
│ server2 │ mariadb-slave  │ 3306 │ 0           │ Slave, Running  │ 0-1-1        │
└─────────┴────────────────┴──────┴─────────────┴─────────────────┴──────────────┘
```

- `server1`이 **Master**, `server2`가 **Slave**로 정상 인식되어야 합니다.

### 3-2. R/W 분산(Split) 테스트

MaxScale의 라우팅 포트(`4000`번)를 통해 DB에 접속하여 테스트 테이블을 만듭니다.

```bash
# 호스트 PC에서 MaxScale 포트를 통해 접속합니다.
mysql -u root -proot -h 127.0.0.1 -P 4000
```

_(참고: 호스트에 mysql 클라이언트가 없다면 `docker exec -it maxscale mariadb -u root -proot -h 127.0.0.1 -P 4000` 로 테스트 가능합니다.)_

```sql
-- 데이터베이스 및 테이블 생성 (이는 Master로 라우팅됨)
CREATE DATABASE lab_db;
USE lab_db;
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(20), server_name VARCHAR(20));

-- 데이터 입력
INSERT INTO users (name, server_name) VALUES ('UserA', @@hostname);
INSERT INTO users (name, server_name) VALUES ('UserB', @@hostname);

-- 데이터 조회 (여러 번 실행해보세요)
-- SELECT 쿼리는 MaxScale에 의해 Master 또는 Slave 중 하나로 분산됩니다.
SELECT * FROM users;
SELECT @@hostname;
```

`SELECT @@hostname;` 쿼리를 여러 번 날려보면 결과값이 `mariadb-master`와 `mariadb-slave`로 번갈아 가며 출력되는 것을 확인할 수 있습니다. 이를 통해 **SELECT 쿼리가 분산 처리**됨을 증명합니다.

---

## 4단계: 장애 조치(Failover) 및 자동 복구(Auto Rejoin) 실습

MaxScale의 강력한 기능인 모니터링 모듈의 기능을 테스트합니다.

### 4-1. 마스터 서버 강제 다운 (Auto Failover 테스트)

마스터 컨테이너를 강제로 중지시켜 장애 상황을 만듭니다.

```bash
# 터미널 창을 열고 아래 명령어 실행
docker stop mariadb-master
```

바로 MaxScale 상태를 확인해봅니다.

```bash
docker exec -it maxscale maxctrl list servers
```

**[기대되는 상태]**

```text
┌─────────┬────────────────┬──────┬─────────────┬─────────────────┬──────────────┐
│ Server  │ Address        │ Port │ Connections │ State           │ GTID         │
├─────────┼────────────────┼──────┼─────────────┼─────────────────┼──────────────┤
│ server1 │ mariadb-master │ 3306 │ 0           │ Down            │              │
│ server2 │ mariadb-slave  │ 3306 │ 0           │ Master, Running │ 0-1-1        │
└─────────┴────────────────┴──────┴─────────────┴─────────────────┴──────────────┘
```

- `server1`은 **Down** 상태가 됩니다.
- MaxScale 설정 파일의 `auto_failover=true` 옵션에 의해, MaxScale이 알아서 **server2(기존 Slave)를 Master로 승격**시켰습니다!

MaxScale 라우터로 다시 접속하여 INSERT가 되는지 확인합니다. (새로운 마스터로 쿼리가 잘 들어갑니다.)

```bash
docker exec -it maxscale mariadb -u root -proot -h 127.0.0.1 -P 4000
```

```sql
USE lab_db;
-- 마스터가 server2(slave 컨테이너)로 승격되었기 때문에 정상적으로 쓰기(Write)가 수행됩니다.
INSERT INTO users (name, server_name) VALUES ('UserC_After_Failover', @@hostname);
SELECT * FROM users;
```

### 4-2. 죽었던 마스터 서버 재구동 (Auto Rejoin 테스트)

다운되었던 원래의 마스터(mariadb-master)를 고쳐서 다시 켰을 때 상황을 가정합니다.

```bash
docker start mariadb-master
```

잠시(약 3~5초) 기다린 후 다시 상태를 확인합니다.

```bash
docker exec -it maxscale maxctrl list servers
```

**[기대되는 상태]**

```text
┌─────────┬────────────────┬──────┬─────────────┬─────────────────┬──────────────┐
│ Server  │ Address        │ Port │ Connections │ State           │ GTID         │
├─────────┼────────────────┼──────┼─────────────┼─────────────────┼──────────────┤
│ server1 │ mariadb-master │ 3306 │ 0           │ Slave, Running  │ 0-2-3        │
│ server2 │ mariadb-slave  │ 3306 │ 0           │ Master, Running │ 0-2-3        │
└─────────┴────────────────┴──────┴─────────────┴─────────────────┴──────────────┘
```

- MaxScale 설정 파일의 `auto_rejoin=true` 옵션이 작동합니다.
- 새로 올라온 `server1`은 자신이 과거에 마스터였음을 주장하지 않고, **현재 마스터인 `server2`의 새로운 Slave로 알아서 편입(Rejoin)**됩니다. (GTID 덕분에 위치를 자동으로 찾아 복제 싱크를 맞춥니다).

### 4-3. 마스터를 수동으로 원래대로 돌려놓기 (Switchover 실습)

현재 `server2`가 마스터이지만, 인프라 관리상 다시 원래 위치인 `server1`을 마스터로 만들고 싶을 때 사용합니다. 강제 다운 없이 부드럽게 역할을 교대합니다.

```bash
# maxctrl을 통해 mariadbmon 모니터에게 Switchover 명령을 내립니다.
# 새로 마스터로 승격시킬 서버(server1)를 지정합니다.
docker exec -it maxscale maxctrl call command mariadbmon switchover MariaDB-Monitor server1
```

_(위 명령을 실행하면 MaxScale이 기존 마스터를 읽기 전용(Slave)으로 바꾸고, 지정한 서버를 마스터로 승격시키는 작업을 자동으로 처리합니다.)_

상태를 최종적으로 확인합니다.

```bash
docker exec -it maxscale maxctrl list servers
```

**[기대되는 상태]**

```text
┌─────────┬────────────────┬──────┬─────────────┬─────────────────┬──────────────┐
│ Server  │ Address        │ Port │ Connections │ State           │ GTID         │
├─────────┼────────────────┼──────┼─────────────┼─────────────────┼──────────────┤
│ server1 │ mariadb-master │ 3306 │ 0           │ Master, Running │ 0-1-5        │
│ server2 │ mariadb-slave  │ 3306 │ 0           │ Slave, Running  │ 0-1-5        │
└─────────┴────────────────┴──────┴─────────────┴─────────────────┴──────────────┘
```

- 초기 설정과 같이 **server1(mariadb-master)이 다시 Master**가 되고, **server2가 Slave**로 원복되었습니다!

---

**🎉 축하합니다!**
도커 컴포즈를 이용한 복제 환경 구성부터 MaxScale을 통한 분산 처리, 그리고 복잡한 Auto-Failover/Rejoin/Switchover 아키텍처까지 완벽하게 실습을 완료하셨습니다!
