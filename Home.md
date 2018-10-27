# 개발파트



![프로젝트 컨셉이미지](https://github.com/GnuVill-HUFS/2018-Academic-Seminar/blob/master/img/concept_image.png?raw=true)

백엔드 언어 : Python

웹서버 :  Flask로 구현합니다.

운영체제 :  Ubuntu 16.04 (라즈베리파이의 라즈비안과 같은 계열)



모든 프론트엔드 : 임우영 (1명)

1.1 ~ 1.2 (어시스턴트 킷 개발 모두) :   노아론   (1명)

1.3 ~ 2,  5,  6 (Flask 서버개발 모두) :       (1명)

3, 4 , (주 Pyserial, Flask-Pyserial-Arudino 간 연결) :     (2명)

아두이노 관련 모두 :    이새하  (1명)



본인이 사용한 라이브러리/프레임워크는 모두 

다른사람이 알아볼 수 있도록 `requirements.txt` 파일로 명시합니다.



*** 서로간의 맞물리는 부분은 개발 시작 전, 사전에 정의합니다. ***

**따라서, 프로젝트의 전체흐름을 모두 파악해야합니다.**

서로간의 전달인자 꼭 사전에 정의해두고 개발하여  호환되지 않는 코드가 되지않도록 유의합시다







테스팅은 개발환경 통일을 위해 Docker 사용합니다. (아래 설명 참고)



***각자의 파트에 책임을 다합니다***













-----




[Docker 참고 http://tech.cloudz-labs.io/posts/docker/docker-start/](http://tech.cloudz-labs.io/posts/docker/docker-start/)

[Docker 자세한 참고(필독바람)](http://pyrasis.com/Docker/Docker-HOWTO)



# Docker 사용법

pull, commit, ps 



일반적인 도커 사용방법

```sh
docker run -v /e/roharon98/project:/home/project --rm -it 도커이미지
```



포트 사용해서

```sh
docker run -v /e/roharon98/project:/home/project --rm -it -p 외부포트:내부포트 도커이미지
```



컨테이너 삭제 방법

```sh
docker rm 컨테이너ID
```



컨테이너 중지 방법

```sh
docker stop 컨테이너ID
```



작업한 이미지 파일 생성

```sh
docker commit <옵션> <컨테이너 이름> <이미지 이름>:<태그>
```






| 옵션              | 설명                                                         |
| ----------------- | ------------------------------------------------------------ |
| --detach, -d      | 컨테이너를 실행할 때 백그라운드("detached mode")로 실행할 지에 대한 여부를 설정합니다. -d 옵션을 사용하면 백그라운드로 실행되며 기본 설정은 포그라운드 모드입니다. 포그라운드 모드로 실행하면 표준 입력, 출력 및 오류가 콘솔에 보여질 수 있습니다. |
| --env, -e         | 컨테이너를 실행할 때 간단한 환경 변수를 설정합니다. (배열 사용 불가) Dockerfile에 정의된 변수는 덮어씁니다. |
| --link            | 해당 컨테이너로 다른 컨테이너를 연결합니다. Docker 는 환경 변수나 호스트 파일을 통해 소스 컨테이너의 연결 정보를 해당 컨테이너로 노출합니다. 소스 컨테이너의 환경변수가 공유되기 때문에 보안에 취약하므로 해당 옵션을 통한 연결은 권장되지 않는 방식입니다. network를 정의하여 사용하기를 권장합니다. |
| --publish, -p     | 컨테이너의 포트를 호스트의 특정 포트나 특정 범위를 지정하여 매핑하여 publish합니다. |
| --publish-all, -P | 컨테이너 내부의 모든 포트를 호스트의 임시 포트 범위 내의 임의의 포트에 매핑하여 publish합니다. |
| --volume, -v      | bind 방식으로 호스트 디렉토리에 컨테이너의 데이터를 마운트합니다. |
| --mount           | 이 옵션은 volume, bind, tmpfs 세가지 방식으로 마운트하도록 지원합니다. --volume 플래그가 지원하는 대부분의 옵션을 지원하지만 문법에 차이가 있습니다. --volume 플래그보다 --mount 플래그의 사용을 권장합니다. |
| -it               | Docker 는 컨테이너에 bash 쉘을 생성하여 컨테이너의 STDIN에 연결된 가상 TTY을 할당합니다. |



