# GET /api/continues
진행 중인 게임 팀 이름

### REQUEST BODY
없음

### RESPONSE BODY
```
{
    "teamName": "tigers"
}
```

# PUT /api/continues
게임 새로하기, 이어하기 선택

### REQUEST BODY
```
{
	"isNewGame" : true
}
```

### RESPONSE BODY
```
{
    "url": "/mock/matches"
}
```

# GET /api/matches 
대진표

### REQUEST BODY
없음

### RESPONSE BODY
```
[
  {
    "id": 1,
    "homeTeam": "Marvel",
    "awayTeam": "Captain",
    "selectable": true
  },
  {
    "id": 2,
    "homeTeam": "Tigers",
    "awayTeam": "Twins",
    "selectable": true
  },
  {
    "id": 3,
    "homeTeam": "Dodgers",
    "awayTeam": "Rockets",
    "selectable": false
  }
]
```

# POST /api/games
팀 선택 확인

### REQUEST BODY
```
{
	"isNewGame" : true
}
```

### RESPONSE BODY
```
{
    "url": "/mock/matches"
}
```

# PATCH /api/games
게임 종료

### REQUEST BODY
```
{
	"gameId" : 1
}
```
### RESPONSE HEADER
성공 시 응답코드 204(NO_CONTENT)

없는 ID로 요청 시 응답코드 400(BAD REQUEST)

### RESPONSE BODY
없음 

# GET /api/games/rounds/ready?status=true (수정 중)
현황판(처음 시구 전 화면)
- if(status) { 새로운 게임 }
- else { 이어하기 }

### RESPONSE BODY
```
{
    "homeTeam": {
        "name": "Captain",
        "score": 1,
        "pitcher": {
            "name": "최동원",
            "mount": 39,
            "hit": 0,
            "pitcher": true
        },
        "offense": false,
        "userTeam": true
    },
    "awayTeam": {
        "name": "Marvel",
        "score": 5,
        "pitcher": {
            "name": "류현진",
            "mount": 36,
            "hit": 0,
            "pitcher": true
        },
        "offense": true,
        "userTeam": false
    },
    "inning": {
        "inning": 2,
        "half": "초",
        "offenseOrDefense": "수비",
        "plate": [
            {
                "plate": 6,
                "batter": {
                    "name": "김광진",
                    "mount": 1,
                    "hit": 0,
                    "pitcher": false
                },
                "rounds": [
                    {
                        "decision": "스트라이크",
                        "strike": 1,
                        "ball": 0
                    },
                    {
                        "decision": "볼",
                        "strike": 1,
                        "ball": 1
                    },
                    {
                        "decision": "볼",
                        "strike": 1,
                        "ball": 2
                    },
                    {
                        "decision": "볼",
                        "strike": 1,
                        "ball": 3
                    },
                    {
                        "decision": "스트라이크",
                        "strike": 2,
                        "ball": 3
                    },
                    {
                        "decision": "안타!",
                        "strike": 0,
                        "ball": 0
                    }
                ]
            },
            {
                "plate": 7,
                "batter": {
                    "name": "이용대",
                    "mount": 2,
                    "hit": 1,
                    "pitcher": false
                },
                "rounds": [
                    {
                        "decision": "스트라이크",
                        "strike": 1,
                        "ball": 0
                    },
                    {
                        "decision": "볼",
                        "strike": 1,
                        "ball": 1
                    },
                    {
                        "decision": "스트라이크",
                        "strike": 2,
                        "ball": 1
                    },
                    {
                        "decision": "스트라이크",
                        "strike": 3,
                        "ball": 1
                    },
                    {
                        "decision": "아웃!",
                        "strike": 0,
                        "ball": 0
                    }
                ]
            }
        ]
    }
}
```


# POST /api/games/rounds/pitch (수정 중)
현황판(한 번 시구 후 화면)

### REQUEST BODY
```
{
	"isNewGame" : true
}
```

### RESPONSE BODY
```
{
    "homeTeam": {
        "name": "Captain",
        "score": 1,
        "pitcher": {
            "name": "최동원",
            "mount": 39,
            "hit": 0,
            "pitcher": true
        },
        "offense": false,
        "userTeam": true
    },
    "awayTeam": {
        "name": "Marvel",
        "score": 5,
        "pitcher": {
            "name": "류현진",
            "mount": 36,
            "hit": 0,
            "pitcher": true
        },
        "offense": true,
        "userTeam": false
    },
    "inning": {
        "inning": 2,
        "half": "초",
        "offenseOrDefense": "수비",
        "plates": {
            "plate": 6,
            "batter": {
                "name": "김광진",
                "mount": 1,
                "hit": 0,
                "pitcher": false
            },
            "rounds": {
                "decision": "스트라이크",
                "strike": 1,
                "ball": 0
            }
        }
    }
}
```


# GET /api/scores
게임 점수 상황

### RESPONSE BODY
```
[
    {
        "team": "Tigers",
        "totalScore": 3,
        "inningScore": [
            1,
            0,
            2
        ]
    },
    {
        "team": "twins",
        "totalScore": 3,
        "inningScore": [
            0,
            3
        ]
    }
]
```


# GET /api/rosters
팀 로스터

### RESPONSE BODY
```
[
  {
    "team": "Captain",
    "isOffense": false,
    "currentPlayer": "류현진",
    "roundRecords": [
      {
        "player": "김광진",
        "mounts": 1,
        "hits": 1,
        "outs": 0,
        "average": 1
      },
      {
        "player": "박영권",
        "mounts": 1,
        "hits": 1,
        "outs": 0,
        "average": 1
      },
      {
        "player": "한양범",
        "mounts": 1,
        "hits": 1,
        "outs": 0,
        "average": 1
      }
    ],
    "totals": {
      "hits": 4,
      "outs": 5,
      "mounts": 9
    }
  },
  {
    "team": "Marvel",
    "isOffense": true,
    "currentPlayer": "최동수",
    "roundRecords": [
      {
        "player": "김광진",
        "mounts": 1,
        "hits": 1,
        "outs": 0,
        "average": 1
      },
      {
        "player": "이동규",
        "mounts": 1,
        "hits": 0,
        "outs": 1,
        "average": 1
      },
      {
        "player": "박영권",
        "mounts": 1,
        "hits": 1,
        "outs": 0,
        "average": 1
      },
      {
        "player": "한양범",
        "mounts": 1,
        "hits": 1,
        "outs": 0,
        "average": 1
      }
    ],
    "totals": {
      "hits": 4,
      "outs": 5,
      "mounts": 9
    }
  }
]
```