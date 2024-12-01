# gist

## OAuth apps의 범위

https://docs.github.com/en/enterprise-server@3.12/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps

## Editing and sharing content with gists

https://docs.github.com/en/enterprise-server@3.12/get-started/writing-on-github/editing-and-sharing-content-with-gists

- gists 생성
- gists를 forking 하고 clone 하기
    
    ** repositories의 원 주인이 아니더라도 포크&클론 가능
    
- gist를 즐겨찾기 리스트에 저장

---

# **REST API endpoints for gists**

## 신경 쓸 부분

### - 인증

token이 없는 익명 사용자들을 위해 퍼블릭 gist를 생성하고 읽을 수 있습니다.

사용자를 대신하여 gist을 읽거나 쓰기 위해서 gist OAuth 범위와 토큰이 필요합니다.

### - 데이터 잘림

API는 gist 내 각 파일의 내용을 위해 1MB까지 제공이 가능합니다.

각 파일은 `truncated` 라고 불리는 키를 가진 API를 통해 gist를 반환합니다. 만약 해당 키가 `true` 라면 파일이 너무 커서 내용의 일부분만이 `content` 안에 반환되었다는 뜻입니다.

만약 file의 전체 내용이 필요하다면 raw_url로 지정된 `GET` 요청을 할 수 있습니다.

**잘리는 경우**

- 파일들이 10MB보다 큰 경우
- 전체 파일 개수가 300개를 넘어가는 경우

** 위 경우들은 `git_pull_url` 을 통해 gist를 클론할 필요가 있기 때문에 주의해야 합니다.

## API

### 1. 인증된 사용자의 gist 리스트

해당 엔드 포인트는 아래 접근 세분화 토큰을 사용하여 동작됩니다.

- GitHub App user access tokens
- Fine-grained personal access tokens

접근 세분화 토큰은 어떤 허가도 요구하지 않습니다.

**parameters**

- Headers
    - `accept` [string]
        - `application/vnd.github+json` 로 설정하는 것이 추천됩니다.
- Query Parameters
    - `since` [string]
        - 주어진 시간 이후 가장 최근에 업데이트된 결과만 보여줍니다.
        - ISO 8601 : `YYYY-MM-DDTHH:MM:SSZ`
    - `per_page` [integer]
        - 각 페이지마다의 결과 수.(최대 100)
        - 기본값 : 30
    - `page` [integer]
        - 가져올 결과의 페이지 번호
        - 기본값 : 1

**HTTP 응답 상태 코드**
 - 200 : OK

 - 304 : Not modified

 - 403 : Forbidden

- **Request Example**
    
    GET /gists
    
    ```jsx
    // Octokit.js
    // https://github.com/octokit/core.js#readme
    const octokit = new Octokit({
      auth: 'YOUR-TOKEN'
    })
    
    await octokit.request('GET /gists', {
      headers: {
        'X-GitHub-Api-Version': '2022-11-28'
      }
    })
    ```
    
- **Response Example**
    
    ```
    Status: 200
    ```
    
    - example
        
        ```json
        [
          {
            "url": "https://HOSTNAME/gists/aa5a315d61ae9438b18d",
            "forks_url": "https://HOSTNAME/gists/aa5a315d61ae9438b18d/forks",
            "commits_url": "https://HOSTNAME/gists/aa5a315d61ae9438b18d/commits",
            "id": "aa5a315d61ae9438b18d",
            "node_id": "MDQ6R2lzdGFhNWEzMTVkNjFhZTk0MzhiMThk",
            "git_pull_url": "https://gist.github.com/aa5a315d61ae9438b18d.git",
            "git_push_url": "https://gist.github.com/aa5a315d61ae9438b18d.git",
            "html_url": "https://gist.github.com/aa5a315d61ae9438b18d",
            "files": {
              "hello_world.rb": {
                "filename": "hello_world.rb",
                "type": "application/x-ruby",
                "language": "Ruby",
                "raw_url": "https://gist.githubusercontent.com/octocat/6cad326836d38bd3a7ae/raw/db9c55113504e46fa076e7df3a04ce592e2e86d8/hello_world.rb",
                "size": 167
              }
            },
            "public": true,
            "created_at": "2010-04-14T02:15:15Z",
            "updated_at": "2011-06-20T11:34:15Z",
            "description": "Hello World Examples",
            "comments": 0,
            "user": null,
            "comments_url": "https://HOSTNAME/gists/aa5a315d61ae9438b18d/comments/",
            "owner": {
              "login": "octocat",
              "id": 1,
              "node_id": "MDQ6VXNlcjE=",
              "avatar_url": "https://github.com/images/error/octocat_happy.gif",
              "gravatar_id": "",
              "url": "https://HOSTNAME/users/octocat",
              "html_url": "https://github.com/octocat",
              "followers_url": "https://HOSTNAME/users/octocat/followers",
              "following_url": "https://HOSTNAME/users/octocat/following{/other_user}",
              "gists_url": "https://HOSTNAME/users/octocat/gists{/gist_id}",
              "starred_url": "https://HOSTNAME/users/octocat/starred{/owner}{/repo}",
              "subscriptions_url": "https://HOSTNAME/users/octocat/subscriptions",
              "organizations_url": "https://HOSTNAME/users/octocat/orgs",
              "repos_url": "https://HOSTNAME/users/octocat/repos",
              "events_url": "https://HOSTNAME/users/octocat/events{/privacy}",
              "received_events_url": "https://HOSTNAME/users/octocat/received_events",
              "type": "User",
              "site_admin": false
            },
            "truncated": false
          }
        ]
        ```
        
    - schema
        
        ```json
        {
          "type": "array",
          "items": {
            "title": "Base Gist",
            "description": "Base Gist",
            "type": "object",
            "properties": {
              "url": {
                "type": "string",
                "format": "uri"
              },
              "forks_url": {
                "type": "string",
                "format": "uri"
              },
              "commits_url": {
                "type": "string",
                "format": "uri"
              },
              "id": {
                "type": "string"
              },
              "node_id": {
                "type": "string"
              },
              "git_pull_url": {
                "type": "string",
                "format": "uri"
              },
              "git_push_url": {
                "type": "string",
                "format": "uri"
              },
              "html_url": {
                "type": "string",
                "format": "uri"
              },
              "files": {
                "type": "object",
                "additionalProperties": {
                  "type": "object",
                  "properties": {
                    "filename": {
                      "type": "string"
                    },
                    "type": {
                      "type": "string"
                    },
                    "language": {
                      "type": "string"
                    },
                    "raw_url": {
                      "type": "string"
                    },
                    "size": {
                      "type": "integer"
                    }
                  }
                }
              },
              "public": {
                "type": "boolean"
              },
              "created_at": {
                "type": "string",
                "format": "date-time"
              },
              "updated_at": {
                "type": "string",
                "format": "date-time"
              },
              "description": {
                "type": [
                  "string",
                  "null"
                ]
              },
              "comments": {
                "type": "integer"
              },
              "user": {
                "anyOf": [
                  {
                    "type": "null"
                  },
                  {
                    "title": "Simple User",
                    "description": "A GitHub user.",
                    "type": "object",
                    "properties": {
                      "name": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "email": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "login": {
                        "type": "string",
                        "examples": [
                          "octocat"
                        ]
                      },
                      "id": {
                        "type": "integer",
                        "format": "int64",
                        "examples": [
                          1
                        ]
                      },
                      "node_id": {
                        "type": "string",
                        "examples": [
                          "MDQ6VXNlcjE="
                        ]
                      },
                      "avatar_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://github.com/images/error/octocat_happy.gif"
                        ]
                      },
                      "gravatar_id": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "examples": [
                          "41d064eb2195891e12d0413f63227ea7"
                        ]
                      },
                      "url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat"
                        ]
                      },
                      "html_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://github.com/octocat"
                        ]
                      },
                      "followers_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/followers"
                        ]
                      },
                      "following_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/following{/other_user}"
                        ]
                      },
                      "gists_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/gists{/gist_id}"
                        ]
                      },
                      "starred_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/starred{/owner}{/repo}"
                        ]
                      },
                      "subscriptions_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/subscriptions"
                        ]
                      },
                      "organizations_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/orgs"
                        ]
                      },
                      "repos_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/repos"
                        ]
                      },
                      "events_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/events{/privacy}"
                        ]
                      },
                      "received_events_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/received_events"
                        ]
                      },
                      "type": {
                        "type": "string",
                        "examples": [
                          "User"
                        ]
                      },
                      "site_admin": {
                        "type": "boolean"
                      },
                      "starred_at": {
                        "type": "string",
                        "examples": [
                          "\"2020-07-09T00:17:55Z\""
                        ]
                      },
                      "user_view_type": {
                        "type": "string",
                        "examples": [
                          "public"
                        ]
                      }
                    },
                    "required": [
                      "avatar_url",
                      "events_url",
                      "followers_url",
                      "following_url",
                      "gists_url",
                      "gravatar_id",
                      "html_url",
                      "id",
                      "node_id",
                      "login",
                      "organizations_url",
                      "received_events_url",
                      "repos_url",
                      "site_admin",
                      "starred_url",
                      "subscriptions_url",
                      "type",
                      "url"
                    ]
                  }
                ]
              },
              "comments_url": {
                "type": "string",
                "format": "uri"
              },
              "owner": {
                "title": "Simple User",
                "description": "A GitHub user.",
                "type": "object",
                "properties": {
                  "name": {
                    "type": [
                      "string",
                      "null"
                    ]
                  },
                  "email": {
                    "type": [
                      "string",
                      "null"
                    ]
                  },
                  "login": {
                    "type": "string",
                    "examples": [
                      "octocat"
                    ]
                  },
                  "id": {
                    "type": "integer",
                    "format": "int64",
                    "examples": [
                      1
                    ]
                  },
                  "node_id": {
                    "type": "string",
                    "examples": [
                      "MDQ6VXNlcjE="
                    ]
                  },
                  "avatar_url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://github.com/images/error/octocat_happy.gif"
                    ]
                  },
                  "gravatar_id": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "examples": [
                      "41d064eb2195891e12d0413f63227ea7"
                    ]
                  },
                  "url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://HOSTNAME/users/octocat"
                    ]
                  },
                  "html_url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://github.com/octocat"
                    ]
                  },
                  "followers_url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://HOSTNAME/users/octocat/followers"
                    ]
                  },
                  "following_url": {
                    "type": "string",
                    "examples": [
                      "https://HOSTNAME/users/octocat/following{/other_user}"
                    ]
                  },
                  "gists_url": {
                    "type": "string",
                    "examples": [
                      "https://HOSTNAME/users/octocat/gists{/gist_id}"
                    ]
                  },
                  "starred_url": {
                    "type": "string",
                    "examples": [
                      "https://HOSTNAME/users/octocat/starred{/owner}{/repo}"
                    ]
                  },
                  "subscriptions_url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://HOSTNAME/users/octocat/subscriptions"
                    ]
                  },
                  "organizations_url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://HOSTNAME/users/octocat/orgs"
                    ]
                  },
                  "repos_url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://HOSTNAME/users/octocat/repos"
                    ]
                  },
                  "events_url": {
                    "type": "string",
                    "examples": [
                      "https://HOSTNAME/users/octocat/events{/privacy}"
                    ]
                  },
                  "received_events_url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://HOSTNAME/users/octocat/received_events"
                    ]
                  },
                  "type": {
                    "type": "string",
                    "examples": [
                      "User"
                    ]
                  },
                  "site_admin": {
                    "type": "boolean"
                  },
                  "starred_at": {
                    "type": "string",
                    "examples": [
                      "\"2020-07-09T00:17:55Z\""
                    ]
                  },
                  "user_view_type": {
                    "type": "string",
                    "examples": [
                      "public"
                    ]
                  }
                },
                "required": [
                  "avatar_url",
                  "events_url",
                  "followers_url",
                  "following_url",
                  "gists_url",
                  "gravatar_id",
                  "html_url",
                  "id",
                  "node_id",
                  "login",
                  "organizations_url",
                  "received_events_url",
                  "repos_url",
                  "site_admin",
                  "starred_url",
                  "subscriptions_url",
                  "type",
                  "url"
                ]
              },
              "truncated": {
                "type": "boolean"
              },
              "forks": {
                "type": "array",
                "items": {}
              },
              "history": {
                "type": "array",
                "items": {}
              }
            },
            "required": [
              "id",
              "node_id",
              "url",
              "forks_url",
              "commits_url",
              "git_pull_url",
              "git_push_url",
              "html_url",
              "comments_url",
              "public",
              "description",
              "comments",
              "user",
              "files",
              "created_at",
              "updated_at"
            ]
          }
        }
        ```
        

