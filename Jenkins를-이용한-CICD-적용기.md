# Jenkins 설치

1. 젠킨스는 java기반으로 만들어졌기 때문에 JDK를 먼저 설정해야한다
    
    ```
    ✅ Jenkins의 최신버전은 openJDK 17버전을 필요로 한다.
    ```
    
2. 젠킨스는 기본 8080포트이기 때문에 방화벽해제(클라우드 서버는 포트포워딩 정책을 사용)
3. 처음 들어가면 다음과 같이 비밀번호를 요구한다. 비밀번호는 아래의 디렉토리에 저장되어있다.
    
    `cat /var/lib/jenkins/secrets/initialAdminPassword` 
    
    ![unlockJenkins](https://github.com/user-attachments/assets/31985741-83b3-4b61-b642-e79dd4ac87b6)



1. Install suggested plugins로 젠킨스 플러그인 설치
    
    ![customize](https://github.com/user-attachments/assets/3df2635b-e064-4374-b03b-8eca3f8cc718)

    
2. 회원가입은 자신이 사용할 `계정명`, `암호` 를 설정하면 설치는 끝난다.

# git webhook 설정

## 토큰생성

- github-developer setting에서 토큰(personal access token)을 생성해야한다.
    
    ```
    📌 아래처럼 repo_hook만 사용해도 무방하다. 만들고 복사를 안해놓으면 재생성해야하므로 꼭 메모해놓기
    ```
    
    ![gitrole](https://github.com/user-attachments/assets/43a0d371-8b29-4975-99e8-e2f5bfbf7ccb)



- 배포할 repo의 Settings-Webhooks페이지에서 Add webhook으로 훅 추가
- URL과 Content type만 바꾸고 나머지는 default 값으로 놔두면된다.
    
    ![hookurl](https://github.com/user-attachments/assets/f8a4e0eb-587f-4d35-8870-1a170973c650)

    

## 젠킨스 설정(job 추가)

- 젠킨스로 돌아가서 Jenkins관리 - Credentials 페이지로 이동
- 아래의 탭이 나오는데 global로 이동하여 Add credentials 클릭!
    
    ![globalstore](https://github.com/user-attachments/assets/f7c1b1e9-bdac-4c55-a457-68cc1968645f)

    
- username = github nickname, password = github token
- 젠킨스 메인 페이지로가서 Create a job → Freestyle project로 프로젝트 생성(이름은 자유)
- 아래처럼 깃허브주소, 위에서 등록한 유저정보, 자동배포할 브랜치를 설정(우리는 main으로 사용할 예정)

    ![jenkinsuser](https://github.com/user-attachments/assets/a1b54b7d-bdc5-4f16-a7b4-975e16ad0da3)


## CI 과정

- 기본적으로 배포할서버, 젠킨스서버 모두 도커를 설치해야함
    
    [docker 공식문서](https://docs.docker.com/desktop/install/linux/ubuntu/)
    
- 실행할 프로젝트의 환경, 위치, 빌드 커맨드를 dockerfile로 생성
    
    ```bash
    dockerfile
    #node환경 세팅
    FROM node:20.0.0
    
    #프로젝트 파일 디렉토리
    WORKDIR /user/src/app
    
    COPY package*.json ./
    
    #패키지설치
    RUN npm install
    
    COPY . .
    
    #프로젝트 빌드
    ##RUN npm run build
    
    #빌드파일 실행 커맨드
    CMD ["node","App.js"]
    ```
    
- push한 뒤에 실행할 CI쉘스크립트를 아래에 작성
    
    ```bash
    #쉘에 입력한다는 뜻
    #!/bin/bash 
    
    # 환경 변수 설정
    DOCKER_IMAGE_TAG="${이미지이름}:${버전}"
    
    # Docker Hub 로그인 정보 설정
    DOCKER_USERNAME="도커허브 ID"
    DOCKER_PASSWORD="도커허브 비밀번호"
    
    # Docker 이미지가 이미 있는 경우 삭제
    docker image rm -f "${DOCKER_IMAGE_TAG}"
    
    # Docker 이미지 빌드
    docker build -t "${DOCKER_IMAGE_TAG}" .
    if [ $? -eq 0 ]; then
        echo "Docker build 성공"
    
        # Docker Hub 로그인
        echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin
    
        # Docker 이미지 푸시
        if [ $? -eq 0 ]; then
            docker push "${DOCKER_IMAGE_TAG}"
            echo "Docker Hub에 이미지 푸시 성공"
        else
            echo "Docker Hub 로그인 실패"
            exit 1
        fi
    else
        echo "Docker build 실패"
        exit 1
        fi

    ```
    
    ![ci](https://github.com/user-attachments/assets/d39fcf3e-f96e-4f9b-a993-152e8b46dce2)

    

> 서버가 다르면 SSH설정을 해줘야하지만 서버를 하나만 사용하기 떄문에 생략
> 
- ci만 빌드해보면 docker hub에서 이미지 검색가능
- 아래처럼 빌드후에 CD실행 프로젝트를 생성해야함(아래에 기술)
    
    ![cd](https://github.com/user-attachments/assets/b502950a-0406-4fb2-abe4-c33ee075fecc)

    

## CD과정

- Dashboard로 가서 Add item클릭
- 다른 설정없이 build script만 작성
    ```bash
    #CI에서 업로드했던 이미지 태그
    DOCKER_IMAGE_TAG="${이미지 이름}:${버전}"
    CONTAINER_NAME="${컨테이너이름}"
    if docker image inspect "$DOCKER_IMAGE_TAG" &>/dev/null; then
        echo "이미지 '$DOCKER_IMAGE_TAG'를 찾았습니다. 삭제 중..."
        docker rmi -f "$DOCKER_IMAGE_TAG"
        fi
        
        echo "이미지 '$DOCKER_IMAGE_TAG'를 pull 중..."
        docker pull "$DOCKER_IMAGE_TAG"
        
        # 컨테이너가 이미 실행 중인지 확인
        if  [ "$(docker ps -q -f name="$CONTAINER_NAME")" ]; then
        	echo "컨테이너 '$CONTAINER_NAME'를 종료 중..."
        docker stop "$CONTAINER_NAME"
        docker rm "$CONTAINER_NAME"
        echo "컨테이너 '$CONTAINER_NAME'를 종료하고 삭제했습니다."
    	fi
        # 새로운 컨테이너를 실행
    	    docker run -d -p 3000:3000 --name "$CONTAINER_NAME" "$DOCKER_IMAGE_TAG"
	    echo "컨테이너 '$CONTAINER_NAME'를 시작했습니다."
        
        exit
    ```
    
    ![cdscript](https://github.com/user-attachments/assets/d002a035-94ed-4100-9aeb-50a2eff137c4)


    
- 저장하고 위의 CI `빌드후 조치` 에서 **Build other project**로 CD프로젝트를 등록


# ⚠️오류사항

### githook에서 url 등록시에 발생한 오류

- url마지막에 /로 끝나지않으면 연결을 못하는 오류가 있음
    
    ⇒ redirect와 관련된 이슈라는 것을 찾음
    
    ```
    http://{주소}:8080/github-webhook => 오류
    http://{주소}:8080/github-webhook/ => 정상 동작
    ```
    

### **github에서 jenkins에 연결하지 못하는 오류**

- git에서 요청을 보낼때는 git의 주소로 보내기때문에 포트포워딩을 해주어야한다.
    
    [https://api.github.com/meta](https://api.github.com/meta%EC%A3%BC%EC%86%8C%EC%9D%98)로 접속하여 hooks주소를 모두 포트포워딩해주어서 해결
    
<img width="202" alt="hooksurl" src="https://github.com/user-attachments/assets/9303eada-18a7-48eb-ae09-5d4ef04fcd21">


### gitignore때문에 생기는 env오류

- 프로젝트에서 env를 읽는데 깃에는 올라가지 않아서 생기는 문제
    
    `/var/lib/jenkins/workspace/{CI 프로젝트이름}/.env` 디렉토리에 env값을 복사하면 해결

# 참고자료

[jenkins 배포 자동화](https://whiporithm.tistory.com/103)

[docker 공식문서](https://docs.docker.com/desktop/install/linux/ubuntu/)