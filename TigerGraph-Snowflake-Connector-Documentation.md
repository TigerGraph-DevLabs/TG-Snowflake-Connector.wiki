This documentation page is to help new users get started with the Snowflake connector for TigerGraph. The page is divided into the following sections:

* [**Getting started**](#Getting-Started)
  * [Snowflake Overview](#Snowflake-Overview)
  * [Pre-requisites](#pre-requisites)
* [**Setting up Snowflake and TigerGraph**](#Setting-up-Snowflake-and-TigerGraph)
  * [Configuration Setup Script](#Configuration-Setup-Script)
    * [Application Usage](#Application-Usage)
    * [Example](#Example)
    * [Script sample output](#Script-sample-output)
  * [Configuring Snowflake connection](#Configuring-Snowflake-connection)
    * [Configure Snowflake table to be imported](#Configure-Snowflake-table-to-be-imported)
  * [Configuring TigerGraph as a connection](#Configuring-TigerGraph-as-a-connection)
    * [Security setup using TigerGraph Authorization tokens](#Security-setup-using-TigerGraph-Authorization-tokens)
    * [Setting up data transmission configuration](#Setting-up-data-transmission-configuration)
* [**Data Loading Setup**](#Data-Loading-Setup)
  * [Loading job naming and column mapping](#Loading-job-naming-and-column-mapping)
  * [Loading Job Creation](#Loading-Job-Creation)
* [**Data Loading Job Execution**](#DataLoading-Job-Execution)
  * [Checking the size of data in the database](#Checking-the-size-of-data-in-the-database)
  * [Logging support](#Logging-support)

# Getting Started
## Snowflake Overview 
Snowflake is a data warehouse built for the cloud. Snowflake’s fully automated technology enables low administration overhead and allows businesses to focus on getting the most impactful data insights to power business decisions. Snowflake is a positive addition to any data-driven organization. Read more about [Snowflake](https://www.snowflake.net/product).

For Snowflake customers, storing data in the cloud makes all the sense due to low operational cost as well as deep support for analytics for tabular data. However, not all data can be analyzed using SQL querying capabilities. If the data has a lot of connections, the relational data model can be a big disadvantage from both analytical capabilities as well as performance perspective. 

## Pre-requisites
TigerGraph, the only scalable graph database for the enterprise, expands your Snowflake data warehouse’s data and analytics capabilities. TigerGraph delivers broader insight into all the relationships from your data, not just tabular data. TigerGraph and Snowflake are a powerful combination.

Before you begin, please make sure that your environment is running the compatible versions of the services:
* **Spark 2.4.6+**
* **TigerGraph 3.1.1+**

# Setting up Snowflake and TigerGraph
## Configuration Setup Script
Configuration and setup is managed by the following files:
```
SF2TGconfig.jar 
SF2TG.sh
```
These files are located in the install directory. They are used for automatically generating and formatting the `connector.yaml` file, which is used by `TigerGraphConnector.jar`.

### Application Usage

```
./SF2TG.sh [-h] [[sfuser=<SFUsername> 
                  sfpassword=<SFPassword> sfurl=<SFURL>                
                  sfdb=<SFDatabase> sfschema=<SFSchema> 
                  tguser=<TGUsername> tgpassword=<TGPassword> 
                  tgip=<TGMachineIP> tgtoken=<TGToken> 
                  graph=<TGGraphName> 
                 
                  [eol=<end_of_line_symbol] [sep=<column_delimiter>] 
                  [numPartitions=<loading_partitions>]
                  [batchSize=<loading_batchSize>] 
                  [debug=<spark_debug_value>]
                  <SFTablename1:TGLoadingJob1:TGFilename 
                   SFTablename2:TGLoadingJob2:TGFilename ...>]

```
### Example
./SF2TG.sh -h will simply print out the usage of the script:
```
Usage: ./SF2TG [-h] [sfuser=<SFUsername> sfpassword=<SFPassword> sfurl=<SFURL> sfdb=<SFDatabase> sfschema=<SFSchema> tguser=<TGUsername> tgpassword=<TGPassword> tgip=<TGMachineIP> tgtoken=<TGToken> graph=<TGGraphName>] [eol=<end_of_line_symbol] [sep=<column_delimiter>] [numPartitions=<loading_partitions>] [batchSize=<loading_batchSize>] [debug=<spark_debug_value>] [<SFTablename1:TGLoadingJob1:TGFilename SFTablename2:TGLoadingJob2:TGFilename ...>]
```
### Script sample output:
Here is an example of calling the script to get the actual output:
```
./SF2TG.sh sfuser=kcai sfpassword=Wasdqer2 sfurl=fka25931.us-east-1 sfdb=TEST_CONNECT sfschema=Friend tguser=tigergraph tgpassword=tigergraph tgip=3.84.42.120 graph=SimSwapPoC batchSize=999 debug=1 numPartitions=999 eol="\t" sep='|' debug=9999 tgtoken=do5t6bmng5kaumbaufrbsghr0dr9cigs coworkers:load_job_IMSI_csv_1619483721639:MyDataSource PERSONS:fakeLoader:f1 FRIENDS:fakeLoader:f2

Connecting to Snowflake
Snowflake Connected

Getting tables
Getting columns for table: COWORKERS
Getting columns for table: FRIENDS
Getting columns for table: PERSONS

Snowflake tables: [COWORKERS, FRIENDS, PERSONS]
Snowflake columns: {COWORKERS=[PERSON1, PERSON2], FRIENDS=[PERSON1, PERSON2], PERSONS=[ID]}

TG loading jobs: {load_job_csv_1619483014492=[MyDataSource], load_incident=[f], load_job_csv_1619483721639=[MyDataSource], load_job_csv_1619484409697=[MyDataSource], load_job_txt_1619482873692=[MyDataSource], fakeLoader=[f1, f2], whereLoading=[f1], edgeLoad=[f], load_job_csv_1619483264132=[MyDataSource]}

Printing to YAML file: /home/tigergraph/connector.yaml
```
Before running any job, the configuration file needs to be changed to point to the right IP address of source and destination systems as follows:
* `TIGER_IP stands for TigerGraph's IP`
* `SPARK_IP stands for Spark Master's IP`

## Configuring Snowflake connection
```
# snowflake config
sfURL: lla10179.us-east-1.snowflakecomputing.com
sfUser: liusx
sfPassword: WxW7b6xJtW
sfDatabase: tg_spark
sfSchema: synthea30g
```
### Configure Snowflake table to be imported
`sfDbtable: [patients,conditions,devices,encounters,observations]`

## Configuring TigerGraph as a connection 
Users can configure the following TigerGraph-related parameters:
```
# tigergraph config
driver: com.tigergraph.jdbc.Driver
# Replace TIGER_IP with tigergraph's ip
url: jdbc:tg:http://TIGER_IP:14240
username: tigergraph
password: tiger
token: k670rl16ons3536a8tf2upb5jlmrfg0
# graph name
graph: synthea
```
> Note: If authentication is turned on, the user name and password verification is invalid, and token authentication must be used
 
### Security setup using TigerGraph Authorization tokens
If you are not familiar with TigerGraph Auth tokens usage,, refer to [User Privileges and Authentication](https://docs.tigergraph.com/admin/admin-guide/user-access-management/user-privileges-and-authentication#creating-tokens)

A user must have a secret before they create a token. Secrets are generated in GSQL (see CREATE SECRET below). The endpoint `GET /requesttoken` is used to create a token. The endpoint has two parameters:
* secret (required): the user's secret
* lifetime (optional): the lifetime for the token, in seconds. The default is one month, approximately 2.6 million seconds.
```
curl -X GET 'TIGER_IP:9000/requesttoken?secret=jiokmfqqfu2f95qs6ug85o89rpkneib3&lifetime=1000000'
```
### Setting up data transmission configuration
```
batchsize: 5000
# This symbol is used to represent a delimiter during transmission.
sep: ','
# This symbol is used to represent a newline during transmission.
eol: "\n"
debug: 0
# Maximum number of partitions for Spark.If the data volume is too large, consider increasing this value
numPartitions: 150
```
# Data Loading Setup
## Loading job naming and column mapping
```
mappingRules:
  # Table name in snowFlake
  conditions:
    # loading job name
    "dbtable": "job loadCondition"
    "jobConfig":
      # The order of the columns that need to be selected in snowFlake must be the same as the order in the loading job, otherwise there will be problems inserting data
      "sfColumn": "START,STOP,PATIENT,ENCOUNTER,CODE,DESCRIPTION"
      #Filename defined in the loading job.It must be the same as the FILENAME in the loading job, otherwise the import will be problematic
      "filename": condition_file
  providers:
    "dbtable": "job loadProvider"
    "jobConfig":
      "sfColumn": "ID,ORGANIZATION,NAME,GENDER,SPECIALITY,ADDRESS,CITY,STATE,ZIP,LAT,LON,UTILIZATION"
      "filename": provider_file
```
## Loading Job Creation
Next step is to install a loading job. This needs to be done using GSQL shell. If you need help with creating loading jobs, the instructions for creating GSQL data loading jobs are in TigerGraph product documentation link below: [Creating a Loading Job](https://docs.tigergraph.com/dev/gsql-ref/ddl-and-loading/creating-a-loading-job)

```
CREATE LOADING JOB loadCondition FOR GRAPH synthea {
  DEFINE FILENAME condition_file;
  LOAD condition_file TO VERTEX Condition VALUES($4, $4, $5, $0, $1) USING SEPARATOR=",", HEADER="true", EOL="\n"; 
  LOAD condition_file TO EDGE hasCondition VALUES($2, $4, $0, $1) USING SEPARATOR=",", HEADER="true", EOL="\n";
}


CREATE LOADING JOB loadProvider FOR GRAPH synthea {
  DEFINE FILENAME provider_file; 

  LOAD provider_file TO VERTEX Provider VALUES($0, $2, $3, $4, $11) USING SEPARATOR=",", HEADER="true", EOL="\n"; 
  LOAD provider_file TO VERTEX Address VALUES($0, $5) USING SEPARATOR=",", HEADER="true", EOL="\n"; 
  LOAD provider_file TO EDGE worksAt VALUES($0, $1) USING SEPARATOR=",", HEADER="true", EOL="\n"; 
  LOAD provider_file TO EDGE addressInZip VALUES($5, $8) USING SEPARATOR=",", HEADER="true", EOL="\n"; 
  LOAD provider_file TO EDGE zipInCity VALUES($8, $6) USING SEPARATOR=",", HEADER="true", EOL="\n"; 
  LOAD provider_file TO EDGE zipInState VALUES($8, $7) USING SEPARATOR=",", HEADER="true", EOL="\n"; 
  LOAD provider_file TO EDGE cityInState VALUES($7, $7) USING SEPARATOR=",", HEADER="true", EOL="\n";
}
```

# Data Loading Job Execution
The data loading job is ready for execution. The instructions to run the job are as follows:
```
# Enter spark directory
$ cd $SPARK_HOME

# Need to modify the spark master address
# The test uses standalone build
# If you use mesos or other spark clusters, you need to modify the startup command
$ bin/spark-submit --class com.tigergraph.spark_connector.SF2Spark2Tg --master spark://SPARK_IP:7077 /home/ubuntu/tiger_connector/TigerGraphConnector.jar /home/ubuntu/tiger_connector/connector.yaml
```
## Checking the size of data in the database
If the authentication is turned on, you need to add a token when you use this method to clear the graph and query the graph.
```
curl -X DELETE -H "Authorization: Bearer k670rl16oncs359la8tf2upb5jlmrfg0" "http://TIGER_IP:9000/graph/synthea/vertices/Patient?count_only=true"
# You need to install jq first
sudo apt install jq

# Number of vertex
curl -X POST 'http://TIGER_IP:9000/builtins/synthea' -d  '{"function":"stat_vertex_number","type":"*"}' | jq .

# Number of edge
curl -X POST 'http://TIGER_IP:9000/builtins/synthea' -d  '{"function":"stat_edge_number","type":"*"}' | jq .
```
## Logging support
The connector has basic logging support. The log messages print information about critical tasks to help with debugging jobs. Here are the excerpts of sample log output:
```
# in write method: When the write method is entered it is printed
21/03/11 10:31:29 INFO loadBegin: [ patients ] begin load data
21/03/11 10:31:30 INFO loadBegin: [ conditions ] begin load data

# in write method: Print when the tables write to tiger graph is complete
21/03/11 10:31:41 INFO loadSuccess: [ payers ] load success, consume time: 5 s
21/03/11 10:31:41 INFO loadBegin: [ organizations ] begin load data
21/03/11 10:31:42 INFO loadSuccess: [ devices ] load success, consume time: 10 s
21/03/11 10:31:45 INFO loadSuccess: [ patients ] load success, consume time: 16 s
21/03/11 10:31:45 INFO loadBegin: [ imaging_studies ] begin load data
21/03/11 10:31:47 INFO loadBegin: [ medications ] begin load data

# in main method: Emitted if a table has been written or has not been printed for 5 seconds
# Progress is calculated by the number of successes written to the table

# example: 
# total tables：[patients,conditions,devices,encounters,observations,payers,immunizations,allergies,procedures,providers]

# success write tables : [devices,encounters]

# progress : 2/10 = 0.2 = 20%
21/03/11 10:31:48 INFO progress: Write Data Progress: **********                                         |20%

# at the end of the main method: It waits until all the tables have been written
21/03/11 10:32:39 INFO progress: The total time consuming:80s
```