### 2. public gists 리스트

최신 업데이트 순으로 정렬된 public gists 리스트를 반환합니다.

pagination과 함께 사용할 수 있습니다.

최대 3000개의 gist들을 가져올 수 있습니다.

해당 엔드 포인트는 아래 접근 세분화 토큰을 사용하여 동작됩니다.

- GitHub App user access tokens
- Fine-grained personal access tokens

접근 세분화 토큰은 어떤 허가도 요구하지 않습니다.

**parameters**

- Headers
    - `accept` [string]
        - `application/vnd.github+json` 로 설정하는 것이 추천됩니다.
- Query Parameters
    - `since` [string]
        - 주어진 시간 이후 가장 최근에 업데이트된 결과만 보여줍니다.
        - ISO 8601 : `YYYY-MM-DDTHH:MM:SSZ`
    - `per_page` [integer]
        - 각 페이지마다의 결과 수.(최대 100)
        - 기본값 : 30
    - `page` [integer]
        - 가져올 결과의 페이지 번호
        - 기본값 : 1

**HTTP 응답 상태 코드**
 - 200 : OK

 - 304 : Not modified

 - 403 : Forbidden

 - 422 : Validation failed, or the endpoint has been spammed.

- **Request Example**
    
    GET /gists/public
    
    ```jsx
    // Octokit.js
    // https://github.com/octokit/core.js#readme
    const octokit = new Octokit({
      auth: 'YOUR-TOKEN'
    })
    
    await octokit.request('GET /gists/public', {
      headers: {
        'X-GitHub-Api-Version': '2022-11-28'
      }
    })
    ```
    
- **Response Example**
    
    ```
    Status: 200
    ```
    
    - example
        
        ```json
        [
          {
            "url": "https://HOSTNAME/gists/aa5a315d61ae9438b18d",
            "forks_url": "https://HOSTNAME/gists/aa5a315d61ae9438b18d/forks",
            "commits_url": "https://HOSTNAME/gists/aa5a315d61ae9438b18d/commits",
            "id": "aa5a315d61ae9438b18d",
            "node_id": "MDQ6R2lzdGFhNWEzMTVkNjFhZTk0MzhiMThk",
            "git_pull_url": "https://gist.github.com/aa5a315d61ae9438b18d.git",
            "git_push_url": "https://gist.github.com/aa5a315d61ae9438b18d.git",
            "html_url": "https://gist.github.com/aa5a315d61ae9438b18d",
            "files": {
              "hello_world.rb": {
                "filename": "hello_world.rb",
                "type": "application/x-ruby",
                "language": "Ruby",
                "raw_url": "https://gist.githubusercontent.com/octocat/6cad326836d38bd3a7ae/raw/db9c55113504e46fa076e7df3a04ce592e2e86d8/hello_world.rb",
                "size": 167
              }
            },
            "public": true,
            "created_at": "2010-04-14T02:15:15Z",
            "updated_at": "2011-06-20T11:34:15Z",
            "description": "Hello World Examples",
            "comments": 0,
            "user": null,
            "comments_url": "https://HOSTNAME/gists/aa5a315d61ae9438b18d/comments/",
            "owner": {
              "login": "octocat",
              "id": 1,
              "node_id": "MDQ6VXNlcjE=",
              "avatar_url": "https://github.com/images/error/octocat_happy.gif",
              "gravatar_id": "",
              "url": "https://HOSTNAME/users/octocat",
              "html_url": "https://github.com/octocat",
              "followers_url": "https://HOSTNAME/users/octocat/followers",
              "following_url": "https://HOSTNAME/users/octocat/following{/other_user}",
              "gists_url": "https://HOSTNAME/users/octocat/gists{/gist_id}",
              "starred_url": "https://HOSTNAME/users/octocat/starred{/owner}{/repo}",
              "subscriptions_url": "https://HOSTNAME/users/octocat/subscriptions",
              "organizations_url": "https://HOSTNAME/users/octocat/orgs",
              "repos_url": "https://HOSTNAME/users/octocat/repos",
              "events_url": "https://HOSTNAME/users/octocat/events{/privacy}",
              "received_events_url": "https://HOSTNAME/users/octocat/received_events",
              "type": "User",
              "site_admin": false
            },
            "truncated": false
          }
        ]
        ```
        
    - schema
        
        ```json
        {
          "type": "array",
          "items": {
            "title": "Base Gist",
            "description": "Base Gist",
            "type": "object",
            "properties": {
              "url": {
                "type": "string",
                "format": "uri"
              },
              "forks_url": {
                "type": "string",
                "format": "uri"
              },
              "commits_url": {
                "type": "string",
                "format": "uri"
              },
              "id": {
                "type": "string"
              },
              "node_id": {
                "type": "string"
              },
              "git_pull_url": {
                "type": "string",
                "format": "uri"
              },
              "git_push_url": {
                "type": "string",
                "format": "uri"
              },
              "html_url": {
                "type": "string",
                "format": "uri"
              },
              "files": {
                "type": "object",
                "additionalProperties": {
                  "type": "object",
                  "properties": {
                    "filename": {
                      "type": "string"
                    },
                    "type": {
                      "type": "string"
                    },
                    "language": {
                      "type": "string"
                    },
                    "raw_url": {
                      "type": "string"
                    },
                    "size": {
                      "type": "integer"
                    }
                  }
                }
              },
              "public": {
                "type": "boolean"
              },
              "created_at": {
                "type": "string",
                "format": "date-time"
              },
              "updated_at": {
                "type": "string",
                "format": "date-time"
              },
              "description": {
                "type": [
                  "string",
                  "null"
                ]
              },
              "comments": {
                "type": "integer"
              },
              "user": {
                "anyOf": [
                  {
                    "type": "null"
                  },
                  {
                    "title": "Simple User",
                    "description": "A GitHub user.",
                    "type": "object",
                    "properties": {
                      "name": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "email": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "login": {
                        "type": "string",
                        "examples": [
                          "octocat"
                        ]
                      },
                      "id": {
                        "type": "integer",
                        "format": "int64",
                        "examples": [
                          1
                        ]
                      },
                      "node_id": {
                        "type": "string",
                        "examples": [
                          "MDQ6VXNlcjE="
                        ]
                      },
                      "avatar_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://github.com/images/error/octocat_happy.gif"
                        ]
                      },
                      "gravatar_id": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "examples": [
                          "41d064eb2195891e12d0413f63227ea7"
                        ]
                      },
                      "url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat"
                        ]
                      },
                      "html_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://github.com/octocat"
                        ]
                      },
                      "followers_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/followers"
                        ]
                      },
                      "following_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/following{/other_user}"
                        ]
                      },
                      "gists_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/gists{/gist_id}"
                        ]
                      },
                      "starred_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/starred{/owner}{/repo}"
                        ]
                      },
                      "subscriptions_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/subscriptions"
                        ]
                      },
                      "organizations_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/orgs"
                        ]
                      },
                      "repos_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/repos"
                        ]
                      },
                      "events_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/events{/privacy}"
                        ]
                      },
                      "received_events_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/received_events"
                        ]
                      },
                      "type": {
                        "type": "string",
                        "examples": [
                          "User"
                        ]
                      },
                      "site_admin": {
                        "type": "boolean"
                      },
                      "starred_at": {
                        "type": "string",
                        "examples": [
                          "\"2020-07-09T00:17:55Z\""
                        ]
                      },
                      "user_view_type": {
                        "type": "string",
                        "examples": [
                          "public"
                        ]
                      }
                    },
                    "required": [
                      "avatar_url",
                      "events_url",
                      "followers_url",
                      "following_url",
                      "gists_url",
                      "gravatar_id",
                      "html_url",
                      "id",
                      "node_id",
                      "login",
                      "organizations_url",
                      "received_events_url",
                      "repos_url",
                      "site_admin",
                      "starred_url",
                      "subscriptions_url",
                      "type",
                      "url"
                    ]
                  }
                ]
              },
              "comments_url": {
                "type": "string",
                "format": "uri"
              },
              "owner": {
                "title": "Simple User",
                "description": "A GitHub user.",
                "type": "object",
                "properties": {
                  "name": {
                    "type": [
                      "string",
                      "null"
                    ]
                  },
                  "email": {
                    "type": [
                      "string",
                      "null"
                    ]
                  },
                  "login": {
                    "type": "string",
                    "examples": [
                      "octocat"
                    ]
                  },
                  "id": {
                    "type": "integer",
                    "format": "int64",
                    "examples": [
                      1
                    ]
                  },
                  "node_id": {
                    "type": "string",
                    "examples": [
                      "MDQ6VXNlcjE="
                    ]
                  },
                  "avatar_url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://github.com/images/error/octocat_happy.gif"
                    ]
                  },
                  "gravatar_id": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "examples": [
                      "41d064eb2195891e12d0413f63227ea7"
                    ]
                  },
                  "url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://HOSTNAME/users/octocat"
                    ]
                  },
                  "html_url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://github.com/octocat"
                    ]
                  },
                  "followers_url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://HOSTNAME/users/octocat/followers"
                    ]
                  },
                  "following_url": {
                    "type": "string",
                    "examples": [
                      "https://HOSTNAME/users/octocat/following{/other_user}"
                    ]
                  },
                  "gists_url": {
                    "type": "string",
                    "examples": [
                      "https://HOSTNAME/users/octocat/gists{/gist_id}"
                    ]
                  },
                  "starred_url": {
                    "type": "string",
                    "examples": [
                      "https://HOSTNAME/users/octocat/starred{/owner}{/repo}"
                    ]
                  },
                  "subscriptions_url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://HOSTNAME/users/octocat/subscriptions"
                    ]
                  },
                  "organizations_url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://HOSTNAME/users/octocat/orgs"
                    ]
                  },
                  "repos_url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://HOSTNAME/users/octocat/repos"
                    ]
                  },
                  "events_url": {
                    "type": "string",
                    "examples": [
                      "https://HOSTNAME/users/octocat/events{/privacy}"
                    ]
                  },
                  "received_events_url": {
                    "type": "string",
                    "format": "uri",
                    "examples": [
                      "https://HOSTNAME/users/octocat/received_events"
                    ]
                  },
                  "type": {
                    "type": "string",
                    "examples": [
                      "User"
                    ]
                  },
                  "site_admin": {
                    "type": "boolean"
                  },
                  "starred_at": {
                    "type": "string",
                    "examples": [
                      "\"2020-07-09T00:17:55Z\""
                    ]
                  },
                  "user_view_type": {
                    "type": "string",
                    "examples": [
                      "public"
                    ]
                  }
                },
                "required": [
                  "avatar_url",
                  "events_url",
                  "followers_url",
                  "following_url",
                  "gists_url",
                  "gravatar_id",
                  "html_url",
                  "id",
                  "node_id",
                  "login",
                  "organizations_url",
                  "received_events_url",
                  "repos_url",
                  "site_admin",
                  "starred_url",
                  "subscriptions_url",
                  "type",
                  "url"
                ]
              },
              "truncated": {
                "type": "boolean"
              },
              "forks": {
                "type": "array",
                "items": {}
              },
              "history": {
                "type": "array",
                "items": {}
              }
            },
            "required": [
              "id",
              "node_id",
              "url",
              "forks_url",
              "commits_url",
              "git_pull_url",
              "git_push_url",
              "html_url",
              "comments_url",
              "public",
              "description",
              "comments",
              "user",
              "files",
              "created_at",
              "updated_at"
            ]
          }
        }
        ```
        

