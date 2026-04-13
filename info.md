# 터미널 조작 로그 기록

> 기본 파일 시스템 명령어 실습 기록
> 실습 환경: macOS / OrbStack

---

## Docker 환경 확인

### `docker info` — Docker 시스템 정보 조회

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
 Kernel Version: 6.17.8-orbstack-00308-g8f9c941121b1
 Operating System: OrbStack
 OSType: linux
 Architecture: x86_64
 CPUs: 6
 Total Memory: 15.67GiB
 Name: orbstack
```

### `docker images` — 이미지 목록 조회

```bash
$ docker images
```

```
REPOSITORY   TAG       IMAGE ID   CREATED   SIZE
```

> 등록된 이미지 없음

### `docker ps` — 실행 중인 컨테이너 목록 조회

```bash
$ docker ps
```

```
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

> 실행 중인 컨테이너 없음

---

## 파일 시스템 조작

### 1. 현재 위치 확인 — `pwd`

현재 작업 디렉토리의 절대 경로를 출력한다.

```bash
$ pwd
```

```
/Users/ming08209734
```

---

### 2. 목록 확인 (숨김 파일 포함) — `ls -al`

- `-a` : `.`으로 시작하는 숨김 파일 포함
- `-l` : 권한, 소유자, 크기, 날짜 등 상세 정보 출력

```bash
$ ls -al
```

```
total 88
drwxr-x---+ 25 ming08209734  ming08209734    800  4 13 20:53 .
drwxr-xr-x   7 root          admin           224  4 13 20:27 ..
-r--------   1 ming08209734  ming08209734      8  4 13 20:27 .CFUserTextEncoding
drwx------   7 ming08209734  ming08209734    224  4 13 20:53 .claude
-rw-------   1 ming08209734  ming08209734  20334  4 13 20:53 .claude.json
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:28 .docker
-rw-r--r--@  1 ming08209734  ming08209734   6148  4 13 20:42 .DS_Store
drwxr-xr-x  10 ming08209734  ming08209734    320  4 13 20:28 .orbstack
drwxr-xr-x   3 ming08209734  ming08209734     96  4 13 20:28 .ssh
drwx------+  2 ming08209734  ming08209734     64  4 13 20:28 .Trash
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:42 .vscode
drwx------   3 ming08209734  ming08209734     96  4 13 20:29 .zsh_sessions
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Desktop
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Documents
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Downloads
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:51 e1-1
-rw-r--r--@  1 ming08209734  ming08209734   3022  4 13 20:54 info.md
-rw-r--r--   1 ming08209734  ming08209734     53  4 13 20:53 info.mf
-rw-r--r--   1 ming08209734  ming08209734   2702  4 13 20:48 info.nd
drwx------@ 76 ming08209734  ming08209734   2432  4 13 20:33 Library
drwx------   3 ming08209734  ming08209734     96  4 13 20:27 Movies
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Music
drwx------   4 ming08209734  ming08209734    160  4 13 20:28 OrbStack
drwx------+  4 ming08209734  ming08209734    128  4 13 20:28 Pictures
drwxr-xr-x+  4 ming08209734  ming08209734    128  4 13 20:27 Public
```

---

### 3. 디렉토리 이동 — `cd`

`cd` 명령어로 디렉토리를 이동한다. 인자 없이 실행하면 홈 디렉토리(`~`)로 이동한다.

```bash
$ cd
```

> 출력 없음 — 홈 디렉토리(`/Users/ming08209734`)로 이동

---

### 4. 빈 파일 생성 — `touch`

`touch` 명령어로 내용이 없는 빈 파일을 생성한다.

```bash
$ touch a.txt
```

**생성 전**

```
total 96
drwxr-x---+ 25 ming08209734  ming08209734    800  4 13 20:53 .
drwxr-xr-x   7 root          admin           224  4 13 20:27 ..
-r--------   1 ming08209734  ming08209734      8  4 13 20:27 .CFUserTextEncoding
drwx------   7 ming08209734  ming08209734    224  4 13 20:53 .claude
-rw-------   1 ming08209734  ming08209734  20334  4 13 20:53 .claude.json
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:28 .docker
-rw-r--r--@  1 ming08209734  ming08209734   6148  4 13 20:42 .DS_Store
drwxr-xr-x  10 ming08209734  ming08209734    320  4 13 20:28 .orbstack
drwxr-xr-x   3 ming08209734  ming08209734     96  4 13 20:28 .ssh
drwx------+  2 ming08209734  ming08209734     64  4 13 20:28 .Trash
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:42 .vscode
drwx------   3 ming08209734  ming08209734     96  4 13 20:29 .zsh_sessions
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Desktop
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Documents
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Downloads
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:51 e1-1
-rw-r--r--@  1 ming08209734  ming08209734   4810  4 13 20:56 info.md
-rw-r--r--   1 ming08209734  ming08209734     56  4 13 20:55 info.mf
-rw-r--r--   1 ming08209734  ming08209734   2702  4 13 20:48 info.nd
drwx------@ 76 ming08209734  ming08209734   2432  4 13 20:33 Library
drwx------   3 ming08209734  ming08209734     96  4 13 20:27 Movies
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Music
drwx------   4 ming08209734  ming08209734    160  4 13 20:28 OrbStack
drwx------+  4 ming08209734  ming08209734    128  4 13 20:28 Pictures
drwxr-xr-x+  4 ming08209734  ming08209734    128  4 13 20:27 Public
```

