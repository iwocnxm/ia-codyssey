# 프로젝트 개요(미션 목표 요약)

## Docker 운영 / 검증 로그

### docker --version

```
ming08209734@c4r5s4 ~ % docker --version 
Docker version 28.5.2, build ecc6942
```


### docker info 

```
Client:
 Version:    28.5.2
 Context:    orbstack
 Debug Mode: false
 Plugins:
  buildx: Docker Buildx (Docker Inc.)
    Version:  v0.29.1
    Path:     /Users/ming08209734/.docker/cli-plugins/docker-buildx
  compose: Docker Compose (Docker Inc.)
    Version:  v2.40.3
    Path:     /Users/ming08209734/.docker/cli-plugins/docker-compose

Server:
 Containers: 0
  Running: 0
  Paused: 0
  Stopped: 0
 Images: 0
 Server Version: 28.5.2
 Storage Driver: overlay2
  Backing Filesystem: btrfs
  Supports d_type: true
  Using metacopy: false
  Native Overlay Diff: true
  userxattr: false
 Logging Driver: json-file
 Cgroup Driver: cgroupfs
 Cgroup Version: 2
 Plugins:
  Volume: local
  Network: bridge host ipvlan macvlan null overlay
  Log: awslogs fluentd gcplogs gelf journald json-file local splunk syslog
 CDI spec directories:
  /etc/cdi
  /var/run/cdi
 Swarm: inactive
 Runtimes: io.containerd.runc.v2 runc
 Default Runtime: runc
 Init Binary: docker-init
 containerd version: 1c4457e00facac03ce1d75f7b6777a7a851e5c41
 runc version: d842d7719497cc3b774fd71620278ac9e17710e0
 init version: de40ad0
 Security Options:
  seccomp
   Profile: builtin
  cgroupns
 Kernel Version: 6.17.8-orbstack-00308-g8f9c941121b1
 Operating System: OrbStack
 OSType: linux
 Architecture: x86_64
 CPUs: 6
 Total Memory: 15.67GiB
 Name: orbstack
 ID: 800ced61-a0a2-4029-80f4-953eff81909c
 Docker Root Dir: /var/lib/docker
 Debug Mode: false
 Experimental: false
 Insecure Registries:
  ::1/128
  127.0.0.0/8
 Live Restore Enabled: false
 Product License: Community Engine
 Default Address Pools:
   Base: 192.168.97.0/24, Size: 24
   Base: 192.168.107.0/24, Size: 24
   Base: 192.168.117.0/24, Size: 24
   Base: 192.168.147.0/24, Size: 24
   Base: 192.168.148.0/24, Size: 24
   Base: 192.168.155.0/24, Size: 24
   Base: 192.168.156.0/24, Size: 24
   Base: 192.168.158.0/24, Size: 24
   Base: 192.168.163.0/24, Size: 24
   Base: 192.168.164.0/24, Size: 24
   Base: 192.168.165.0/24, Size: 24
   Base: 192.168.166.0/24, Size: 24
   Base: 192.168.167.0/24, Size: 24
   Base: 192.168.171.0/24, Size: 24
   Base: 192.168.172.0/24, Size: 24
   Base: 192.168.181.0/24, Size: 24
   Base: 192.168.183.0/24, Size: 24
   Base: 192.168.186.0/24, Size: 24
   Base: 192.168.207.0/24, Size: 24
   Base: 192.168.214.0/24, Size: 24
   Base: 192.168.215.0/24, Size: 24
   Base: 192.168.216.0/24, Size: 24
   Base: 192.168.223.0/24, Size: 24
   Base: 192.168.227.0/24, Size: 24
   Base: 192.168.228.0/24, Size: 24
   Base: 192.168.229.0/24, Size: 24
   Base: 192.168.237.0/24, Size: 24
   Base: 192.168.239.0/24, Size: 24
   Base: 192.168.242.0/24, Size: 24
   Base: 192.168.247.0/24, Size: 24
   Base: fd07:b51a:cc66:d000::/56, Size: 64


```

