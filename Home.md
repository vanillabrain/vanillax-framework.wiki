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

#### Batch
* Fixed Delay schedule
* Crond Expression 

#### WebMVC Project getting started