### 3. gist 하나 가져오기

특정 gist 하나 가져오기

이 endpoint는 아래의 사용자 지정 미디어 타입을 지원합니다.

- **`application/vnd.github.raw+json`**: raw markdown을 반환합니다. 특정 미디어 타입을 보내지 않는다면 해당 설정이 기본으로 적용됩니다.
- **`application/vnd.github.base64+json`**: base64-encoded contents가 반환됩니다. gist에 유효하지 않은 UTF-8 시퀀스가 포함된 경우 유용할 수 있습니다.

해당 엔드 포인트는 아래 접근 세분화 토큰을 사용하여 동작됩니다.

- GitHub App user access tokens
- Fine-grained personal access tokens

접근 세분화 토큰은 어떤 허가도 요구하지 않습니다.

**parameters**

- Headers
    - `accept` [string]
        - `application/vnd.github+json` 로 설정하는 것이 추천됩니다.
- Path Parameters
    - `gist_id` [string]  (필수)
        - gist의 uid(고유 아이디)입니다.

**HTTP 응답 상태 코드**
 - 200 : OK

 - 304 : Not modified

 - 403 : Forbidden

 - 404 : Resource not found

- **Request Example**
    
    GET /gists/{gist_id}
    
    ```jsx
    // Octokit.js
    // https://github.com/octokit/core.js#readme
    const octokit = new Octokit({
      auth: 'YOUR-TOKEN'
    })
    
    await octokit.request('GET /gists/{gist_id}', {
      gist_id: 'GIST_ID',
      headers: {
        'X-GitHub-Api-Version': '2022-11-28'
      }
    })
    ```
    