실행 환경(OS/쉘/터미널, Docker 버전, Git 버전)
수행 항목 체크리스트(터미널/권한/Docker/Dockerfile/포트/볼륨/Git/GitHub)
검증 방법(어떤 명령으로 무엇을 확인했는지) + 결과 위치 링크
트러블슈팅 2건 이상(문제 → 원인 가설 → 확인 → 해결/대안)


# docker

## 도커 파일

> 도커 이미지 생성에 필요한 설정값을 담고 있는 스크립트 파일, 내부에 명시된 옵션값에 따라 실행될 컨테이너의 런타임 환경, 의존성 패키지, 실행 명령어가 정의

1. 베이스 이미지 선택 : 이미지를 구성할 때 기존 이미지를 기반으로 시작하는데, 이 이미지를 `베이스 이미지` 라고 한다. 리눅스 배포판이나 어플리케이션 실행 환경을 기본 이미지로 선택
2. 필요한 파일 및 명렁 추가 : 베이스 이미지 위에 필요한 파일과 명령을 추가한다. 파일 복사, 환경 변수 설정, 응용프로그램 설치 등의 작업을 수행할 수 있다.
3. 작업 디렉토리 설정 : 이미지 내에서 작업 디렉토리를 설정하여 파일을 추가하거나 명령을 실행하는 위치를 지정한다.
4. 명령 실행 : 이미지 내에서 실행할 명령을 정의 RUN, CMD, ENTRYPOINT 등의 명령을 사용하여 작업을 수행한다.
5. 포트 노출 : 이미지가 실행될 때 개방할 포트를 지정. EXPOSE 명령을 사용하여 컨테이너 내부에서 개방할 포트를 명시한다.
6. 이미지 메타데이터 설정 : 이미지의 메타데이터를 설정할 수 있다.

- `FROM` : 컨테이너 런타임 환경 (버전을 명시하지 않으면 최신 버전을 사용한다.)
- `WORKDIR` : 도커 컨테이너의 워크 스페이스
- `RUN`: 이미지 빌드 시점에 실행할 CLI 명령어
- `EXPOSE` : 컨테이너 실행 시 프로세스 포트
- `CMD` : 컨테이너 실행 시 실행 명렁어 (RUN과 실행 시점이 다르다. RUN은 이미지 빌드할 때)
- `VOLUME` : 호스트와 컨테이너 간 볼륨을 공유




## docker build

> 도커 이미지를 빌드하기 위해 사용되는 명령어. 이 명령을 사용하여 Dockerfile에 저장된 지시사항에 따라 이미지를 구성하고 빌드할 수 있다. 도커 이미지 빌드 과정에서 도커파일에 정의된 단계들이 순차적으로 수행되며, 최종적으로 이미지가 생성된다.



### 태그
- `-t`: 빌드된 이미지에 태그를 지정. 이미지 이름:태그 형식으로 사용.
- `-f`: 사용할 도커파일의 경로를 지정
- `-q`: 빌드 진행 상황 메시지를 출력하지 않음
- `--build-arg` : 도커파일 내에서 ARG 지시문세 전달할 빌드 인자를 지정

```
docker build -t myapp:latest .
```

이 명령어는 현재 디렉토리에 위치한 도커파일을 사용하여 `myapp`이라는 이미지를 빌드하고 태그를 `v1.0`으로 지정하는 명령어이다.


```
FROM nginx:latest
# Docker Hub에 있는 공식 nginx 이미지를 베이스로 사용한다.
# 이 이미지 안에는 이미 Nginx 웹 서버가 설치되어 있음
COPY nginx /usr/share/nginx/html
# 내 컴퓨터의 nginx 폴더를 컨테이너 내부의 /usr/share/nginx/html 경로로 복사한다.
# Nginx가 웹 페이지를 서빙하는 기본 디렉토리
```

내가 만든 HTML 파일을 Nginx 컨테이너에 올려서 웹 서버로 띄운다.


