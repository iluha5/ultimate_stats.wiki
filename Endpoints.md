Welcome to the ultimate_stats wiki!

# Endpoints API.

1) Requests:
* **GET /tournaments**:<br>
Response: [Array of tournaments] <br>
* **GET /tournaments/tournament001**: <br>
Response:<br>
`{`<br>
`  "id": "tournament001",` <br>
  `"name": "Лорд Новгород 2019",`<br>
  `"country": "Россия",`<br>
  `"place": "Великий Новгород",`<br>
  `"dateStart": "15-02-2019",`<br>
  `"dateEnd": "17-02-2019",`<br>
  `"covering": "Паркет",`<br>
  `"format": "5х5",`<br>
  `"games": "112",`<br>
  `"teams": "44",`<br>
  `"teamsList": [`<br>
    `"01",`<br>
    `"02",`<br>
    `"03",`<br>
    `"04"`<br>
  `],`<br>
  `"divisions": [`<br>
    `"Открытый",`<br>
    `"Женский"`<br>
  `],`<br>
  `"ownerId": "sadfa234sda"`<br>
`}`<br>


2) Requests:
* **GET /games**: <br>
Response: [Array of games] <br>
* **GET /games/game001**<br>
Response: <br>
`{` <br>
  `"id": "game001",`<br>
  `"tournamentID": "sdsrd0-8sdfg098xcv0b-vcbn9",`<br>
  `"logID": "log001",`<br>
  `"ownerID": "sadfa234sda",`<br>
  `"teamOneID": "01",`<br>
  `"teamTwoID": "02",`<br>
  `"inProgress": false,`<br>
  `"isFinished": true,`<br>
  `"offense": "TEAM_TWO",`<br>
  `"win": "TEAM_ONE",`<br>
  `"teamOneScore": 4,`<br>
  `"teamTwoScore": 3,`<br>
  `"codeOne": "C1",`<br>
  `"codeTwo": "C3",`<br>
  `"teamOneTurnovers": 1,`<br>
  `"teamTwoTurnovers": 1,`<br>
  `"fullTimeDuration": 0,`<br>
  `"teamOneOffenceDuration": 0,`<br>
  `"teamTwoOffenceDuration": 0,`<br>
  `"SotgTeamOne": [`<br>
    `-1`<br>
  `],`<br>
  `"SotgTeamTwo": [`<br>
    `-1`<br>
  `],`<br>
  `"SotgCommentsTeamOne": "",`<br>
  `"SotgCommentsTeamTwo": "",`<br>
  `"passesTeamOne": 11,`<br>
  `"passesTeamTwo": 9,`<br>
  `"takenTimeOutsTeamOne": [`<br>
  `],`<br>
  `"takenTimeOutsTeamTwo": [`<br>    
  `],`<br>
  `"takenSotgTimeOutsTeamOne": [`<br>
    `"2430"`<br>
  `],`<br>
  `"takenSotgTimeOutsTeamTwo": [`<br>    
  `],`<br>
  `"injuryStoppageTeamOne": 0,`<br>
  `"injuryStoppageTeamTwo": 0,`<br>
  `"otherCallsTeamOne": 1,`<br>
  `"otherCallsTeamTwo": 0,`<br>
  `"others": [`<br>    
  `],`<br>
  `"shouldUpload": false,`<br>
  `"shouldReload": false,`<br>
  `"shouldSetTimer": true,`<br>
  `"isUploading": false,`<br>
  `"date": "1553929932020",`<br>
  `"timeStart": "9:00",`<br>
  `"timePassed": 2726,`<br>
  `"statisticID": "gs0001",`<br>
  `"rosterID": "ros01",`<br>
  `"isPull": false,`<br>
  `"isTimeOn": false`<br>
`}`<br>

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
`{` <br>
  `"id": "log004",`<br>
  `"list": [`<br>
    `{`<br>
      `"id": "31af1d2d-48e3-4c52-a508-7fb2c7533660",`<br>
      `"type": "TIME_START",`<br>
      `"team": "TEAM_TWO",`<br>
      `"time": "1",`<br>
      `"playerGoal": "",`<br>
      `"playerAssist": "",`<br>
      `"currScoreTeamOne": 0,`<br>
      `"currScoreTeamTwo": 0,`<br>
      `"gameSnapshot": {`<br>
        `"id": "234wefwed3gtttttt",`<br>
        `"tournamentID": "sdsrd0-8sdfg098xcv0b-vcbn9",`<br>
        `"logID": "log004",`<br>
        `"ownerID": "sadfa234sda",`<br>
        `"teamOneID": "06",`<br>
        `"teamTwoID": "07",`<br>
        `"inProgress": false,`<br>
        `"isFinished": false,`<br>
        `"offense": "TEAM_TWO",`<br>
        `"win": -1,`<br>
        `"teamOneScore": 0,`<br>
        `"teamTwoScore": 0,`<br>
        `"codeOne": "C2",`<br>
        `"codeTwo": "C4",`<br>
        `"teamOneTurnovers": 0,`<br>
        `"teamTwoTurnovers": 0,`<br>
        `"fullTimeDuration": 0,`<br>
        `"teamOneOffenceDuration": 0,`<br>
        `"teamTwoOffenceDuration": 0,`<br>
        `"SotgTeamOne": [`<br>
          `-1`<br>
        `],`<br>
        `"SotgTeamTwo": [`<br>
          `-1`<br>
        `],`<br>
        `"SotgCommentsTeamOne": "",`<br>
        `"SotgCommentsTeamTwo": "",`<br>
        `"passesTeamOne": 0,`<br>
        `"passesTeamTwo": 0,`<br>
        `"takenTimeOutsTeamOne": [`<br>
        `],`<br>
        `"takenTimeOutsTeamTwo": [`<br>          
        `],`<br>
        `"takenSotgTimeOutsTeamOne": [`<br>          
        `],`<br>
        `"takenSotgTimeOutsTeamTwo": [`<br>          
        `],`<br>
        `"injuryStoppageTeamOne": 0,`<br>
        `"injuryStoppageTeamTwo": 0,`<br>
        `"otherCallsTeamOne": 0,`<br>
        `"otherCallsTeamTwo": 0,`<br>
        `"others": [`<br>          
        `],`<br>
        `"shouldUpload": false,`<br>
        `"shouldReload": false,`<br>
        `"shouldSetTimer": false,`<br>
        `"isUploading": false,`<br>
        `"date": "1543909942020",`<br>
        `"timeStart": "9:00",`<br>
        `"timePassed": 0,`<br>
        `"statisticID": "gs0003",`<br>
        `"rosterID": "ros03",`<br>
        `"isPull": true,`<br>
        `"isTimeOn": false`<br>
    `}`<br>
`]`<br>
`}`<br>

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


