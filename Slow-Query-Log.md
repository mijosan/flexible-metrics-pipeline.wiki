성능 튜닝의 시작은 시스템 내에서 성능 저하의 원인을 정확히 파악하는 것에서 출발합니다. 이러한 느린 쿼리들을 식별하고 분석하는 과정이 필수적인데 이런 문맥에서 Slow Query Log의 중요성이 부각됩니다. 이 로그는 시스템의 성능 저하에 직접적인 영향을 미치는 쿼리들을 기록함으로써, 성능 튜닝을 위한 시작점을 제공합니다.

## Slow Query Log 활성화
Slow Query Log는 기본적으로 비활성화되어 있습니다.
Slow Query Log를 활성화하려, slow_query_log 시스템 변수를 1로 설정해야 합니다. 이는 SET GLOBAL을 사용하여 동적으로 변경할 수 있습니다.

```cpp
SET GLOBAL slow_query_log=1;
```

서버를 시작하기 전에 옵션 파일의 서버 옵션 그룹에서도 설정할 수 있습니다. 
```cpp
[mariadb]
...
slow_query_log
```

## Slow Query Log 파일 이름 설정
기본적으로 Slow Query Log는 datadir 디렉토리 내의 ${hostname}-slow.log 파일에 기록됩니다. 하지만 이는 변경될 수 있습니다.

느린 쿼리 로그 파일 이름을 설정하는 한 가지 방법은 slow_query_log_file 시스템 변수를 설정하는 것입니다. 이 또한 SET GLOBAL을 사용하여 동적으로 변경할 수 있습니다.

```cpp
SET GLOBAL slow_query_log_file='mariadb-slow.log';
```

서버를 시작하기 전에 옵션 파일의 서버 옵션 그룹에서도 설정할 수 있습니다. 
```cpp
[mariadb]
...
slow_query_log
slow_query_log_file=mariadb-slow.log
```

상대 경로를 사용하는 경우, slow_query_log_file은 datadir 디렉토리에 대한 상대적인 경로입니다.

하지만 slow_query_log_file 시스템 변수는 절대 경로도 될 수 있습니다. 
```cpp
[mariadb]
...
slow_query_log
slow_query_log_file=/var/log/mysql/mariadb-slow.log
```

## Slow Query Log 출력 형태 설정
Slow Query Log는 디스크에 있는 파일로 기록되거나, mysql 데이터베이스의 slow_log 테이블로 기록될 수 있습니다. 기본적으로 파일형태로 출력 되지만 다른 형태로 변경하려면 log_output 시스템 변수를 설정하면 됩니다.

**파일 형태**
```cpp
SET GLOBAL log_output='FILE';
```

서버를 시작하기 전에 옵션 파일의 서버 옵션 그룹에서도 설정할 수 있습니다.
```cpp
[mariadb]
...
log_output=FILE
slow_query_log
slow_query_log_file=slow-queries.log
```

**테이블 형태**
```cpp
SET GLOBAL log_output='TABLE';
```

서버를 시작하기 전에 옵션 파일의 서버 옵션 그룹에서도 설정할 수 있습니다.
```cpp
[mariadb]
...
log_output=TABLE
slow_query_log
```

조회 쿼리
```cpp
SELECT * FROM mysql.slow_log
```

## Slow Query Log 비활성화
비활성화하려면 slow_query_log 시스템 변수를 0으로 설정하면 됩니다.
```cpp
SET SESSION slow_query_log=0;
```

특정 유형의 문장에 대해 천천히 질의하는 로그를 비활성화하는 것도 가능합니다. MariaDB 10.3.1 버전 이후부터 log_slow_disabled_statements 시스템 변수를 설정하여 특정 문장 유형의 로깅을 비활성화할 수 있습니다. 이 옵션은 동적으로 설정할 수 없고 서버가 시작되기 전에 옵션 파일의 서버 옵션 그룹에 설정해야 합니다.

```cpp
[mariadb]
...
log_output=FILE
general_log
general_log_file=queries.log
log_slow_disabled_statements='admin,call,slave,sp'
```

## Slow Query Log 시간 정의

Slow Query Log 를 정의하는 시간은 long_query_time 시스템 변수를 설정하여 구성할 수 있습니다. 이 값은 초 단위이며, 선택적으로 밀리초 컴포넌트를 사용할 수 있습니다. 기본값은 10초입니다. 글로벌 설정으로 동적으로 변경할 수도 있습니다. 

```cpp
SET GLOBAL long_query_time=5.0;
```

또한, 서버가 시작되기 전에 옵션 파일의 서버 옵션 그룹에서 설정할 수 있습니다.

```cpp
[mariadb]
...
log_output=FILE
slow_query_log
slow_query_log_file=slow-queries.log
long_query_time=5.0
```