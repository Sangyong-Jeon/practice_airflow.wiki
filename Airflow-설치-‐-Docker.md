[Apache Airflow 공식 홈페이지 - Running Airflow in Docker](https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html) 에서 참고하였습니다.

# 🚀 시작 전 (Before you begin)

1. [Docker Community Edition(CE)](https://docs.docker.com/engine/installation/)을 본인 컴퓨터에 설치합니다. OS에 따라 Airflow 컨테이너가 제대로 실행되려면 최소 4.00GB의 메모리를 사용하도록 Docker를 구성해야 할 수 있습니다.(8GB 권장) 자세한 내용은 [Windows용 Docker](https://docs.docker.com/docker-for-windows/#resources) 또는 [Mac용 Docker](https://docs.docker.com/docker-for-mac/#resources) 를 참고하세요.
2. 컴퓨터에 [Docker Compose](https://docs.docker.com/compose/install/) v2.14.0 이상을 설치합니다 . 버전을 확인하려면 `docker compose version` 명령어를 실행하세요.
```
% docker compose version
Docker Compose version v2.26.1-desktop.1
```


<br>

# 🚀 `docker-compose.yaml` 가져오기

`docker-compose.yaml` 을 가져옵니다.

```
curl -LfO 'https://airflow.apache.org/docs/apache-airflow/2.9.1/docker-compose.yaml'
```

# 🚀 환경설정 초기화 (Initializing Environment)

Airflow를 처음 시작하기 전에 환경을 준비해야합니다. 즉, 필요한 파일과 디렉토리를 생성하고 DB를 초기화해야 합니다.


### 올바른 Airflow 사용자 설정 (Setting the right Airflow user)
Linux(리눅스)에서 빠른 시작은 호스트 사용자 아이디를 알아야하고 그룹 아이디가 `0` 으로 설정되어있어야 합니다. 

그렇지 않으면 `dags`, `logs`, `plugins` 에서 생성되는 파일이 루트 사용자 소유권으로 생성됩니다. 

```
mkdir -p ./dags ./logs ./plugins ./config
echo -e "AIRFLOW_UID=$(id -u)" > .env
```

Linux(리눅스)가 아닌 다른 운영체제의 경우 AIRFLOW_UID 가 설정되지 않았다는 경고가 표시될 수 있지만 무시해도 됩니다.

이 내용이 포함된 .env 파일을 docker-compose.yaml 과 같은 폴더에 수동으로 생성하여 경고를 제거할 수 있습니다.

```
AIRFLOW_UID=50000
```

AIRFLOW_UID 는 기본적으로 50000 값이 들어갑니다.

### 데이터베이스 초기화 (Initialize the database)

모든 운영 체제에서 데이터베이스 마이그레이션을 실행하고 첫 번째 사용자 계정을 만들어야 합니다.

```
docker compose up airflow-init
```

초기화가 완료되면 다음과 같은 메시지가 표시됩니다.

```
airflow-init_1       | Upgrades done
airflow-init_1       | Admin user airflow created
airflow-init_1       | 2.9.1
start_airflow-init_1 exited with code 0
```

생성된 계정으로는 아이디 : `airflow` , 비밀번호 : `airflow` 가 만들어집니다.

# 🚀 Airflow 시작 (Running Airflow)

이제 아래 명령어로 Airflow를 실행합니다.

```
docker compose up
```

`docker ps` 명령어로 모든 프로세스가 동작하는지 확인하고, 또는 Docker Desktop으로 확인합니다.

이후 브라우저에서 `http://localhost:8080/` 으로 접근하여 로그인페이지가 보이는지 확인하고, 생성된 계정으로 로그인을 합니다.

### Airflow 컨테이너로 로그인하는 방법
1. `docker ps` 를 실행하고 airflow-scheduler-1 의 CONTAINER ID 를 추출한다. 아래 이미지에서는 `680f6e815d46` 에 해당한다.

<img width="1238" alt="image" src="https://github.com/Sangyong-Jeon/practice_airflow/assets/80039556/77d9f714-ff4c-42ce-8b4a-5c6cdbe50d38">

2. Container ID ("680f6e815d46")로 `docker exec -it 680f6e815d46 sh` 를 실행하면 쉘 모드로 들어갈 수 있고, 거기서 airflow 명령어를 실행할 수 있다.

<img width="339" alt="image" src="https://github.com/Sangyong-Jeon/practice_airflow/assets/80039556/87c15fe3-a587-4acd-86cc-41467aff683c">

3. ROOT 계정으로 로그인하려면 `docker exec -u 0 -it 680f6e815d46 sh` 를 실행한다.
