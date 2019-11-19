###  DB Tables : 

*  ActionSchedule : Schedule of Batch Action
```
     ActionSchedule                                       
   +---------------------------------------------------+
   | script        varchar(200) 실행스크립트            |
   +---------------------------------------------------+
   | intervalTime  int(11)      실행주기                |
   | idleTime      varchar(100) 미작동시간              |
   | mainScript    varchar(200) 본처리스크립트          |
   | preScript     varchar(200) 전처리스크립트          |
   | postScript    varchar(200) 후처리스크립트          |
   | errorScript   varchar(200) 오류처리스크립트        |
   | inputParam    varchar(500) input parameter(json)  |
   | active        char(1)      실행여부               |
   | scheduleType  varchar(2)   schedule scheduleType  |
   | cron          varchar(200) cron expression        |
   | orderSeq      int(11)      나열순서               |
   | regUser       varchar(100) 생성자                 |
   | regDate       timestamp    생성일                 |
   | modUser       varchar(100) 수정자                 |
   | modDate       timestamp    수정일                 |
   +---------------------------------------------------+
```

* ScheduleLog : Log of Action
```
     ScheduleLog                                         
   +----------------------------------------------------------+
   | id             int(11)        ID                         |
   +----------------------------------------------------------+
   | script         varchar(200)   running script name        |
   | startTime      timestamp      starting time of Action    |
   | statusCode     varchar(20)    status code of Action      |
   | actionCount    int(11)        deprecated                 |
   | error          text           Exception stack trace      | 
   | endTime        timestamp      ending time of Action      |
   | duration       int(11)        gap between start end time |
   | regUser        varchar(100)   inserting user id          |
   | regDate        timestamp      inserting date             |
   | modUser        varchar(100)   modifying user id          |
   | modDate        timestamp      modifying date             |
   +----------------------------------------------------------+
```
* CommonSequenceData : Sequence Increasing Number Table
```
    CommonSequenceData 
   +--------------------------------------------------------+
   | sequenceName         varchar(100)  Sequence Name (key) |
   +--------------------------------------------------------+
   | sequenceIncrement    int(11)       increment term      |
   | sequenceMinValue     int(11)       minimum value       |
   | sequenceMaxValue     bigint(20)    maxinum value       |
   | sequenceCurValue     bigint(20)    current value       |
   | sequenceCycle        tinyint(1)    cycle of term       |
   +--------------------------------------------------------+
```