## 파싱 모듈의 필요성

> github 공식 client octokit 모듈 사용이 호환성 문제로 인하여 rest api를 사용하게 되었고 이로 인해 gist 요청에 대한 응답의 type 추론이 되지 않는 문제가 발생했습니다. 중대한 오류를 일으키는 사항은 아니지만 이후 프론트와의 의사소통과 구현 상의 효율에 영향을 끼치는 부분이었기에 파싱 모듈을 구현하는 과정이 필요하다고 생각했습니다.
이는 type script의 장점을 최대한 활용할 수 있도록 dto로 파싱하여 응답을 필터링하고 유효성 검사를 할 수 있게 되었습니다.
> 
- GET /gist
사용자의 모든 gist 가져오기
    
    ```json
    [
    	{
    		id: string
    		description : string
    		files:[
    			{
    				file_name : string
    				raw_url : string
    				type : string
    				language : string
    				size : number
    				content : string
    			}
    		]
    		public : boolean
    		owner : {
    			login : string
    			id : number
    			avatar_url : string
    		}
    	}
    ]
    ```
    
- GET /gist/Last
사용자의 가장 최근 gist 가져오기
    
    ```json
    {
    	id: string
    	description : string
    	files:[
    		{
    			file_name : string
    			raw_url : string
    			type : string
    			language : string
    			size : number
    			content : string
    		}
    	]
    	public : boolean
    	owner : {
    		login : string
    		id : number
    		avatar_url : string
    	}
    }
    ```
    
- GET /gist/user
사용자 정보 가져오기
    
    ```json
    {
    	"id": number,
    	"avatar_url": string,
    	"login": string
    }
    ```
    
- GET /gist/:id
해당 id의 gist 정보 가져오기
    
    ```json
    {
    	"id": string,
    	"description": string,
    	"files": [
    		{
    			"file_name": string,
    			"raw_url": string
    			"type": string,
    			"language": string,
    			"size": number,
    			"content": string
    		}
    	],
    	"public" : boolean,
    	"owner":{
    		"login" : string,
    		"id" : number,
    		"avatar_url" : string
    	}
    }
    ```
    
- GET /gist/:gist_id/commits, /gist/:gist_id/commits/:pageIdx
gist의 commit 목록 가져오기
    
    ```json
    [
    	{
    		"committed_at": Date,
    		"url": string
    	}
    ]
    ```
    
- GET /gist/:gist_id/commit/:id
특정 commit의 file들 가져오기
    
    ```json
    {
    	"id": string,
    	"description": string,
    	"files": [
    		{
    			"file_name": string,
    			"raw_url": string
    			"type": string,
    			"language": string,
    			"size": number,
    			"content": string
    		}
    	],
    	"public" : boolean,
    	"owner":{
    		"login" : string,
    		"id" : number,
    		"avatar_url" : string
    	}
    }
    ```
    
- GET /gist/:gist_id/comments
gist의 comment들 가져오기
    
    ```json
    [
    	{
    		"id": number,
    		"created_at": Date,
    		"body": string,
    		"owner": {
    			"id": number,
    			"login": string,
    			"avatar_url": string
    		}
    	}
    ]
    ```
    
- Post /gist/:gist_id/comment
Body{
"comment": string
}
comment 생성
    
    ```json
    {
    	"id": number,
    	"created_at": Date,
    	"body": string,
    	"owner": {
    		"id": number,
    		"login": string,
    		"avatar_url": string
    	}
    }
    ```
    
- PATCH /gist/:gist_id/comment/:comment_id
Body{
"comment": string
}
특정 comment의 내용 수정
    
    ```json
    boolean
    ```
    
- DELETE /gist/:gist_id/comment/:comment_id
특정 comment 삭제
    
    ```json
    boolean
    ```