**생성 후**

```
total 96
drwxr-x---+ 25 ming08209734  ming08209734    800  4 13 20:53 .
drwxr-xr-x   7 root          admin           224  4 13 20:27 ..
-r--------   1 ming08209734  ming08209734      8  4 13 20:27 .CFUserTextEncoding
drwx------   7 ming08209734  ming08209734    224  4 13 20:53 .claude
-rw-------   1 ming08209734  ming08209734  20334  4 13 20:53 .claude.json
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:28 .docker
-rw-r--r--@  1 ming08209734  ming08209734   6148  4 13 20:42 .DS_Store
drwxr-xr-x  10 ming08209734  ming08209734    320  4 13 20:28 .orbstack
drwxr-xr-x   3 ming08209734  ming08209734     96  4 13 20:28 .ssh
drwx------+  2 ming08209734  ming08209734     64  4 13 20:28 .Trash
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:42 .vscode
drwx------   3 ming08209734  ming08209734     96  4 13 20:29 .zsh_sessions
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Desktop
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Documents
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Downloads
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:51 e1-1
-rw-r--r--@  1 ming08209734  ming08209734   6565  4 13 20:57 info.md
-rw-r--r--   1 ming08209734  ming08209734     56  4 13 20:55 info.mf
-rw-r--r--   1 ming08209734  ming08209734   2702  4 13 20:48 info.nd
drwx------@ 76 ming08209734  ming08209734   2432  4 13 20:33 Library
drwx------   3 ming08209734  ming08209734     96  4 13 20:27 Movies
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Music
drwx------   4 ming08209734  ming08209734    160  4 13 20:28 OrbStack
drwx------+  4 ming08209734  ming08209734    128  4 13 20:28 Pictures
drwxr-xr-x+  4 ming08209734  ming08209734    128  4 13 20:27 Public
```

---

### 5. 파일 복사 — `cp`

`cp <원본> <복사본>` 형식으로 파일을 복사한다. 원본 파일은 그대로 유지된다.

```bash
$ cp a.txt a_copy.txt
```

**복사 후** (a.txt와 a_copy.txt가 함께 존재)

```
...
-rw-r--r--   1 ming08209734  ming08209734     17  4 13 20:59 a_copy.txt
-rw-r--r--   1 ming08209734  ming08209734     17  4 13 20:58 a.txt
...
```

> `a.txt`(원본)는 그대로 유지되고, 동일한 내용의 `a_copy.txt`가 새로 생성됨

---

### 6. 파일 이동 / 이름 변경 — `mv`

`mv <원본> <대상>` 형식으로 파일을 이동하거나 이름을 변경한다.
같은 디렉토리 내에서 사용하면 이름 변경 역할을 한다.

```bash
$ mv a.txt b.txt
```

**변경 전** (a.txt와 a_copy.txt 존재)

```
total 120
drwxr-x---+ 27 ming08209734  ming08209734    864  4 13 20:59 .
drwxr-xr-x   7 root          admin           224  4 13 20:27 ..
-r--------   1 ming08209734  ming08209734      8  4 13 20:27 .CFUserTextEncoding
drwx------   7 ming08209734  ming08209734    224  4 13 20:53 .claude
-rw-------   1 ming08209734  ming08209734  20334  4 13 20:53 .claude.json
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:28 .docker
-rw-r--r--@  1 ming08209734  ming08209734   6148  4 13 20:42 .DS_Store
drwxr-xr-x  10 ming08209734  ming08209734    320  4 13 20:28 .orbstack
drwxr-xr-x   3 ming08209734  ming08209734     96  4 13 20:28 .ssh
drwx------+  2 ming08209734  ming08209734     64  4 13 20:28 .Trash
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:42 .vscode
drwx------   3 ming08209734  ming08209734     96  4 13 20:29 .zsh_sessions
-rw-r--r--   1 ming08209734  ming08209734     17  4 13 20:59 a_copy.txt
-rw-r--r--   1 ming08209734  ming08209734     17  4 13 20:58 a.txt
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Desktop
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Documents
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Downloads
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:51 e1-1
-rw-r--r--@  1 ming08209734  ming08209734   8360  4 13 21:00 info.md
-rw-r--r--   1 ming08209734  ming08209734     56  4 13 20:55 info.mf
-rw-r--r--   1 ming08209734  ming08209734   2702  4 13 20:48 info.nd
drwx------@ 76 ming08209734  ming08209734   2432  4 13 20:33 Library
drwx------   3 ming08209734  ming08209734     96  4 13 20:27 Movies
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Music
drwx------   4 ming08209734  ming08209734    160  4 13 20:28 OrbStack
drwx------+  4 ming08209734  ming08209734    128  4 13 20:28 Pictures
drwxr-xr-x+  4 ming08209734  ming08209734    128  4 13 20:27 Public
```

