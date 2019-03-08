Welcome to the ultimate_stats wiki!

# Endpoints API.

1) Requests:
* **GET /tournaments**:<br>
Response: [Array of tournaments] <br>
* **GET /tournaments/tournament001**: <br>
Response:<br>

```json
{
  "id": "tournament001",
  "name": "Лорд Новгород 2019",
  "country": "Россия",
  "place": "Великий Новгород",
  "dateStart": "15-02-2019",
  "dateEnd": "17-02-2019",
  "covering": "Паркет",
  "format": "5х5",
  "games": "112",
  "teams": "44",
  "teamsList": [
    "01",
    "02",
    "03",
    "04"
  ],
  "divisions": [
    "Открытый",
    "Женский"
  ],
  "ownerId": "sadfa234sda"
}
```


2) Requests:
* **GET /games**: <br>
Response: [Array of games] <br>
* **GET /games/game001**<br>
Response: <br>
```json
{
  "id": "game001",
  "tournamentID": "tournament001",
  "logID": "log001",
  "ownerID": "sadfa234sda",
  "teamOneID": "01",
  "teamTwoID": "02",
  "inProgress": false,
  "isFinished": true,
  "offense": "TEAM_TWO",
  "win": "TEAM_ONE",
  "teamOneScore": 4,
  "teamTwoScore": 3,
  "codeOne": "C1",
  "codeTwo": "C3",
  "teamOneTurnovers": 1,
  "teamTwoTurnovers": 1,
  "fullTimeDuration": 0,
  "teamOneOffenceDuration": 0,
  "teamTwoOffenceDuration": 0,
  "SotgTeamOne": [
    -1
  ],
  "SotgTeamTwo": [
    -1
  ],
  "SotgCommentsTeamOne": "",
  "SotgCommentsTeamTwo": "",
  "passesTeamOne": 11,
  "passesTeamTwo": 9,
  "takenTimeOutsTeamOne": [
    
  ],
  "takenTimeOutsTeamTwo": [
    
  ],
  "takenSotgTimeOutsTeamOne": [
    "2430"
  ],
  "takenSotgTimeOutsTeamTwo": [
    
  ],
  "injuryStoppageTeamOne": 0,
  "injuryStoppageTeamTwo": 0,
  "otherCallsTeamOne": 1,
  "otherCallsTeamTwo": 0,
  "others": [
    
  ],
  "shouldUpload": false,
  "shouldReload": false,
  "shouldSetTimer": true,
  "isUploading": false,
  "date": "1553929932020",
  "timeStart": "9:00",
  "timePassed": 2726,
  "statisticID": "gs0001",
  "rosterID": "ros01",
  "isPull": false,
  "isTimeOn": false
}
```

* **PUT /games/game001**<br>
[Should include body with the same data from previouse get request]


3) Requests:
* **/teams** <br>
Response: [Array of teams] <br>
* **/teams/team01**<br>
Response: <br>
`{`<br>
  `"id": "team01",`<br>
  `"name": "РеалФайв",`<br>
  `"players": 5,`<br>
  `"games": 4,`<br>
  `"rosterID": "ros01"`<br>
`}`<br>

4) Requests:
* **/players** <br>
Response: [Array of players] <br>
* **/players/r0001**<br>
Response: <br>
`{` <br>
  `"id": "r0001",`<br>
  `"firstName": "Александр",`<br>
  `"secondName": "Кацнельсон",`<br>
  `"patronymic": "",`<br>
  `"dateOfBirth": "03-02-1988",`<br>
  `"g175": "",`<br>
  `"vk": "",`<br>
  `"fb": "",`<br>
  `"email": "",`<br>
  `"avatar": "",`<br>
  `"isCaptian": true,`<br>
  `"isCoach": false,`<br>
  `"isSotgCaptain": false,`<br>
  `"description": ""`<br>
`}`<br>

5) Requests:
* **/logs** <br>
Response: [Array of logs] <br>
* **/logs/log004**<br>
Response: <br>
```json
{
  "id": "log004",
  "list": [
    {
      "id": "31af1d2d-48e3-4c52-a508-7fb2c7533660",
      "type": "TIME_START",
      "team": "TEAM_TWO",
      "time": "1",
      "playerGoal": "",
      "playerAssist": "",
      "currScoreTeamOne": 0,
      "currScoreTeamTwo": 0,
      "gameSnapshot": {
        "id": "234wefwed3gtttttt",
        "tournamentID": "sdsrd0-8sdfg098xcv0b-vcbn9",
        "logID": "log004",
        "ownerID": "sadfa234sda",
        "teamOneID": "06",
        "teamTwoID": "07",
        "inProgress": false,
        "isFinished": false,
        "offense": "TEAM_TWO",
        "win": -1,
        "teamOneScore": 0,
        "teamTwoScore": 0,
        "codeOne": "C2",
        "codeTwo": "C4",
        "teamOneTurnovers": 0,
        "teamTwoTurnovers": 0,
        "fullTimeDuration": 0,
        "teamOneOffenceDuration": 0,
        "teamTwoOffenceDuration": 0,
        "SotgTeamOne": [
          -1
        ],
        "SotgTeamTwo": [
          -1
        ],
        "SotgCommentsTeamOne": "",
        "SotgCommentsTeamTwo": "",
        "passesTeamOne": 0,
        "passesTeamTwo": 0,
        "takenTimeOutsTeamOne": [
          
        ],
        "takenTimeOutsTeamTwo": [
          
        ],
        "takenSotgTimeOutsTeamOne": [
          
        ],
        "takenSotgTimeOutsTeamTwo": [
          
        ],
        "injuryStoppageTeamOne": 0,
        "injuryStoppageTeamTwo": 0,
        "otherCallsTeamOne": 0,
        "otherCallsTeamTwo": 0,
        "others": [
          
        ],
        "shouldUpload": false,
        "shouldReload": false,
        "shouldSetTimer": false,
        "isUploading": false,
        "date": "1543909942020",
        "timeStart": "9:00",
        "timePassed": 0,
        "statisticID": "gs0003",
        "rosterID": "ros03",
        "isPull": true,
        "isTimeOn": false
      }
    }
  ]
}
```

* **PUT /logs/log004**<br>
[Should include body with the same data from previouse get request]

6) Requests:
* **/rosters** <br>
Response: [Array of teams] <br>
* **/rosters/ros01**<br>
Response: <br>
`{` <br>
`"id": "ros01",`<br>
`"players": [`<br>
`{`<br>
`"id": "r0001",`<br>
`"num": 4`<br>
`},`<br>
`{`<br>
`"id": "r0002",`<br>
`"num": 5`<br>
`},`<br>
`{`<br>
`"id": "r0003",`<br>
`"num": 23`<br>
`},`<br>
`{`<br>
`"id": "r0004",`<br>
`"num": 16`<br>
`}`<br>
`]`<br>
`}`<br>

7) Requests:
* **/teams** <br>
Response: [Array of teams] <br>
* **/teams/01**<br>
Response: <br>
`{`<br>
  `"id": "01",`<br>
  `"name": "РеалФайв",`<br>
  `"players": 5,`<br>
  `"games": 4,`<br>
  `"rosterID": "ros01"`<br>
`}`<br>