- **Response Example**
    
    ```
    Status: 200
    ```
    
    - example
        
        ```json
        {
          "url": "https://HOSTNAME/gists/2decf6c462d9b4418f2",
          "forks_url": "https://HOSTNAME/gists/2decf6c462d9b4418f2/forks",
          "commits_url": "https://HOSTNAME/gists/2decf6c462d9b4418f2/commits",
          "id": "2decf6c462d9b4418f2",
          "node_id": "G_kwDOBhHyLdZDliNDQxOGYy",
          "git_pull_url": "https://gist.github.com/2decf6c462d9b4418f2.git",
          "git_push_url": "https://gist.github.com/2decf6c462d9b4418f2.git",
          "html_url": "https://gist.github.com/2decf6c462d9b4418f2",
          "files": {
            "README.md": {
              "filename": "README.md",
              "type": "text/markdown",
              "language": "Markdown",
              "raw_url": "https://gist.githubusercontent.com/monalisa/2decf6c462d9b4418f2/raw/ac3e6daf176fafe73609fd000cd188e4472010fb/README.md",
              "size": 23,
              "truncated": false,
              "content": "Hello world from GitHub"
            }
          },
          "public": true,
          "created_at": "2022-09-20T12:11:58Z",
          "updated_at": "2022-09-21T10:28:06Z",
          "description": "An updated gist description.",
          "comments": 0,
          "user": null,
          "comments_url": "https://HOSTNAME/gists/2decf6c462d9b4418f2/comments",
          "owner": {
            "login": "monalisa",
            "id": 104456405,
            "node_id": "U_kgDOBhHyLQ",
            "avatar_url": "https://avatars.githubusercontent.com/u/104456405?v=4",
            "gravatar_id": "",
            "url": "https://HOSTNAME/users/monalisa",
            "html_url": "https://github.com/monalisa",
            "followers_url": "https://HOSTNAME/users/monalisa/followers",
            "following_url": "https://HOSTNAME/users/monalisa/following{/other_user}",
            "gists_url": "https://HOSTNAME/users/monalisa/gists{/gist_id}",
            "starred_url": "https://HOSTNAME/users/monalisa/starred{/owner}{/repo}",
            "subscriptions_url": "https://HOSTNAME/users/monalisa/subscriptions",
            "organizations_url": "https://HOSTNAME/users/monalisa/orgs",
            "repos_url": "https://HOSTNAME/users/monalisa/repos",
            "events_url": "https://HOSTNAME/users/monalisa/events{/privacy}",
            "received_events_url": "https://HOSTNAME/users/monalisa/received_events",
            "type": "User",
            "site_admin": true
          },
          "forks": [],
          "history": [
            {
              "user": {
                "login": "monalisa",
                "id": 104456405,
                "node_id": "U_kgyLQ",
                "avatar_url": "https://avatars.githubusercontent.com/u/104456405?v=4",
                "gravatar_id": "",
                "url": "https://HOSTNAME/users/monalisa",
                "html_url": "https://github.com/monalisa",
                "followers_url": "https://HOSTNAME/users/monalisa/followers",
                "following_url": "https://HOSTNAME/users/monalisa/following{/other_user}",
                "gists_url": "https://HOSTNAME/users/monalisa/gists{/gist_id}",
                "starred_url": "https://HOSTNAME/users/monalisa/starred{/owner}{/repo}",
                "subscriptions_url": "https://HOSTNAME/users/monalisa/subscriptions",
                "organizations_url": "https://HOSTNAME/users/monalisa/orgs",
                "repos_url": "https://HOSTNAME/users/monalisa/repos",
                "events_url": "https://HOSTNAME/users/monalisa/events{/privacy}",
                "received_events_url": "https://HOSTNAME/users/monalisa/received_events",
                "type": "User",
                "site_admin": true
              },
              "version": "468aac8caed5f0c3b859b8286968",
              "committed_at": "2022-09-21T10:28:06Z",
              "change_status": {
                "total": 2,
                "additions": 1,
                "deletions": 1
              },
              "url": "https://HOSTNAME/gists/8481a81af6b7a2d418f2/468aac8caed5f0c3b859b8286968"
            }
          ],
          "truncated": false
        }
        ```
        
    - schema
        
        ```json
        {
          "title": "Gist Simple",
          "description": "Gist Simple",
          "type": "object",
          "properties": {
            "forks": {
              "deprecated": true,
              "type": [
                "array",
                "null"
              ],
              "items": {
                "type": "object",
                "properties": {
                  "id": {
                    "type": "string"
                  },
                  "url": {
                    "type": "string",
                    "format": "uri"
                  },
                  "user": {
                    "title": "Public User",
                    "description": "Public User",
                    "type": "object",
                    "properties": {
                      "login": {
                        "type": "string"
                      },
                      "id": {
                        "type": "integer",
                        "format": "int64"
                      },
                      "user_view_type": {
                        "type": "string"
                      },
                      "node_id": {
                        "type": "string"
                      },
                      "avatar_url": {
                        "type": "string",
                        "format": "uri"
                      },
                      "gravatar_id": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "url": {
                        "type": "string",
                        "format": "uri"
                      },
                      "html_url": {
                        "type": "string",
                        "format": "uri"
                      },
                      "followers_url": {
                        "type": "string",
                        "format": "uri"
                      },
                      "following_url": {
                        "type": "string"
                      },
                      "gists_url": {
                        "type": "string"
                      },
                      "starred_url": {
                        "type": "string"
                      },
                      "subscriptions_url": {
                        "type": "string",
                        "format": "uri"
                      },
                      "organizations_url": {
                        "type": "string",
                        "format": "uri"
                      },
                      "repos_url": {
                        "type": "string",
                        "format": "uri"
                      },
                      "events_url": {
                        "type": "string"
                      },
                      "received_events_url": {
                        "type": "string",
                        "format": "uri"
                      },
                      "type": {
                        "type": "string"
                      },
                      "site_admin": {
                        "type": "boolean"
                      },
                      "name": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "company": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "blog": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "location": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "email": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "format": "email"
                      },
                      "notification_email": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "format": "email"
                      },
                      "hireable": {
                        "type": [
                          "boolean",
                          "null"
                        ]
                      },
                      "bio": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "twitter_username": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "public_repos": {
                        "type": "integer"
                      },
                      "public_gists": {
                        "type": "integer"
                      },
                      "followers": {
                        "type": "integer"
                      },
                      "following": {
                        "type": "integer"
                      },
                      "created_at": {
                        "type": "string",
                        "format": "date-time"
                      },
                      "updated_at": {
                        "type": "string",
                        "format": "date-time"
                      },
                      "plan": {
                        "type": "object",
                        "properties": {
                          "collaborators": {
                            "type": "integer"
                          },
                          "name": {
                            "type": "string"
                          },
                          "space": {
                            "type": "integer"
                          },
                          "private_repos": {
                            "type": "integer"
                          }
                        },
                        "required": [
                          "collaborators",
                          "name",
                          "space",
                          "private_repos"
                        ]
                      },
                      "private_gists": {
                        "type": "integer",
                        "examples": [
                          1
                        ]
                      },
                      "total_private_repos": {
                        "type": "integer",
                        "examples": [
                          2
                        ]
                      },
                      "owned_private_repos": {
                        "type": "integer",
                        "examples": [
                          2
                        ]
                      },
                      "disk_usage": {
                        "type": "integer",
                        "examples": [
                          1
                        ]
                      },
                      "collaborators": {
                        "type": "integer",
                        "examples": [
                          3
                        ]
                      }
                    },
                    "required": [
                      "avatar_url",
                      "events_url",
                      "followers_url",
                      "following_url",
                      "gists_url",
                      "gravatar_id",
                      "html_url",
                      "id",
                      "node_id",
                      "login",
                      "organizations_url",
                      "received_events_url",
                      "repos_url",
                      "site_admin",
                      "starred_url",
                      "subscriptions_url",
                      "type",
                      "url",
                      "bio",
                      "blog",
                      "company",
                      "email",
                      "followers",
                      "following",
                      "hireable",
                      "location",
                      "name",
                      "public_gists",
                      "public_repos",
                      "created_at",
                      "updated_at"
                    ],
                    "additionalProperties": false
                  },
                  "created_at": {
                    "type": "string",
                    "format": "date-time"
                  },
                  "updated_at": {
                    "type": "string",
                    "format": "date-time"
                  }
                }
              }
            },
            "history": {
              "deprecated": true,
              "type": [
                "array",
                "null"
              ],
              "items": {
                "title": "Gist History",
                "description": "Gist History",
                "type": "object",
                "properties": {
                  "user": {
                    "anyOf": [
                      {
                        "type": "null"
                      },
                      {
                        "title": "Simple User",
                        "description": "A GitHub user.",
                        "type": "object",
                        "properties": {
                          "name": {
                            "type": [
                              "string",
                              "null"
                            ]
                          },
                          "email": {
                            "type": [
                              "string",
                              "null"
                            ]
                          },
                          "login": {
                            "type": "string",
                            "examples": [
                              "octocat"
                            ]
                          },
                          "id": {
                            "type": "integer",
                            "format": "int64",
                            "examples": [
                              1
                            ]
                          },
                          "node_id": {
                            "type": "string",
                            "examples": [
                              "MDQ6VXNlcjE="
                            ]
                          },
                          "avatar_url": {
                            "type": "string",
                            "format": "uri",
                            "examples": [
                              "https://github.com/images/error/octocat_happy.gif"
                            ]
                          },
                          "gravatar_id": {
                            "type": [
                              "string",
                              "null"
                            ],
                            "examples": [
                              "41d064eb2195891e12d0413f63227ea7"
                            ]
                          },
                          "url": {
                            "type": "string",
                            "format": "uri",
                            "examples": [
                              "https://HOSTNAME/users/octocat"
                            ]
                          },
                          "html_url": {
                            "type": "string",
                            "format": "uri",
                            "examples": [
                              "https://github.com/octocat"
                            ]
                          },
                          "followers_url": {
                            "type": "string",
                            "format": "uri",
                            "examples": [
                              "https://HOSTNAME/users/octocat/followers"
                            ]
                          },
                          "following_url": {
                            "type": "string",
                            "examples": [
                              "https://HOSTNAME/users/octocat/following{/other_user}"
                            ]
                          },
                          "gists_url": {
                            "type": "string",
                            "examples": [
                              "https://HOSTNAME/users/octocat/gists{/gist_id}"
                            ]
                          },
                          "starred_url": {
                            "type": "string",
                            "examples": [
                              "https://HOSTNAME/users/octocat/starred{/owner}{/repo}"
                            ]
                          },
                          "subscriptions_url": {
                            "type": "string",
                            "format": "uri",
                            "examples": [
                              "https://HOSTNAME/users/octocat/subscriptions"
                            ]
                          },
                          "organizations_url": {
                            "type": "string",
                            "format": "uri",
                            "examples": [
                              "https://HOSTNAME/users/octocat/orgs"
                            ]
                          },
                          "repos_url": {
                            "type": "string",
                            "format": "uri",
                            "examples": [
                              "https://HOSTNAME/users/octocat/repos"
                            ]
                          },
                          "events_url": {
                            "type": "string",
                            "examples": [
                              "https://HOSTNAME/users/octocat/events{/privacy}"
                            ]
                          },
                          "received_events_url": {
                            "type": "string",
                            "format": "uri",
                            "examples": [
                              "https://HOSTNAME/users/octocat/received_events"
                            ]
                          },
                          "type": {
                            "type": "string",
                            "examples": [
                              "User"
                            ]
                          },
                          "site_admin": {
                            "type": "boolean"
                          },
                          "starred_at": {
                            "type": "string",
                            "examples": [
                              "\"2020-07-09T00:17:55Z\""
                            ]
                          },
                          "user_view_type": {
                            "type": "string",
                            "examples": [
                              "public"
                            ]
                          }
                        },
                        "required": [
                          "avatar_url",
                          "events_url",
                          "followers_url",
                          "following_url",
                          "gists_url",
                          "gravatar_id",
                          "html_url",
                          "id",
                          "node_id",
                          "login",
                          "organizations_url",
                          "received_events_url",
                          "repos_url",
                          "site_admin",
                          "starred_url",
                          "subscriptions_url",
                          "type",
                          "url"
                        ]
                      }
                    ]
                  },
                  "version": {
                    "type": "string"
                  },
                  "committed_at": {
                    "type": "string",
                    "format": "date-time"
                  },
                  "change_status": {
                    "type": "object",
                    "properties": {
                      "total": {
                        "type": "integer"
                      },
                      "additions": {
                        "type": "integer"
                      },
                      "deletions": {
                        "type": "integer"
                      }
                    }
                  },
                  "url": {
                    "type": "string",
                    "format": "uri"
                  }
                }
              }
            },
            "fork_of": {
              "title": "Gist",
              "description": "Gist",
              "type": [
                "object",
                "null"
              ],
              "properties": {
                "url": {
                  "type": "string",
                  "format": "uri"
                },
                "forks_url": {
                  "type": "string",
                  "format": "uri"
                },
                "commits_url": {
                  "type": "string",
                  "format": "uri"
                },
                "id": {
                  "type": "string"
                },
                "node_id": {
                  "type": "string"
                },
                "git_pull_url": {
                  "type": "string",
                  "format": "uri"
                },
                "git_push_url": {
                  "type": "string",
                  "format": "uri"
                },
                "html_url": {
                  "type": "string",
                  "format": "uri"
                },
                "files": {
                  "type": "object",
                  "additionalProperties": {
                    "type": "object",
                    "properties": {
                      "filename": {
                        "type": "string"
                      },
                      "type": {
                        "type": "string"
                      },
                      "language": {
                        "type": "string"
                      },
                      "raw_url": {
                        "type": "string"
                      },
                      "size": {
                        "type": "integer"
                      }
                    }
                  }
                },
                "public": {
                  "type": "boolean"
                },
                "created_at": {
                  "type": "string",
                  "format": "date-time"
                },
                "updated_at": {
                  "type": "string",
                  "format": "date-time"
                },
                "description": {
                  "type": [
                    "string",
                    "null"
                  ]
                },
                "comments": {
                  "type": "integer"
                },
                "user": {
                  "anyOf": [
                    {
                      "type": "null"
                    },
                    {
                      "title": "Simple User",
                      "description": "A GitHub user.",
                      "type": "object",
                      "properties": {
                        "name": {
                          "type": [
                            "string",
                            "null"
                          ]
                        },
                        "email": {
                          "type": [
                            "string",
                            "null"
                          ]
                        },
                        "login": {
                          "type": "string",
                          "examples": [
                            "octocat"
                          ]
                        },
                        "id": {
                          "type": "integer",
                          "format": "int64",
                          "examples": [
                            1
                          ]
                        },
                        "node_id": {
                          "type": "string",
                          "examples": [
                            "MDQ6VXNlcjE="
                          ]
                        },
                        "avatar_url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://github.com/images/error/octocat_happy.gif"
                          ]
                        },
                        "gravatar_id": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "examples": [
                            "41d064eb2195891e12d0413f63227ea7"
                          ]
                        },
                        "url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://HOSTNAME/users/octocat"
                          ]
                        },
                        "html_url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://github.com/octocat"
                          ]
                        },
                        "followers_url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://HOSTNAME/users/octocat/followers"
                          ]
                        },
                        "following_url": {
                          "type": "string",
                          "examples": [
                            "https://HOSTNAME/users/octocat/following{/other_user}"
                          ]
                        },
                        "gists_url": {
                          "type": "string",
                          "examples": [
                            "https://HOSTNAME/users/octocat/gists{/gist_id}"
                          ]
                        },
                        "starred_url": {
                          "type": "string",
                          "examples": [
                            "https://HOSTNAME/users/octocat/starred{/owner}{/repo}"
                          ]
                        },
                        "subscriptions_url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://HOSTNAME/users/octocat/subscriptions"
                          ]
                        },
                        "organizations_url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://HOSTNAME/users/octocat/orgs"
                          ]
                        },
                        "repos_url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://HOSTNAME/users/octocat/repos"
                          ]
                        },
                        "events_url": {
                          "type": "string",
                          "examples": [
                            "https://HOSTNAME/users/octocat/events{/privacy}"
                          ]
                        },
                        "received_events_url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://HOSTNAME/users/octocat/received_events"
                          ]
                        },
                        "type": {
                          "type": "string",
                          "examples": [
                            "User"
                          ]
                        },
                        "site_admin": {
                          "type": "boolean"
                        },
                        "starred_at": {
                          "type": "string",
                          "examples": [
                            "\"2020-07-09T00:17:55Z\""
                          ]
                        },
                        "user_view_type": {
                          "type": "string",
                          "examples": [
                            "public"
                          ]
                        }
                      },
                      "required": [
                        "avatar_url",
                        "events_url",
                        "followers_url",
                        "following_url",
                        "gists_url",
                        "gravatar_id",
                        "html_url",
                        "id",
                        "node_id",
                        "login",
                        "organizations_url",
                        "received_events_url",
                        "repos_url",
                        "site_admin",
                        "starred_url",
                        "subscriptions_url",
                        "type",
                        "url"
                      ]
                    }
                  ]
                },
                "comments_url": {
                  "type": "string",
                  "format": "uri"
                },
                "owner": {
                  "anyOf": [
                    {
                      "type": "null"
                    },
                    {
                      "title": "Simple User",
                      "description": "A GitHub user.",
                      "type": "object",
                      "properties": {
                        "name": {
                          "type": [
                            "string",
                            "null"
                          ]
                        },
                        "email": {
                          "type": [
                            "string",
                            "null"
                          ]
                        },
                        "login": {
                          "type": "string",
                          "examples": [
                            "octocat"
                          ]
                        },
                        "id": {
                          "type": "integer",
                          "format": "int64",
                          "examples": [
                            1
                          ]
                        },
                        "node_id": {
                          "type": "string",
                          "examples": [
                            "MDQ6VXNlcjE="
                          ]
                        },
                        "avatar_url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://github.com/images/error/octocat_happy.gif"
                          ]
                        },
                        "gravatar_id": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "examples": [
                            "41d064eb2195891e12d0413f63227ea7"
                          ]
                        },
                        "url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://HOSTNAME/users/octocat"
                          ]
                        },
                        "html_url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://github.com/octocat"
                          ]
                        },
                        "followers_url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://HOSTNAME/users/octocat/followers"
                          ]
                        },
                        "following_url": {
                          "type": "string",
                          "examples": [
                            "https://HOSTNAME/users/octocat/following{/other_user}"
                          ]
                        },
                        "gists_url": {
                          "type": "string",
                          "examples": [
                            "https://HOSTNAME/users/octocat/gists{/gist_id}"
                          ]
                        },
                        "starred_url": {
                          "type": "string",
                          "examples": [
                            "https://HOSTNAME/users/octocat/starred{/owner}{/repo}"
                          ]
                        },
                        "subscriptions_url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://HOSTNAME/users/octocat/subscriptions"
                          ]
                        },
                        "organizations_url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://HOSTNAME/users/octocat/orgs"
                          ]
                        },
                        "repos_url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://HOSTNAME/users/octocat/repos"
                          ]
                        },
                        "events_url": {
                          "type": "string",
                          "examples": [
                            "https://HOSTNAME/users/octocat/events{/privacy}"
                          ]
                        },
                        "received_events_url": {
                          "type": "string",
                          "format": "uri",
                          "examples": [
                            "https://HOSTNAME/users/octocat/received_events"
                          ]
                        },
                        "type": {
                          "type": "string",
                          "examples": [
                            "User"
                          ]
                        },
                        "site_admin": {
                          "type": "boolean"
                        },
                        "starred_at": {
                          "type": "string",
                          "examples": [
                            "\"2020-07-09T00:17:55Z\""
                          ]
                        },
                        "user_view_type": {
                          "type": "string",
                          "examples": [
                            "public"
                          ]
                        }
                      },
                      "required": [
                        "avatar_url",
                        "events_url",
                        "followers_url",
                        "following_url",
                        "gists_url",
                        "gravatar_id",
                        "html_url",
                        "id",
                        "node_id",
                        "login",
                        "organizations_url",
                        "received_events_url",
                        "repos_url",
                        "site_admin",
                        "starred_url",
                        "subscriptions_url",
                        "type",
                        "url"
                      ]
                    }
                  ]
                },
                "truncated": {
                  "type": "boolean"
                },
                "forks": {
                  "type": "array",
                  "items": {}
                },
                "history": {
                  "type": "array",
                  "items": {}
                }
              },
              "required": [
                "id",
                "node_id",
                "url",
                "forks_url",
                "commits_url",
                "git_pull_url",
                "git_push_url",
                "html_url",
                "comments_url",
                "public",
                "description",
                "comments",
                "user",
                "files",
                "created_at",
                "updated_at"
              ]
            },
            "url": {
              "type": "string"
            },
            "forks_url": {
              "type": "string"
            },
            "commits_url": {
              "type": "string"
            },
            "id": {
              "type": "string"
            },
            "node_id": {
              "type": "string"
            },
            "git_pull_url": {
              "type": "string"
            },
            "git_push_url": {
              "type": "string"
            },
            "html_url": {
              "type": "string"
            },
            "files": {
              "type": "object",
              "additionalProperties": {
                "type": [
                  "object",
                  "null"
                ],
                "properties": {
                  "filename": {
                    "type": "string"
                  },
                  "type": {
                    "type": "string"
                  },
                  "language": {
                    "type": "string"
                  },
                  "raw_url": {
                    "type": "string"
                  },
                  "size": {
                    "type": "integer"
                  },
                  "truncated": {
                    "type": "boolean"
                  },
                  "content": {
                    "type": "string"
                  }
                }
              }
            },
            "public": {
              "type": "boolean"
            },
            "created_at": {
              "type": "string"
            },
            "updated_at": {
              "type": "string"
            },
            "description": {
              "type": [
                "string",
                "null"
              ]
            },
            "comments": {
              "type": "integer"
            },
            "user": {
              "type": [
                "string",
                "null"
              ]
            },
            "comments_url": {
              "type": "string"
            },
            "owner": {
              "title": "Simple User",
              "description": "A GitHub user.",
              "type": "object",
              "properties": {
                "name": {
                  "type": [
                    "string",
                    "null"
                  ]
                },
                "email": {
                  "type": [
                    "string",
                    "null"
                  ]
                },
                "login": {
                  "type": "string",
                  "examples": [
                    "octocat"
                  ]
                },
                "id": {
                  "type": "integer",
                  "format": "int64",
                  "examples": [
                    1
                  ]
                },
                "node_id": {
                  "type": "string",
                  "examples": [
                    "MDQ6VXNlcjE="
                  ]
                },
                "avatar_url": {
                  "type": "string",
                  "format": "uri",
                  "examples": [
                    "https://github.com/images/error/octocat_happy.gif"
                  ]
                },
                "gravatar_id": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "examples": [
                    "41d064eb2195891e12d0413f63227ea7"
                  ]
                },
                "url": {
                  "type": "string",
                  "format": "uri",
                  "examples": [
                    "https://HOSTNAME/users/octocat"
                  ]
                },
                "html_url": {
                  "type": "string",
                  "format": "uri",
                  "examples": [
                    "https://github.com/octocat"
                  ]
                },
                "followers_url": {
                  "type": "string",
                  "format": "uri",
                  "examples": [
                    "https://HOSTNAME/users/octocat/followers"
                  ]
                },
                "following_url": {
                  "type": "string",
                  "examples": [
                    "https://HOSTNAME/users/octocat/following{/other_user}"
                  ]
                },
                "gists_url": {
                  "type": "string",
                  "examples": [
                    "https://HOSTNAME/users/octocat/gists{/gist_id}"
                  ]
                },
                "starred_url": {
                  "type": "string",
                  "examples": [
                    "https://HOSTNAME/users/octocat/starred{/owner}{/repo}"
                  ]
                },
                "subscriptions_url": {
                  "type": "string",
                  "format": "uri",
                  "examples": [
                    "https://HOSTNAME/users/octocat/subscriptions"
                  ]
                },
                "organizations_url": {
                  "type": "string",
                  "format": "uri",
                  "examples": [
                    "https://HOSTNAME/users/octocat/orgs"
                  ]
                },
                "repos_url": {
                  "type": "string",
                  "format": "uri",
                  "examples": [
                    "https://HOSTNAME/users/octocat/repos"
                  ]
                },
                "events_url": {
                  "type": "string",
                  "examples": [
                    "https://HOSTNAME/users/octocat/events{/privacy}"
                  ]
                },
                "received_events_url": {
                  "type": "string",
                  "format": "uri",
                  "examples": [
                    "https://HOSTNAME/users/octocat/received_events"
                  ]
                },
                "type": {
                  "type": "string",
                  "examples": [
                    "User"
                  ]
                },
                "site_admin": {
                  "type": "boolean"
                },
                "starred_at": {
                  "type": "string",
                  "examples": [
                    "\"2020-07-09T00:17:55Z\""
                  ]
                },
                "user_view_type": {
                  "type": "string",
                  "examples": [
                    "public"
                  ]
                }
              },
              "required": [
                "avatar_url",
                "events_url",
                "followers_url",
                "following_url",
                "gists_url",
                "gravatar_id",
                "html_url",
                "id",
                "node_id",
                "login",
                "organizations_url",
                "received_events_url",
                "repos_url",
                "site_admin",
                "starred_url",
                "subscriptions_url",
                "type",
                "url"
              ]
            },
            "truncated": {
              "type": "boolean"
            }
          }
        }
        ```
        

