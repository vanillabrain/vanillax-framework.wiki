## Vanillax Framework

#### Architecture
```
 +-----------------+
 | vanillax-batch  |
 +-----------------+
 +-----------------+
 | vanillax-webmvc |
 +-----------------+
 +-----------------+
 | vanillax-core   |
 +-----------------+
 +-----------------+
 | Java VM         |
 +-----------------+
```

#### Core
* Object Dynamic Loading : Pure groovy
* ORM 

#### WebMVC
* RESTful API
* REST Request Handling Process (e.g. GET)
```
 +--------+           +-----------+     +-------------+  +------------------+ 
 | Client |           +  Filters  |     |  Service    |  | Repository (SQL) |
 +----+---+           +------+----+     +------+------+  +---------+--------+
      | Rest Request (GET)   |                 |                   |
      |--------------------->|                 |                   |
      |                      |--+              |                   |
      |                      |  | preprocess   |                   |
      |                      |<-+              |                   |
      |                      |      find()     |                   |
      |                      |---------------->|  execute SQL      |
      |                      |                 |-----------------> |
      |                      |                 |                   |
      |                      |--+              |                   |
      |                      |  | postprocess  |                   |
      |                      |<-+              |                   |
      |                      |                 |                   |
      |                      |                 |                   |
      |                      |                 |                   |
```
* Service methods
```
---------------------------------------------------
 정의할 수 있는 함수
---------------------------------------------------
 def find(data) : findOne(), findMany()함수가 정의되어있지 않으면 GET 방식에서 기본 호출
 def findOne(data) : URI 마지막에 ID 값이 정의되어있는 경우 호출. 예) /rest/myService/1234
 def findMany(data) : URI 마지막에 ID 값이 정의되어있지 않은 경우 호출. 예) /rest/myService
 def insert(data) : POST 방식에서 기본 호출
 def post(data) : insert() 함수가 정의되어있지 않은 경우 POST 방식에서 호출.
 def update(data) : PUT 방식에서 기본 호출. 결과를 반환하지 않음.
 def put(data) : update() 함수가 정의되어있지 않은 경우 PUT 방식에서 호출. 결과를 반환하지 않음.
 def delete(data) : DELETE 방식에서 기본 호출. 결과를 반환하지 않음.

---------------------------------------------------
 함수 인자값 data의 내용
---------------------------------------------------
 data._request : HttpServletRequest
 data._response : HttpServletResponse
 data._param : HttpServletRequest.getParameters() 결과를 맵형태로 제공
 data._path : 현재 서비스를 기준으로 뒷 URI. 예) http://cda.3hand.io/rest/user/info --> user라는 서비스에서 data._path는 "info"
 data._input : POST, PUT 방식의 입력데이터. GET방식일때는 비어있는 Map이 들어온다.
 data._input._userId : 현재 로그인한 사용자의 사용자ID

```

#### Batch
* Scheduling Types
    * Fixed Delay schedule
    * Crond Expression 
* DB Tables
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
* [DB setup](DB_setup)
* Batch Process Sequence
```
 +-----------------+                +-------------+    +--------------+    +--------------+    +--------------+   +--------------+   +--------------+  +-------------------+   
 |  WorkerDefault  |                | StartLogger |    | Preprocessor |    |    Action    |    | Postprocessor|   | EndLogger    |   | ErrorLogger  |  | CustomErrorAction |
 |   :IWorker      |                | :ActionBase |    | :ActionBase  |    | :ActionBase  |    | :ActionBase  |   | :ActionBase  |   | :IErrorAction|  | :IErrorAction     |
 +--------+--------+                +------+------+    +------+-------+    +------+-------+    +------+-------+   +------+-------+   +------+-------+  +---------+---------+
          |                                |                  |                   |                   |                  |                  |                    |        
          +---+                            |                  |                   |                   |                  |                  |                    |        
          |   | check idletime             |                  |                   |                   |                  |                  |                    |        
          |<--+                            |                  |                   |                   |                  |                  |                    |        
          |                                |                  |                   |                   |                  |                  |                    |        
          +---+                            |                  |                   |                   |                  |                  |                    |        
          |   | check running by           |                  |                   |                   |                  |                  |                    |        
          |   |  other worker              |                  |                   |                   |                  |                  |                    |        
          |<--+                            |                  |                   |                   |                  |                  |                    |        
          |                                |                  |                   |                   |                  |                  |                    |        
          | process() : write starting log |                  |                   |                   |                  |                  |                    |        
          |        on ScheduleLog Table    |                  |                   |                   |                  |                  |                    |        
          |------------------------------> |                  |                   |                   |                  |                  |                    |        
          |                                |                  |                   |                   |                  |                  |                    |        
          | process() : callbacked before  |                  |                   |                   |                  |                  |                    |        
          |    invoking main Action's process()               |                   |                   |                  |                  |                    |        
          |-------------------------------------------------> |                   |                   |                  |                  |                    |        
          |                                |                  |                   |                   |                  |                  |                    |        
          | process() : main process       |                  |                   |                   |                  |                  |                    |        
          |---------------------------------------------------------------------> |                   |                  |                  |                    |        
          |                                |                  |                   |                   |                  |                  |                    |        
          | process() : post process. callbacked after doing main Action's process() method           |                  |                  |                    |        
          |-----------------------------------------------------------------------------------------> |                  |                  |                    |        
          |                                |                  |                   |                   |                  |                  |                    |        
          | process() : update log on ScheduleLog table in DB. invoked when batch process finished in normal             |                  |                    |        
          |------------------------------------------------------------------------------------------------------------> |                  |                    |        
          |                                |                  |                   |                   |                  |                  |                    |        
          | process() : update log with error message  on ScheduleLog table in DB. invoked when batch process throw a Exception             |                    |        
          |-------------------------------------------------------------------------------------------------------------------------------> |                    |        
          |                                |                  |                   |                   |                  |                  |                    |        
          | process() : custom error processor. invoked when batch process throw a Exception and custom ErrorAction defined                 |                    |        
          |----------------------------------------------------------------------------------------------------------------------------------------------------> |        
          |                                |                  |                   |                   |                  |                  |                    |        
          |                                |                  |                   |                   |                  |                  |                    |        

```
* Batch Process Classes' parameters
```groovy
try{
    vanillax.framework.batch.scheduler.ScheduleInfo scheduleInfo// read from ActionSchedule Table in DB
    def scheduleLogDoc = StartLogger.process(scheduleInfo)
    def result = Preprocessor.process(scheduleInfo)
    result = Action.process(result) //result._param = ScheduleInfo.inputParam
    Postprocessor.process(result)
    EndLogger.process(scheduleLogDoc)
}catch(Exception e){
    ErrorLogger.process(scheduleLogDoc, e)
    CustomErrorAction.process(scheduleInfo, e)
}
```
#### WebMVC Project getting started
