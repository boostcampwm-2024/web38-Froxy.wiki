## 메인 도메인 설정

### 도메인 구입

froxy의 도메인은 Gabia에서 구매하였음

### NCP도메인 추가

1. VPC > Global DNS > Record로 들어가서 도메인 추가
2. 아래처럼 구매한 도메인 추가

![도메인1](https://github.com/user-attachments/assets/9a89faf8-0cbd-4f6b-8c8f-c67b61938065)

### 연결할 DNS 레코드 복사

1. 레코드타입 NS의 첫번째줄, 두번째 줄을 복사([ns1-1.ns.ncloud.com](http://ns1-1.ns.ncloud.com/),[ns1-2.ns.ncloud.com](http://ns1-2.ns.ncloud.com/))

![도메인2](https://github.com/user-attachments/assets/c55ba0ec-9d63-4ebe-8c60-3948ab4934f5)

1. 가비아에서 구매한 도메인의 네임서버 설정 페이지 이동
2. 이전에 복사한 NS레코드타입을 1,2차로 추가
    
    ![도메인3](https://github.com/user-attachments/assets/32f36ee6-873d-4415-8fb1-f58cdd31d626)    

### 공인 ip와 Dns 연결

- 이전에 ncloud도메인에서 도메인 안에서 레코드를 추가하여 아래처럼 입력(추가 후에 설정적용까지)

![도메인4](https://github.com/user-attachments/assets/c247d25b-5f3a-44f3-b183-8020aaf5b7f5)
> 여기까지 메인 도메인 연결이 끝남
> 

⚠️바로 업데이트되는 것이 아니니, `nslookup 도메인주소(www.frog-froxy.site)`로 연결되었는지 확인

## 서브 도메인 설정

### 가비아 버전

1. 가비아 등록 도메인 > DNS관리 이동
2. 레코드 수정을 눌러 아래처럼 메인도메인을 값으로 서브도메인 추가
    
    ❗메인도메인의 제일 끝에 `.` 을 붙혀야함
    
    ![도메인5](https://github.com/user-attachments/assets/0ebedb18-0ee1-412b-bc47-40ab5959b400)
    

### NCP 버전

1. 이전에 등록했던 도메인페이지에서 레코드 추가 클릭
2. 정보는 가비아와 똑같지만 NCP에서 설정할때는 메인도메인의 끝에 `.` 을 붙히지 않음
    
    ![도메인6](https://github.com/user-attachments/assets/8e1056bc-a1e7-48cf-a04f-bdc35ab14b2d)
    

> 본 프로젝트에서는 NCP버전을 사용했음
> 

### 서브도메인을 위한 nginx 설정

1. /etc/nginx/nginx.conf를 보면 /etc/nginx/sites-enabled/를 참조하겠다고 명시되어있음
    1. sites-available - 설정을 저장하지만 nginx에는 반영되지 않음
    2. sites-enabled - available에 저장된 설정을 nginx에 반영되도록 심볼릭링크를 걸어줘야함
2. `/etc/nginx/sites-available`에서 `도메인(api.frog-froxy.site)`파일을 생성
3. 아래의 파일처럼 메인도메인 → Nginx, 서브도메인 → nestjs 로 가도록 설정
    
    ```
    server {
        listen 80;
        server_name www.frog-froxy.site;
    
        location / {
            root /usr/share/nginx/html; # 정적 파일을 서빙하거나 404 응답
            index index.html;
        }
    
        error_page 404 /404.html;
    }
    
    server {
        listen 80;
        server_name api.frog-froxy.site;
    
        location / {
            proxy_pass http://localhost:3000; # NestJS 백엔드 서버
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
        }
    ```
    
4. `sudo ln -s /etc/nginx/sites-available/도메인(api.frog-froxy.site) /etc/nginx/sites-enabled/` 로 심볼링 링크 연결
5. `sudo nginx -t` 로 테스트하고 성공하면 `sudo service nginx restart` 로 재시작하여 적용