### 4. gist 하나 commit들 가져오기

해당 엔드 포인트는 아래 접근 세분화 토큰을 사용하여 동작됩니다.

- GitHub App user access tokens
- Fine-grained personal access tokens

접근 세분화 토큰은 어떤 허가도 요구하지 않습니다.

**parameters**

- Headers
    - `accept` [string]
        - `application/vnd.github+json` 로 설정하는 것이 추천됩니다.
- Path Parameters
    - `gist_id` [string]  (필수)
        - gist의 uid(고유 아이디)입니다.
- Query Parameters
    - `per_page` [integer]
        - 각 페이지마다의 결과 수.(최대 100)
        - 기본값 : 30
    - `page` [integer]
        - 가져올 결과의 페이지 번호
        - 기본값 : 1

**HTTP 응답 상태 코드**
 - 200 : OK

 - 304 : Not modified

 - 403 : Forbidden

 - 404 : Resource not found

- **Request Example**
    
    GET /gists/{gist_id}/commits
    
    ```jsx
    // Octokit.js
    // https://github.com/octokit/core.js#readme
    const octokit = new Octokit({
      auth: 'YOUR-TOKEN'
    })
    
    await octokit.request('GET /gists/{gist_id}/commits', {
      gist_id: 'GIST_ID',
      headers: {
        'X-GitHub-Api-Version': '2022-11-28'
      }
    })
    ```
    
- **Response Example**
    
    ```
    Status: 200
    ```
    
    - example
        
        ```json
        [
          {
            "url": "https://HOSTNAME/gists/aa5a315d61ae9438b18d/57a7f021a713b1c5a6a199b54cc514735d2d462f",
            "version": "57a7f021a713b1c5a6a199b54cc514735d2d462f",
            "user": {
              "login": "octocat",
              "id": 1,
              "node_id": "MDQ6VXNlcjE=",
              "avatar_url": "https://github.com/images/error/octocat_happy.gif",
              "gravatar_id": "",
              "url": "https://HOSTNAME/users/octocat",
              "html_url": "https://github.com/octocat",
              "followers_url": "https://HOSTNAME/users/octocat/followers",
              "following_url": "https://HOSTNAME/users/octocat/following{/other_user}",
              "gists_url": "https://HOSTNAME/users/octocat/gists{/gist_id}",
              "starred_url": "https://HOSTNAME/users/octocat/starred{/owner}{/repo}",
              "subscriptions_url": "https://HOSTNAME/users/octocat/subscriptions",
              "organizations_url": "https://HOSTNAME/users/octocat/orgs",
              "repos_url": "https://HOSTNAME/users/octocat/repos",
              "events_url": "https://HOSTNAME/users/octocat/events{/privacy}",
              "received_events_url": "https://HOSTNAME/users/octocat/received_events",
              "type": "User",
              "site_admin": false
            },
            "change_status": {
              "deletions": 0,
              "additions": 180,
              "total": 180
            },
            "committed_at": "2010-04-14T02:15:15Z"
          }
        ]
        ```
        
    - schema
        
        ```json
        {
          "type": "array",
          "items": {
            "title": "Gist Commit",
            "description": "Gist Commit",
            "type": "object",
            "properties": {
              "url": {
                "type": "string",
                "format": "uri",
                "examples": [
                  "https://HOSTNAME/gists/aa5a315d61ae9438b18d/57a7f021a713b1c5a6a199b54cc514735d2d462f"
                ]
              },
              "version": {
                "type": "string",
                "examples": [
                  "57a7f021a713b1c5a6a199b54cc514735d2d462f"
                ]
              },
              "user": {
                "anyOf": [
                  {
                    "type": "null"
                  },
                  {
                    "title": "Simple User",
                    "description": "A GitHub user.",
                    "type": "object",
                    "properties": {
                      "name": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "email": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "login": {
                        "type": "string",
                        "examples": [
                          "octocat"
                        ]
                      },
                      "id": {
                        "type": "integer",
                        "format": "int64",
                        "examples": [
                          1
                        ]
                      },
                      "node_id": {
                        "type": "string",
                        "examples": [
                          "MDQ6VXNlcjE="
                        ]
                      },
                      "avatar_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://github.com/images/error/octocat_happy.gif"
                        ]
                      },
                      "gravatar_id": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "examples": [
                          "41d064eb2195891e12d0413f63227ea7"
                        ]
                      },
                      "url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat"
                        ]
                      },
                      "html_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://github.com/octocat"
                        ]
                      },
                      "followers_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/followers"
                        ]
                      },
                      "following_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/following{/other_user}"
                        ]
                      },
                      "gists_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/gists{/gist_id}"
                        ]
                      },
                      "starred_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/starred{/owner}{/repo}"
                        ]
                      },
                      "subscriptions_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/subscriptions"
                        ]
                      },
                      "organizations_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/orgs"
                        ]
                      },
                      "repos_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/repos"
                        ]
                      },
                      "events_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/events{/privacy}"
                        ]
                      },
                      "received_events_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/received_events"
                        ]
                      },
                      "type": {
                        "type": "string",
                        "examples": [
                          "User"
                        ]
                      },
                      "site_admin": {
                        "type": "boolean"
                      },
                      "starred_at": {
                        "type": "string",
                        "examples": [
                          "\"2020-07-09T00:17:55Z\""
                        ]
                      },
                      "user_view_type": {
                        "type": "string",
                        "examples": [
                          "public"
                        ]
                      }
                    },
                    "required": [
                      "avatar_url",
                      "events_url",
                      "followers_url",
                      "following_url",
                      "gists_url",
                      "gravatar_id",
                      "html_url",
                      "id",
                      "node_id",
                      "login",
                      "organizations_url",
                      "received_events_url",
                      "repos_url",
                      "site_admin",
                      "starred_url",
                      "subscriptions_url",
                      "type",
                      "url"
                    ]
                  }
                ]
              },
              "change_status": {
                "type": "object",
                "properties": {
                  "total": {
                    "type": "integer"
                  },
                  "additions": {
                    "type": "integer"
                  },
                  "deletions": {
                    "type": "integer"
                  }
                }
              },
              "committed_at": {
                "type": "string",
                "format": "date-time",
                "examples": [
                  "2010-04-14T02:15:15Z"
                ]
              }
            },
            "required": [
              "url",
              "user",
              "version",
              "committed_at",
              "change_status"
            ]
          }
        }
        ```
        

