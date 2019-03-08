Welcome to the ultimate_stats wiki!

# Endpoints API.

1) Requests:
* **GET /tournaments**
* **GET /tournaments/tournament001**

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
* ** GET /games**
*  **GET /games/3564gfdfg**

`{` <br>
  `"id": "3564gfdfg",`<br>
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