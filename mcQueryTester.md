# mcQueryTester
###### By Maicon Carneiro (dibiei.blog)
### What is that ?
The mcQueryTester is an Free SQL Stress Test tool that can run the same SQL statement how many times you want using concurrent/parallel connections in Oracle Database.

This is an Java application and can be used in MacOS, Linux and Windows systems. No separte JDBC driver is required.

## A) Get started
#### 1) Download the tool from dibiei.blog repository:
``` shell
mkdir ~/mcQueryTester
cd  ~/mcQueryTester
wget "https://github.com/maiconcarneiro/blog-dibiei/blob/main/mcQueryTester.jar"
```

#### 2) Create a script file with SQL to be executed
###### Example: my_select.sql
``` sql
SELECT SYSDATE FROM DUAL;
```

#### 3) Create a configuration file, example:
``` shell
 java -jar mcQueryTester --create_sample_config
```

#### 4) Modify the configuration file with your environment information
###### Example of sample_config.cfg with minimal required parameters:
``` conf
db.url=cluster01-scan.dibiei.com:1521/racdb_short.dibiei.com
db.user=usr_test
sql.query=my_select.sql
```

#### 5) Execute the mcQueryTester using configuration file
###### Example using sample_config.cfg:
``` bash
java -jar mcQueryTester.jar --config=sample_config.cfg
```

## B) SQL with Bind Variables
To work with BIND variables, you need a aditional file with the bind values.

#### 1) Create a script file with SQL Text and Bind Names to be executed
###### Example: sql/insertMyTable.sql
``` sql
INSERT INTO usr_test.my_table (
    id, column1, column2, column3, column4, column5, column6, column7, column8, column9, column10
) VALUES (
    usr_test.my_table_seq.NEXTVAL, :1, :2, :3, :4, :5, :6, :7, :8, :9, RPAD('X', 4000, 'X')
```

#### 2) Create a file with bind mapping (:position=value)
##### The variables must be listed in the same order as they appear in SQL_TEXT
###### Example: sql/insertMyTable.bind
``` sql
:1='Value1'
:2='Value2'
:3='Value3'
:4='Value4'
:5='Value5'
:6='Value6'
:7='Value7'
:8='Value8'
:9='Value9'
```
##### NOTE 1: In this current version, Named Bind Variables is not supported.
##### NOTE 2: Review all parameters if you get 'Missing IN or OUT parameter at index' error.

#### 3) Create a configuration file where sql.binds property references the bind variables file:
###### Example: inserts.cfg
``` shell
db.url=cluster01-scan.dibiei.com:1521/racdb_short.dibiei.com
db.user=usr_test
sql.query=sql/insertMyTable.sql
sql.binds=sql/insertMyTable.bind
```

#### 3) Execute the he mcQueryTester using configuration file inserts.cfg

```
java -jar mcQueryTester.jar --config=inserts.cfg
```

## C) Workload Control
You can control the workload as a number of concurrent connections and number of executions per connection.

#### Using command line options:

``` bash
--numConnections=32 --numExecs=1000 
```
#### Using properties in configuration file:
``` conf
run.connectios=32
run.execsPerConnection=1000
```

In both examples, the SQL should get a total of 32.000 executions (32 connections X 1000 execs per connection).


## D) Session Control
You can use a file with 'ALTER SESSION' statements to be executed before start the test.

#### 1) Create a .sql file with your own ALTER SESSION:
###### Example: my_alter_sessions1.sql
``` sql
alter session set statistics_level=ALL;
alter session set cell_offload_plan_display=NEVER;
alter session set optimizer_index_caching=100;
alter session set optimizer_index_cost_adj=5;
```

#### 2) Then use the session.session_parameters property referecing this .sql file:
``` conf
session.parameters_file=my_alter_sessions1.sql
```

## E) Session Metrics
The tool can capture the BEGIN and END values from V$MYSTAT and compute the DELTA values automatically. 

For concurrent sessions, the values will be summarized from all sessions and presented as an unique aggregated value.

#### 1) Enable or disable the metrics capture:
You can specify yes/true to enable this feature, or no/false to disable it.
``` conf
session.compute_metrics=yes
```

You can also use command line parameter to enable this:
``` bash
--computeMetrics=yes
```

#### 2) Filtering the metrics names
If you are interested in specific metrics, then you can use any SQL where expression to apply your own filters:
###### Using like:
``` conf
session.metrics_filter="name like 'cell%'"
```
###### Using =:
``` conf
session.metrics_filter="name = 'cell physical IO bytes eligible for smart IOs'"
```

Aditionally, you can combine multiples filter using AND / OR expressions.


## F) Enabling Oracle SQL Translation Framework
You can enable the SQL Translation feature in the mcQueryTester sessions by specifying an profile name in --translationProfileName.

##### Example:
``` shell
java -jar mcQueryTester.jar --config=example.cfg --translationProfileName=USR_TEST.MY_PROFILE1
```