### 5. gist 하나의 comment들 가져오기

gist 하나의 댓글 목록을 가져옵니다.

이 endpoint는 아래의 사용자 지정 미디어 타입을 지원합니다.

- **`application/vnd.github.raw+json`**: raw markdown을 반환합니다. 특정 미디어 타입을 보내지 않는다면 해당 설정이 기본으로 적용됩니다.
- **`application/vnd.github.base64+json`**: base64-encoded contents가 반환됩니다. gist에 유효하지 않은 UTF-8 시퀀스가 포함된 경우 유용할 수 있습니다.

해당 엔드 포인트는 아래 접근 세분화 토큰을 사용하여 동작됩니다.

- GitHub App user access tokens
- Fine-grained personal access tokens

접근 세분화 토큰은 어떤 허가도 요구하지 않습니다.

**parameters**

- Headers
    - `accept` [string]
        - `application/vnd.github+json` 로 설정하는 것이 추천됩니다.
- Path Parameters
    - `gist_id` [string]  (필수)
        - gist의 uid(고유 아이디)입니다.
- Query Parameters
    - `per_page` [integer]
        - 각 페이지마다의 결과 수.(최대 100)
        - 기본값 : 30
    - `page` [integer]
        - 가져올 결과의 페이지 번호
        - 기본값 : 1

**HTTP 응답 상태 코드**
 - 200 : OK

 - 304 : Not modified

 - 403 : Forbidden

 - 404 : Resource not found

- **Request Example**
    
    GET /gists/{gist_id}/comments
    
    ```jsx
    // Octokit.js
    // https://github.com/octokit/core.js#readme
    const octokit = new Octokit({
      auth: 'YOUR-TOKEN'
    })
    
    await octokit.request('GET /gists/{gist_id}/comments', {
      gist_id: 'GIST_ID',
      headers: {
        'X-GitHub-Api-Version': '2022-11-28'
      }
    })
    ```
    
- **Response Example**
    
    ```
    Status: 200
    ```
    
    - example
        
        ```json
        [
          {
            "id": 1,
            "node_id": "MDExOkdpc3RDb21tZW50MQ==",
            "url": "https://HOSTNAME/gists/a6db0bec360bb87e9418/comments/1",
            "body": "Just commenting for the sake of commenting",
            "user": {
              "login": "octocat",
              "id": 1,
              "node_id": "MDQ6VXNlcjE=",
              "avatar_url": "https://github.com/images/error/octocat_happy.gif",
              "gravatar_id": "",
              "url": "https://HOSTNAME/users/octocat",
              "html_url": "https://github.com/octocat",
              "followers_url": "https://HOSTNAME/users/octocat/followers",
              "following_url": "https://HOSTNAME/users/octocat/following{/other_user}",
              "gists_url": "https://HOSTNAME/users/octocat/gists{/gist_id}",
              "starred_url": "https://HOSTNAME/users/octocat/starred{/owner}{/repo}",
              "subscriptions_url": "https://HOSTNAME/users/octocat/subscriptions",
              "organizations_url": "https://HOSTNAME/users/octocat/orgs",
              "repos_url": "https://HOSTNAME/users/octocat/repos",
              "events_url": "https://HOSTNAME/users/octocat/events{/privacy}",
              "received_events_url": "https://HOSTNAME/users/octocat/received_events",
              "type": "User",
              "site_admin": false
            },
            "created_at": "2011-04-18T23:23:56Z",
            "updated_at": "2011-04-18T23:23:56Z",
            "author_association": "COLLABORATOR"
          }
        ]
        ```
        
    - schema
        
        ```json
        {
          "type": "array",
          "items": {
            "title": "Gist Comment",
            "description": "A comment made to a gist.",
            "type": "object",
            "properties": {
              "id": {
                "type": "integer",
                "examples": [
                  1
                ]
              },
              "node_id": {
                "type": "string",
                "examples": [
                  "MDExOkdpc3RDb21tZW50MQ=="
                ]
              },
              "url": {
                "type": "string",
                "format": "uri",
                "examples": [
                  "https://HOSTNAME/gists/a6db0bec360bb87e9418/comments/1"
                ]
              },
              "body": {
                "description": "The comment text.",
                "type": "string",
                "maxLength": 65535,
                "examples": [
                  "Body of the attachment"
                ]
              },
              "user": {
                "anyOf": [
                  {
                    "type": "null"
                  },
                  {
                    "title": "Simple User",
                    "description": "A GitHub user.",
                    "type": "object",
                    "properties": {
                      "name": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "email": {
                        "type": [
                          "string",
                          "null"
                        ]
                      },
                      "login": {
                        "type": "string",
                        "examples": [
                          "octocat"
                        ]
                      },
                      "id": {
                        "type": "integer",
                        "format": "int64",
                        "examples": [
                          1
                        ]
                      },
                      "node_id": {
                        "type": "string",
                        "examples": [
                          "MDQ6VXNlcjE="
                        ]
                      },
                      "avatar_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://github.com/images/error/octocat_happy.gif"
                        ]
                      },
                      "gravatar_id": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "examples": [
                          "41d064eb2195891e12d0413f63227ea7"
                        ]
                      },
                      "url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat"
                        ]
                      },
                      "html_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://github.com/octocat"
                        ]
                      },
                      "followers_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/followers"
                        ]
                      },
                      "following_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/following{/other_user}"
                        ]
                      },
                      "gists_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/gists{/gist_id}"
                        ]
                      },
                      "starred_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/starred{/owner}{/repo}"
                        ]
                      },
                      "subscriptions_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/subscriptions"
                        ]
                      },
                      "organizations_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/orgs"
                        ]
                      },
                      "repos_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/repos"
                        ]
                      },
                      "events_url": {
                        "type": "string",
                        "examples": [
                          "https://HOSTNAME/users/octocat/events{/privacy}"
                        ]
                      },
                      "received_events_url": {
                        "type": "string",
                        "format": "uri",
                        "examples": [
                          "https://HOSTNAME/users/octocat/received_events"
                        ]
                      },
                      "type": {
                        "type": "string",
                        "examples": [
                          "User"
                        ]
                      },
                      "site_admin": {
                        "type": "boolean"
                      },
                      "starred_at": {
                        "type": "string",
                        "examples": [
                          "\"2020-07-09T00:17:55Z\""
                        ]
                      },
                      "user_view_type": {
                        "type": "string",
                        "examples": [
                          "public"
                        ]
                      }
                    },
                    "required": [
                      "avatar_url",
                      "events_url",
                      "followers_url",
                      "following_url",
                      "gists_url",
                      "gravatar_id",
                      "html_url",
                      "id",
                      "node_id",
                      "login",
                      "organizations_url",
                      "received_events_url",
                      "repos_url",
                      "site_admin",
                      "starred_url",
                      "subscriptions_url",
                      "type",
                      "url"
                    ]
                  }
                ]
              },
              "created_at": {
                "type": "string",
                "format": "date-time",
                "examples": [
                  "2011-04-18T23:23:56Z"
                ]
              },
              "updated_at": {
                "type": "string",
                "format": "date-time",
                "examples": [
                  "2011-04-18T23:23:56Z"
                ]
              },
              "author_association": {
                "title": "author_association",
                "type": "string",
                "description": "How the author is associated with the repository.",
                "enum": [
                  "COLLABORATOR",
                  "CONTRIBUTOR",
                  "FIRST_TIMER",
                  "FIRST_TIME_CONTRIBUTOR",
                  "MANNEQUIN",
                  "MEMBER",
                  "NONE",
                  "OWNER"
                ],
                "examples": [
                  "OWNER"
                ]
              }
            },
            "required": [
              "url",
              "id",
              "node_id",
              "user",
              "body",
              "author_association",
              "created_at",
              "updated_at"
            ]
          }
        }
        ```
        

### 5. gist 하나에 comment 생성하기

gist 하나에 댓글을 하나 생성합니다.

이 endpoint는 아래의 사용자 지정 미디어 타입을 지원합니다.

- **`application/vnd.github.raw+json`**: raw markdown을 반환합니다. 특정 미디어 타입을 보내지 않는다면 해당 설정이 기본으로 적용됩니다.
- **`application/vnd.github.base64+json`**: base64-encoded contents가 반환됩니다. gist에 유효하지 않은 UTF-8 시퀀스가 포함된 경우 유용할 수 있습니다.

해당 엔드 포인트는 아래 접근 세분화 토큰을 사용하여 동작됩니다.

- GitHub App user access tokens
- Fine-grained personal access tokens

접근 세분화 토큰은 아래의 허가를 반드시 가지고 있어야 합니다.

- “Gists” user permission (write)

**parameters**

- Headers
    - `accept` [string]
        - `application/vnd.github+json` 로 설정하는 것이 추천됩니다.
- Path Parameters
    - `gist_id` [string]  (필수)
        - gist의 uid(고유 아이디)입니다.
- Body Parameters
    - `body` [string] (필수)
        - 댓글 내용

**HTTP 응답 상태 코드**
 - 201 : Created

 - 304 : Not modified

 - 403 : Forbidden

 - 404 : Resource not found

- **Request Example**
    
    POST /gists/{gist_id}/comments
    
    ```jsx
    // Octokit.js
    // https://github.com/octokit/core.js#readme
    const octokit = new Octokit({
      auth: 'YOUR-TOKEN'
    })
    
    await octokit.request('POST /gists/{gist_id}/comments', {
      gist_id: 'GIST_ID',
      body: 'This is a comment to a gist',
      headers: {
        'X-GitHub-Api-Version': '2022-11-28'
      }
    })
    ```
    
