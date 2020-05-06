## GET /api/continues
진행 중인 게임 팀 이름

### REQUEST BODY
없음

### RESPONSE BODY
```
{
    "teamName": "tigers"
}
```

## PUT /api/continues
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

## GET /api/matches 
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

## POST /api/games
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

## PATCH /api/games
게임 종료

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

## GET /api/games/rounds/ready
현황판(게임 시구 시작 화면)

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


## POST /api/games/rounds/ready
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
    "url": "/mock/matches"
}
```


## GET /api/scores
게임 점수 상황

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


## GET /api/rosters
팀 로스터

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