**변경 후** (a.txt → b.txt 이름 변경됨)

```
total 120
drwxr-x---+ 27 ming08209734  ming08209734    864  4 13 21:00 .
drwxr-xr-x   7 root          admin           224  4 13 20:27 ..
-r--------   1 ming08209734  ming08209734      8  4 13 20:27 .CFUserTextEncoding
drwx------   7 ming08209734  ming08209734    224  4 13 20:53 .claude
-rw-------   1 ming08209734  ming08209734  20334  4 13 20:53 .claude.json
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:28 .docker
-rw-r--r--@  1 ming08209734  ming08209734   6148  4 13 20:42 .DS_Store
drwxr-xr-x  10 ming08209734  ming08209734    320  4 13 20:28 .orbstack
drwxr-xr-x   3 ming08209734  ming08209734     96  4 13 20:28 .ssh
drwx------+  2 ming08209734  ming08209734     64  4 13 20:28 .Trash
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:42 .vscode
drwx------   3 ming08209734  ming08209734     96  4 13 20:29 .zsh_sessions
-rw-r--r--   1 ming08209734  ming08209734     17  4 13 20:59 a_copy.txt
-rw-r--r--   1 ming08209734  ming08209734     17  4 13 20:58 b.txt
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Desktop
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Documents
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Downloads
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:51 e1-1
-rw-r--r--@  1 ming08209734  ming08209734  10251  4 13 21:00 info.md
-rw-r--r--   1 ming08209734  ming08209734     56  4 13 20:55 info.mf
-rw-r--r--   1 ming08209734  ming08209734   2702  4 13 20:48 info.nd
drwx------@ 76 ming08209734  ming08209734   2432  4 13 20:33 Library
drwx------   3 ming08209734  ming08209734     96  4 13 20:27 Movies
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Music
drwx------   4 ming08209734  ming08209734    160  4 13 20:28 OrbStack
drwx------+  4 ming08209734  ming08209734    128  4 13 20:28 Pictures
drwxr-xr-x+  4 ming08209734  ming08209734    128  4 13 20:27 Public
```

> `a.txt`가 사라지고 `b.txt`로 이름이 변경됨. `a_copy.txt`는 그대로 유지됨

---

### 7. 파일 삭제 — `rm`

`rm` 명령어로 파일을 삭제한다.
- `-r` : 디렉토리를 재귀적으로 삭제
- `-f` : 확인 메시지 없이 강제 삭제

```bash
$ rm -rf a.txt
```

**삭제 전** (a_copy.txt, b.txt 존재)

```
total 128
drwxr-x---+ 27 ming08209734  ming08209734    864  4 13 21:00 .
drwxr-xr-x   7 root          admin           224  4 13 20:27 ..
-r--------   1 ming08209734  ming08209734      8  4 13 20:27 .CFUserTextEncoding
drwx------   7 ming08209734  ming08209734    224  4 13 20:53 .claude
-rw-------   1 ming08209734  ming08209734  20334  4 13 20:53 .claude.json
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:28 .docker
-rw-r--r--@  1 ming08209734  ming08209734   8196  4 13 21:01 .DS_Store
drwxr-xr-x  10 ming08209734  ming08209734    320  4 13 20:28 .orbstack
drwxr-xr-x   3 ming08209734  ming08209734     96  4 13 20:28 .ssh
drwx------+  2 ming08209734  ming08209734     64  4 13 20:28 .Trash
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:42 .vscode
drwx------   3 ming08209734  ming08209734     96  4 13 20:29 .zsh_sessions
-rw-r--r--   1 ming08209734  ming08209734     17  4 13 20:59 a_copy.txt
-rw-r--r--   1 ming08209734  ming08209734     17  4 13 20:58 b.txt
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Desktop
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Documents
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Downloads
drwxr-xr-x   5 ming08209734  ming08209734    160  4 13 20:51 e1-1
-rw-r--r--@  1 ming08209734  ming08209734  12154  4 13 21:01 info.md
-rw-r--r--   1 ming08209734  ming08209734     56  4 13 20:55 info.mf
-rw-r--r--   1 ming08209734  ming08209734   2702  4 13 20:48 info.nd
drwx------@ 76 ming08209734  ming08209734   2432  4 13 20:33 Library
drwx------   3 ming08209734  ming08209734     96  4 13 20:27 Movies
drwx------+  3 ming08209734  ming08209734     96  4 13 20:27 Music
drwx------   4 ming08209734  ming08209734    160  4 13 20:28 OrbStack
drwx------+  4 ming08209734  ming08209734    128  4 13 20:28 Pictures
drwxr-xr-x+  4 ming08209734  ming08209734    128  4 13 20:27 Public
```

> `rm` 명령어로 삭제한 파일은 휴지통 없이 즉시 영구 삭제됨. `-rf` 옵션은 복구 불가 삭제이므로 주의가 필요함