- **Response Example**
    
    ```
    Status: 201
    ```
    
    - example
        
        ```json
        {
          "id": 1,
          "node_id": "MDExOkdpc3RDb21tZW50MQ==",
          "url": "https://HOSTNAME/gists/a6db0bec360bb87e9418/comments/1",
          "body": "Just commenting for the sake of commenting",
          "user": {
            "login": "octocat",
            "id": 1,
            "node_id": "MDQ6VXNlcjE=",
            "avatar_url": "https://github.com/images/error/octocat_happy.gif",
            "gravatar_id": "",
            "url": "https://HOSTNAME/users/octocat",
            "html_url": "https://github.com/octocat",
            "followers_url": "https://HOSTNAME/users/octocat/followers",
            "following_url": "https://HOSTNAME/users/octocat/following{/other_user}",
            "gists_url": "https://HOSTNAME/users/octocat/gists{/gist_id}",
            "starred_url": "https://HOSTNAME/users/octocat/starred{/owner}{/repo}",
            "subscriptions_url": "https://HOSTNAME/users/octocat/subscriptions",
            "organizations_url": "https://HOSTNAME/users/octocat/orgs",
            "repos_url": "https://HOSTNAME/users/octocat/repos",
            "events_url": "https://HOSTNAME/users/octocat/events{/privacy}",
            "received_events_url": "https://HOSTNAME/users/octocat/received_events",
            "type": "User",
            "site_admin": false
          },
          "created_at": "2011-04-18T23:23:56Z",
          "updated_at": "2011-04-18T23:23:56Z",
          "author_association": "COLLABORATOR"
        }
        ```
        
    - schema
        
        ```json
        {
          "title": "Gist Comment",
          "description": "A comment made to a gist.",
          "type": "object",
          "properties": {
            "id": {
              "type": "integer",
              "examples": [
                1
              ]
            },
            "node_id": {
              "type": "string",
              "examples": [
                "MDExOkdpc3RDb21tZW50MQ=="
              ]
            },
            "url": {
              "type": "string",
              "format": "uri",
              "examples": [
                "https://HOSTNAME/gists/a6db0bec360bb87e9418/comments/1"
              ]
            },
            "body": {
              "description": "The comment text.",
              "type": "string",
              "maxLength": 65535,
              "examples": [
                "Body of the attachment"
              ]
            },
            "user": {
              "anyOf": [
                {
                  "type": "null"
                },
                {
                  "title": "Simple User",
                  "description": "A GitHub user.",
                  "type": "object",
                  "properties": {
                    "name": {
                      "type": [
                        "string",
                        "null"
                      ]
                    },
                    "email": {
                      "type": [
                        "string",
                        "null"
                      ]
                    },
                    "login": {
                      "type": "string",
                      "examples": [
                        "octocat"
                      ]
                    },
                    "id": {
                      "type": "integer",
                      "format": "int64",
                      "examples": [
                        1
                      ]
                    },
                    "node_id": {
                      "type": "string",
                      "examples": [
                        "MDQ6VXNlcjE="
                      ]
                    },
                    "avatar_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://github.com/images/error/octocat_happy.gif"
                      ]
                    },
                    "gravatar_id": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "examples": [
                        "41d064eb2195891e12d0413f63227ea7"
                      ]
                    },
                    "url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat"
                      ]
                    },
                    "html_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://github.com/octocat"
                      ]
                    },
                    "followers_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/followers"
                      ]
                    },
                    "following_url": {
                      "type": "string",
                      "examples": [
                        "https://HOSTNAME/users/octocat/following{/other_user}"
                      ]
                    },
                    "gists_url": {
                      "type": "string",
                      "examples": [
                        "https://HOSTNAME/users/octocat/gists{/gist_id}"
                      ]
                    },
                    "starred_url": {
                      "type": "string",
                      "examples": [
                        "https://HOSTNAME/users/octocat/starred{/owner}{/repo}"
                      ]
                    },
                    "subscriptions_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/subscriptions"
                      ]
                    },
                    "organizations_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/orgs"
                      ]
                    },
                    "repos_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/repos"
                      ]
                    },
                    "events_url": {
                      "type": "string",
                      "examples": [
                        "https://HOSTNAME/users/octocat/events{/privacy}"
                      ]
                    },
                    "received_events_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/received_events"
                      ]
                    },
                    "type": {
                      "type": "string",
                      "examples": [
                        "User"
                      ]
                    },
                    "site_admin": {
                      "type": "boolean"
                    },
                    "starred_at": {
                      "type": "string",
                      "examples": [
                        "\"2020-07-09T00:17:55Z\""
                      ]
                    },
                    "user_view_type": {
                      "type": "string",
                      "examples": [
                        "public"
                      ]
                    }
                  },
                  "required": [
                    "avatar_url",
                    "events_url",
                    "followers_url",
                    "following_url",
                    "gists_url",
                    "gravatar_id",
                    "html_url",
                    "id",
                    "node_id",
                    "login",
                    "organizations_url",
                    "received_events_url",
                    "repos_url",
                    "site_admin",
                    "starred_url",
                    "subscriptions_url",
                    "type",
                    "url"
                  ]
                }
              ]
            },
            "created_at": {
              "type": "string",
              "format": "date-time",
              "examples": [
                "2011-04-18T23:23:56Z"
              ]
            },
            "updated_at": {
              "type": "string",
              "format": "date-time",
              "examples": [
                "2011-04-18T23:23:56Z"
              ]
            },
            "author_association": {
              "title": "author_association",
              "type": "string",
              "description": "How the author is associated with the repository.",
              "enum": [
                "COLLABORATOR",
                "CONTRIBUTOR",
                "FIRST_TIMER",
                "FIRST_TIME_CONTRIBUTOR",
                "MANNEQUIN",
                "MEMBER",
                "NONE",
                "OWNER"
              ],
              "examples": [
                "OWNER"
              ]
            }
          },
          "required": [
            "url",
            "id",
            "node_id",
            "user",
            "body",
            "author_association",
            "created_at",
            "updated_at"
          ]
        }
        ```
        

### 6. comment 하나 가져오기

1개의 gist 내에서 댓글을 하나 가져옵니다.

이 endpoint는 아래의 사용자 지정 미디어 타입을 지원합니다.

- **`application/vnd.github.raw+json`**: raw markdown을 반환합니다. 특정 미디어 타입을 보내지 않는다면 해당 설정이 기본으로 적용됩니다.
- **`application/vnd.github.base64+json`**: base64-encoded contents가 반환됩니다. gist에 유효하지 않은 UTF-8 시퀀스가 포함된 경우 유용할 수 있습니다.

해당 엔드 포인트는 아래 접근 세분화 토큰을 사용하여 동작됩니다.

- GitHub App user access tokens
- Fine-grained personal access tokens

접근 세분화 토큰은 어떤 허가도 요구하지 않습니다.

**parameters**

- Headers
    - `accept` [string]
        - `application/vnd.github+json` 로 설정하는 것이 추천됩니다.
- Path Parameters
    - `gist_id` [string]  (필수)
        - gist의 uid(고유 아이디)입니다.
    - `comment_id` [integer]  (필수)
        - 댓글의 uid(고유 아이디)입니다.

**HTTP 응답 상태 코드**
 - 200 : OK

 - 304 : Not modified

 - 403 : Forbidden Gist

 - 404 : Resource not found

- **Request Example**
    
    GET /gists/{gist_id}/comments/{comment_id}
    
    ```jsx
    // Octokit.js
    // https://github.com/octokit/core.js#readme
    const octokit = new Octokit({
      auth: 'YOUR-TOKEN'
    })
    
    await octokit.request('GET /gists/{gist_id}/comments/{comment_id}', {
      gist_id: 'GIST_ID',
      comment_id: 'COMMENT_ID',
      headers: {
        'X-GitHub-Api-Version': '2022-11-28'
      }
    })
    ```
    
- **Response Example**
    
    ```
    Status: 200
    ```
    
    - example
        
        ```json
        {
          "id": 1,
          "node_id": "MDExOkdpc3RDb21tZW50MQ==",
          "url": "https://HOSTNAME/gists/a6db0bec360bb87e9418/comments/1",
          "body": "Just commenting for the sake of commenting",
          "user": {
            "login": "octocat",
            "id": 1,
            "node_id": "MDQ6VXNlcjE=",
            "avatar_url": "https://github.com/images/error/octocat_happy.gif",
            "gravatar_id": "",
            "url": "https://HOSTNAME/users/octocat",
            "html_url": "https://github.com/octocat",
            "followers_url": "https://HOSTNAME/users/octocat/followers",
            "following_url": "https://HOSTNAME/users/octocat/following{/other_user}",
            "gists_url": "https://HOSTNAME/users/octocat/gists{/gist_id}",
            "starred_url": "https://HOSTNAME/users/octocat/starred{/owner}{/repo}",
            "subscriptions_url": "https://HOSTNAME/users/octocat/subscriptions",
            "organizations_url": "https://HOSTNAME/users/octocat/orgs",
            "repos_url": "https://HOSTNAME/users/octocat/repos",
            "events_url": "https://HOSTNAME/users/octocat/events{/privacy}",
            "received_events_url": "https://HOSTNAME/users/octocat/received_events",
            "type": "User",
            "site_admin": false
          },
          "created_at": "2011-04-18T23:23:56Z",
          "updated_at": "2011-04-18T23:23:56Z",
          "author_association": "COLLABORATOR"
        }
        ```
        
    - schema
        
        ```json
        {
          "title": "Gist Comment",
          "description": "A comment made to a gist.",
          "type": "object",
          "properties": {
            "id": {
              "type": "integer",
              "examples": [
                1
              ]
            },
            "node_id": {
              "type": "string",
              "examples": [
                "MDExOkdpc3RDb21tZW50MQ=="
              ]
            },
            "url": {
              "type": "string",
              "format": "uri",
              "examples": [
                "https://HOSTNAME/gists/a6db0bec360bb87e9418/comments/1"
              ]
            },
            "body": {
              "description": "The comment text.",
              "type": "string",
              "maxLength": 65535,
              "examples": [
                "Body of the attachment"
              ]
            },
            "user": {
              "anyOf": [
                {
                  "type": "null"
                },
                {
                  "title": "Simple User",
                  "description": "A GitHub user.",
                  "type": "object",
                  "properties": {
                    "name": {
                      "type": [
                        "string",
                        "null"
                      ]
                    },
                    "email": {
                      "type": [
                        "string",
                        "null"
                      ]
                    },
                    "login": {
                      "type": "string",
                      "examples": [
                        "octocat"
                      ]
                    },
                    "id": {
                      "type": "integer",
                      "format": "int64",
                      "examples": [
                        1
                      ]
                    },
                    "node_id": {
                      "type": "string",
                      "examples": [
                        "MDQ6VXNlcjE="
                      ]
                    },
                    "avatar_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://github.com/images/error/octocat_happy.gif"
                      ]
                    },
                    "gravatar_id": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "examples": [
                        "41d064eb2195891e12d0413f63227ea7"
                      ]
                    },
                    "url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat"
                      ]
                    },
                    "html_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://github.com/octocat"
                      ]
                    },
                    "followers_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/followers"
                      ]
                    },
                    "following_url": {
                      "type": "string",
                      "examples": [
                        "https://HOSTNAME/users/octocat/following{/other_user}"
                      ]
                    },
                    "gists_url": {
                      "type": "string",
                      "examples": [
                        "https://HOSTNAME/users/octocat/gists{/gist_id}"
                      ]
                    },
                    "starred_url": {
                      "type": "string",
                      "examples": [
                        "https://HOSTNAME/users/octocat/starred{/owner}{/repo}"
                      ]
                    },
                    "subscriptions_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/subscriptions"
                      ]
                    },
                    "organizations_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/orgs"
                      ]
                    },
                    "repos_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/repos"
                      ]
                    },
                    "events_url": {
                      "type": "string",
                      "examples": [
                        "https://HOSTNAME/users/octocat/events{/privacy}"
                      ]
                    },
                    "received_events_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/received_events"
                      ]
                    },
                    "type": {
                      "type": "string",
                      "examples": [
                        "User"
                      ]
                    },
                    "site_admin": {
                      "type": "boolean"
                    },
                    "starred_at": {
                      "type": "string",
                      "examples": [
                        "\"2020-07-09T00:17:55Z\""
                      ]
                    },
                    "user_view_type": {
                      "type": "string",
                      "examples": [
                        "public"
                      ]
                    }
                  },
                  "required": [
                    "avatar_url",
                    "events_url",
                    "followers_url",
                    "following_url",
                    "gists_url",
                    "gravatar_id",
                    "html_url",
                    "id",
                    "node_id",
                    "login",
                    "organizations_url",
                    "received_events_url",
                    "repos_url",
                    "site_admin",
                    "starred_url",
                    "subscriptions_url",
                    "type",
                    "url"
                  ]
                }
              ]
            },
            "created_at": {
              "type": "string",
              "format": "date-time",
              "examples": [
                "2011-04-18T23:23:56Z"
              ]
            },
            "updated_at": {
              "type": "string",
              "format": "date-time",
              "examples": [
                "2011-04-18T23:23:56Z"
              ]
            },
            "author_association": {
              "title": "author_association",
              "type": "string",
              "description": "How the author is associated with the repository.",
              "enum": [
                "COLLABORATOR",
                "CONTRIBUTOR",
                "FIRST_TIMER",
                "FIRST_TIME_CONTRIBUTOR",
                "MANNEQUIN",
                "MEMBER",
                "NONE",
                "OWNER"
              ],
              "examples": [
                "OWNER"
              ]
            }
          },
          "required": [
            "url",
            "id",
            "node_id",
            "user",
            "body",
            "author_association",
            "created_at",
            "updated_at"
          ]
        }
        ```
        

