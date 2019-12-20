[Home](Home)

## vanillax-batch DB Setup

* MySQL
```
CREATE TABLE VXBATCH_ActionSchedule  ( 
	script      	varchar(200) COMMENT '실행스크립트' NOT NULL,
	intervalTime	int(11) COMMENT '실행주기' NULL DEFAULT null,
	idleTime    	varchar(100) COMMENT '미작동시간' NULL DEFAULT null,
	mainScript  	varchar(200) COMMENT '본처리스크립트' NULL DEFAULT null,
	preScript   	varchar(200) COMMENT '전처리스크립트' NULL DEFAULT null,
	postScript  	varchar(200) COMMENT '후처리스크립트' NULL DEFAULT null,
	errorScript 	varchar(200) COMMENT '오류처리스크립트' NULL DEFAULT null,
	inputParam  	varchar(500) COMMENT 'input parameter(json)' NULL DEFAULT null,
	active      	char(1) COMMENT '실행여부' NULL DEFAULT 'N',
	scheduleType	varchar(2) COMMENT 'schedule type' NOT NULL DEFAULT 'FD',
	cron        	varchar(200) COMMENT 'cron expression' NULL DEFAULT null,
	orderSeq    	int(11) COMMENT '나열순서' NULL DEFAULT null,
	regUser     	varchar(100) COMMENT '생성자' NULL DEFAULT null,
	regDate     	timestamp COMMENT '생성일' NULL DEFAULT null,
	modUser     	varchar(100) COMMENT '수정자' NULL DEFAULT null,
	modDate     	timestamp COMMENT '수정일' NULL DEFAULT null,
	PRIMARY KEY(script)
);

CREATE INDEX VXBATCH_ActionSchedule_idx01  
	ON VXBATCH_ActionSchedule(active)
;
CREATE TABLE VXBATCH_ActionScheduleLog  ( 
	id         	int(11) AUTO_INCREMENT NOT NULL,
	script     	varchar(200) NOT NULL,
	startTime  	timestamp NULL DEFAULT null,
	statusCode 	varchar(20) NULL DEFAULT null,
	actionCount	int(11) NULL DEFAULT null,
	error      	text NULL DEFAULT null,
	endTime    	timestamp NULL DEFAULT null,
	duration   	int(11) NULL DEFAULT null,
	regUser    	varchar(100) NULL DEFAULT null,
	regDate    	timestamp NULL DEFAULT null,
	modUser    	varchar(100) NULL DEFAULT null,
	modDate    	timestamp NULL DEFAULT null,
	PRIMARY KEY(id) 
)
;
CREATE INDEX scheduleLog_idx01 ON VXBATCH_ActionScheduleLog(script, startTime)
;
CREATE INDEX ScheduleLog_statusCode_index ON VXBATCH_ActionScheduleLog(statusCode)
;
CREATE TABLE VXBATCH_CommonSequenceData  ( 
	sequenceName     	varchar(100) NOT NULL,
	sequenceIncrement	int(11) UNSIGNED NOT NULL DEFAULT 1,
	sequenceMinValue 	int(11) UNSIGNED NOT NULL DEFAULT 1,
	sequenceMaxValue 	bigint(20) UNSIGNED NOT NULL DEFAULT 18446744073709551615,
	sequenceCurValue 	bigint(20) UNSIGNED NULL DEFAULT 1,
	sequenceCycle    	tinyint(1) NOT NULL DEFAULT 0,
	PRIMARY KEY(sequenceName) 
)
ENGINE = MyISAM
;
INSERT INTO VXBATCH_CommonSequenceData(sequenceName, sequenceIncrement, sequenceMinValue, sequenceMaxValue, sequenceCurValue, sequenceCycle)
  VALUES('scheduleLogSeq', 1, 1, 99999999999, 8524433, 0)
;
INSERT INTO VXBATCH_ActionSchedule(script, intervalTime, idleTime, mainScript, preScript, postScript, errorScript, inputParam, active, scheduleType, cron, orderSeq, regUser, regDate, modUser, modDate)
  VALUES('GLOBAL_CONFIG', 180, '02:00-05:00', NULL, 'crawler.Preprocessor', 'crawler.Postprocessor', 'common.ErrorProcessor', NULL, '', 'FD', NULL, 1, 'SYSTEM', NOW(), NULL, NULL)
;
```
* Sqlite
```
CREATE TABLE VXBATCH_ActionSchedule  ( 
	script      	varchar(200)  NOT NULL,
	intervalTime	int(11)  NULL DEFAULT null,
	idleTime    	varchar(100) NULL DEFAULT null,
	mainScript  	varchar(200) NULL DEFAULT null,
	preScript   	varchar(200)  NULL DEFAULT null,
	postScript  	varchar(200)  NULL DEFAULT null,
	errorScript 	varchar(200)  NULL DEFAULT null,
	inputParam  	varchar(500)  NULL DEFAULT null,
	active      	char(1)  NULL DEFAULT 'N',
	scheduleType	varchar(2)  NOT NULL DEFAULT 'FD',
	cron        	varchar(200)  NULL DEFAULT null,
	orderSeq    	int(11)  NULL DEFAULT null,
	regUser     	varchar(100)  NULL DEFAULT null,
	regDate     	timestamp  NULL DEFAULT null,
	modUser     	varchar(100)  NULL DEFAULT null,
	modDate     	timestamp  NULL DEFAULT null,
	PRIMARY KEY(script)
)
;
CREATE INDEX VXBATCH_ActionSchedule_idx01 ON VXBATCH_ActionSchedule(active)
;

CREATE TABLE VXBATCH_ActionScheduleLog  ( 
	id         	int(11) NOT NULL,
	script     	varchar(200) NOT NULL,
	startTime  	timestamp NULL DEFAULT null,
	statusCode 	varchar(20) NULL DEFAULT null,
	actionCount	int(11) NULL DEFAULT null,
	error      	text NULL DEFAULT null,
	endTime    	timestamp NULL DEFAULT null,
	duration   	int(11) NULL DEFAULT null,
	regUser    	varchar(100) NULL DEFAULT null,
	regDate    	timestamp NULL DEFAULT null,
	modUser    	varchar(100) NULL DEFAULT null,
	modDate    	timestamp NULL DEFAULT null,
	PRIMARY KEY(id) 
)
;
CREATE INDEX scheduleLog_idx01 ON VXBATCH_ActionScheduleLog(script, startTime)
;
CREATE INDEX ScheduleLog_statusCode_index ON VXBATCH_ActionScheduleLog(statusCode)
;
CREATE TABLE VXBATCH_CommonSequenceData  ( 
	sequenceName     	varchar(100) NOT NULL,
	sequenceIncrement	int(11)  NOT NULL DEFAULT 1,
	sequenceMinValue 	int(11)  NOT NULL DEFAULT 1,
	sequenceMaxValue 	bigint(20)  NOT NULL DEFAULT 18446744073709551615,
	sequenceCurValue 	bigint(20)  NULL DEFAULT 1,
	sequenceCycle    	tinyint(1) NOT NULL DEFAULT 0,
	PRIMARY KEY(sequenceName) 
)
;

INSERT INTO VXBATCH_CommonSequenceData(sequenceName, sequenceIncrement, sequenceMinValue, sequenceMaxValue, sequenceCurValue, sequenceCycle)
  VALUES('scheduleLogSeq', 1, 1, 99999999999, 1, 0)
;
INSERT INTO VXBATCH_ActionSchedule(script, intervalTime, idleTime, mainScript, preScript, postScript, errorScript, inputParam, active, scheduleType, cron, orderSeq, regUser, regDate, modUser, modDate)
  VALUES('GLOBAL_CONFIG', 180, '02:00-05:00', NULL, 'crawler.Preprocessor', 'crawler.Postprocessor', 'common.ErrorProcessor', NULL, '', 'FD', NULL, 1, 'SYSTEM', NULL, NULL, NULL)
;
```