### 7. comment 하나 수정하기

1개의 gist 내에서 댓글을 하나 수정합니다.

이 endpoint는 아래의 사용자 지정 미디어 타입을 지원합니다.

- **`application/vnd.github.raw+json`**: raw markdown을 반환합니다. 특정 미디어 타입을 보내지 않는다면 해당 설정이 기본으로 적용됩니다.
- **`application/vnd.github.base64+json`**: base64-encoded contents가 반환됩니다. gist에 유효하지 않은 UTF-8 시퀀스가 포함된 경우 유용할 수 있습니다.

해당 엔드 포인트는 아래 접근 세분화 토큰을 사용하여 동작됩니다.

- GitHub App user access tokens
- Fine-grained personal access tokens

접근 세분화 토큰은 아래의 허가를 반드시 가지고 있어야 합니다.

- “Gists” user permission (write)

**parameters**

- Headers
    - `accept` [string]
        - `application/vnd.github+json` 로 설정하는 것이 추천됩니다.
- Path Parameters
    - `gist_id` [string]  (필수)
        - gist의 uid(고유 아이디)입니다.
    - `comment_id` [integer]  (필수)
        - 댓글의 uid(고유 아이디)입니다.
- Body Parameters
    - `body` [string] (필수)
        - 댓글 내용

**HTTP 응답 상태 코드**
 - 200 : OK

 - 404 : Resource not found

- **Request Example**
    
    PATCH /gists/{gist_id}/comments/{comment_id}
    
    ```jsx
    // Octokit.js
    // https://github.com/octokit/core.js#readme
    const octokit = new Octokit({
      auth: 'YOUR-TOKEN'
    })
    
    await octokit.request('PATCH /gists/{gist_id}/comments/{comment_id}', {
      gist_id: 'GIST_ID',
      comment_id: 'COMMENT_ID',
      body: 'This is an update to a comment in a gist',
      headers: {
        'X-GitHub-Api-Version': '2022-11-28'
      }
    })
    ```
    
- **Response Example**
    
    ```
    Status: 200
    ```
    
    - example
        
        ```json
        {
          "id": 1,
          "node_id": "MDExOkdpc3RDb21tZW50MQ==",
          "url": "https://HOSTNAME/gists/a6db0bec360bb87e9418/comments/1",
          "body": "Just commenting for the sake of commenting",
          "user": {
            "login": "octocat",
            "id": 1,
            "node_id": "MDQ6VXNlcjE=",
            "avatar_url": "https://github.com/images/error/octocat_happy.gif",
            "gravatar_id": "",
            "url": "https://HOSTNAME/users/octocat",
            "html_url": "https://github.com/octocat",
            "followers_url": "https://HOSTNAME/users/octocat/followers",
            "following_url": "https://HOSTNAME/users/octocat/following{/other_user}",
            "gists_url": "https://HOSTNAME/users/octocat/gists{/gist_id}",
            "starred_url": "https://HOSTNAME/users/octocat/starred{/owner}{/repo}",
            "subscriptions_url": "https://HOSTNAME/users/octocat/subscriptions",
            "organizations_url": "https://HOSTNAME/users/octocat/orgs",
            "repos_url": "https://HOSTNAME/users/octocat/repos",
            "events_url": "https://HOSTNAME/users/octocat/events{/privacy}",
            "received_events_url": "https://HOSTNAME/users/octocat/received_events",
            "type": "User",
            "site_admin": false
          },
          "created_at": "2011-04-18T23:23:56Z",
          "updated_at": "2011-04-18T23:23:56Z",
          "author_association": "COLLABORATOR"
        }
        ```
        
    - schema
        
        ```json
        {
          "title": "Gist Comment",
          "description": "A comment made to a gist.",
          "type": "object",
          "properties": {
            "id": {
              "type": "integer",
              "examples": [
                1
              ]
            },
            "node_id": {
              "type": "string",
              "examples": [
                "MDExOkdpc3RDb21tZW50MQ=="
              ]
            },
            "url": {
              "type": "string",
              "format": "uri",
              "examples": [
                "https://HOSTNAME/gists/a6db0bec360bb87e9418/comments/1"
              ]
            },
            "body": {
              "description": "The comment text.",
              "type": "string",
              "maxLength": 65535,
              "examples": [
                "Body of the attachment"
              ]
            },
            "user": {
              "anyOf": [
                {
                  "type": "null"
                },
                {
                  "title": "Simple User",
                  "description": "A GitHub user.",
                  "type": "object",
                  "properties": {
                    "name": {
                      "type": [
                        "string",
                        "null"
                      ]
                    },
                    "email": {
                      "type": [
                        "string",
                        "null"
                      ]
                    },
                    "login": {
                      "type": "string",
                      "examples": [
                        "octocat"
                      ]
                    },
                    "id": {
                      "type": "integer",
                      "format": "int64",
                      "examples": [
                        1
                      ]
                    },
                    "node_id": {
                      "type": "string",
                      "examples": [
                        "MDQ6VXNlcjE="
                      ]
                    },
                    "avatar_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://github.com/images/error/octocat_happy.gif"
                      ]
                    },
                    "gravatar_id": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "examples": [
                        "41d064eb2195891e12d0413f63227ea7"
                      ]
                    },
                    "url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat"
                      ]
                    },
                    "html_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://github.com/octocat"
                      ]
                    },
                    "followers_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/followers"
                      ]
                    },
                    "following_url": {
                      "type": "string",
                      "examples": [
                        "https://HOSTNAME/users/octocat/following{/other_user}"
                      ]
                    },
                    "gists_url": {
                      "type": "string",
                      "examples": [
                        "https://HOSTNAME/users/octocat/gists{/gist_id}"
                      ]
                    },
                    "starred_url": {
                      "type": "string",
                      "examples": [
                        "https://HOSTNAME/users/octocat/starred{/owner}{/repo}"
                      ]
                    },
                    "subscriptions_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/subscriptions"
                      ]
                    },
                    "organizations_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/orgs"
                      ]
                    },
                    "repos_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/repos"
                      ]
                    },
                    "events_url": {
                      "type": "string",
                      "examples": [
                        "https://HOSTNAME/users/octocat/events{/privacy}"
                      ]
                    },
                    "received_events_url": {
                      "type": "string",
                      "format": "uri",
                      "examples": [
                        "https://HOSTNAME/users/octocat/received_events"
                      ]
                    },
                    "type": {
                      "type": "string",
                      "examples": [
                        "User"
                      ]
                    },
                    "site_admin": {
                      "type": "boolean"
                    },
                    "starred_at": {
                      "type": "string",
                      "examples": [
                        "\"2020-07-09T00:17:55Z\""
                      ]
                    },
                    "user_view_type": {
                      "type": "string",
                      "examples": [
                        "public"
                      ]
                    }
                  },
                  "required": [
                    "avatar_url",
                    "events_url",
                    "followers_url",
                    "following_url",
                    "gists_url",
                    "gravatar_id",
                    "html_url",
                    "id",
                    "node_id",
                    "login",
                    "organizations_url",
                    "received_events_url",
                    "repos_url",
                    "site_admin",
                    "starred_url",
                    "subscriptions_url",
                    "type",
                    "url"
                  ]
                }
              ]
            },
            "created_at": {
              "type": "string",
              "format": "date-time",
              "examples": [
                "2011-04-18T23:23:56Z"
              ]
            },
            "updated_at": {
              "type": "string",
              "format": "date-time",
              "examples": [
                "2011-04-18T23:23:56Z"
              ]
            },
            "author_association": {
              "title": "author_association",
              "type": "string",
              "description": "How the author is associated with the repository.",
              "enum": [
                "COLLABORATOR",
                "CONTRIBUTOR",
                "FIRST_TIMER",
                "FIRST_TIME_CONTRIBUTOR",
                "MANNEQUIN",
                "MEMBER",
                "NONE",
                "OWNER"
              ],
              "examples": [
                "OWNER"
              ]
            }
          },
          "required": [
            "url",
            "id",
            "node_id",
            "user",
            "body",
            "author_association",
            "created_at",
            "updated_at"
          ]
        }
        ```
        

### 8. comment 하나 삭제하기

1개의 gist 내에서 댓글을 하나 삭제합니다.

해당 엔드 포인트는 아래 접근 세분화 토큰을 사용하여 동작됩니다.

- GitHub App user access tokens
- Fine-grained personal access tokens

접근 세분화 토큰은 아래의 허가를 반드시 가지고 있어야 합니다.

- “Gists” user permission (write)

**parameters**

- Headers
    - `accept` [string]
        - `application/vnd.github+json` 로 설정하는 것이 추천됩니다.
- Path Parameters
    - `gist_id` [string]  (필수)
        - gist의 uid(고유 아이디)입니다.
    - `comment_id` [integer]  (필수)
        - 댓글의 uid(고유 아이디)입니다.

**HTTP 응답 상태 코드**
 - 204 : No Content

 - 304 : Not modified

 - 403 : Forbidden

 - 404 : Resource not found

- **Request Example**
    
    DELETE /gists/{gist_id}/comments/{comment_id}
    
    ```jsx
    // Octokit.js
    // https://github.com/octokit/core.js#readme
    const octokit = new Octokit({
      auth: 'YOUR-TOKEN'
    })
    
    await octokit.request('DELETE /gists/{gist_id}/comments/{comment_id}', {
      gist_id: 'GIST_ID',
      comment_id: 'COMMENT_ID',
      headers: {
        'X-GitHub-Api-Version': '2022-11-28'
      }
    })
    ```
    
- **Response Example**
    
    ```
    Status: 204
    ```