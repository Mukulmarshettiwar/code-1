













Pasted text(1).txt
Document
You are  a senior data engineer and you are verry good at reading code, can you tell step by step from verry basic how you read code and understand code.


Yes. This is one of the most important skills for a Senior Data Engineer.

Most beginners try to read code line by line.
Senior engineers do the opposite:

First understand the big picture

Then understand the data flow

Then understand the logic

Then understand the implementation details

I’ll explain exactly how experienced engineers read and understand code using your Databricks ETL notebook as a real example. 


How Senior Engineers Read Code
Think like this:

“What problem is this code solving?”

NOT:

“What does this line do?”

That mindset changes everything.

Step 1 — Identify the Type of Code
First ask:

What kind of program is this?
Your code is:

PySpark

Databricks notebook

ETL pipeline

Bronze layer ingestion framework

Delta Lake upsert pipeline

Immediately this tells me:

Data is moving from source → bronze

There will be:

reading

transformations

writing

metadata updates

parallel execution

retry handling

Senior engineers first classify the system.

Step 2 — Find the Entry Point
Every program starts somewhere.

In Python:

if __name__ == "__main__":
This is the first thing I search for.

In your code:

if __name__ == "__main__":
This means:

“Execution starts here.”

Now I read ONLY this section first.

Step 3 — Read Main Flow First
Now I ignore internal functions.

I only read the flow.

Your flow:

widgets_conf = WidgetConfigBronze()

metadata_config_reader = MetadataConfigReader(JobConfigRawBronze)

job_conf_list = metadata_config_reader.read_metadata_config(...)

config_objects = [...]

job_objects = [EtlJobBronze(...)]

with ThreadPoolExecutor(max_workers=max_workers) as executor:
    delta_queries_params = [
        query_params
        for query_params in executor.map(lambda job: job.execute(), job_objects)
    ]

EtlJobBronze.execute_delta_queries(...)
Now I can already understand the architecture.

Senior Engineer Mental Summary
Without reading details, I now know:

This notebook does:
Read widget configs

Read metadata table

Create ETL jobs for tables

Run jobs in parallel

Process raw data to bronze

Update metadata logs

This is how seniors read code fast.

Step 4 — Find Core Business Logic
Now ask:

“Where is the REAL processing happening?”

Usually methods named:

execute

process

run

transform

ingest

In your code:

def execute(self)
This is the main business logic.

Now read ONLY this method.

Step 5 — Convert Code Into English
This is the most powerful skill.

Your execute() method:

if self.config.is_active:
English:

Process only active tables.

raw_snapshot_date_formatted, raw_snapshot_date = self.get_latest_snapshot_date()
English:

Find latest unprocessed raw snapshot date.

raw_snapshot_df = Reader().read_parquet(raw_snapshot_path)
English:

Read raw parquet data.

self.upsert_bronze_table(...)
English:

Merge data into bronze Delta table.

update_query_params = self.update_proc_job_metadata(raw_snapshot_date)
English:

Prepare metadata update information.

IMPORTANT RULE
A senior engineer NEVER memorizes syntax first.

They continuously translate:

CODE → BUSINESS MEANING
That is the secret.

Step 6 — Trace Data Flow
Now ask:

Where does data come from?
In your code:

Reader().read_parquet(raw_snapshot_path)
Source:

parquet files

raw layer

Where does data go?
writer.upsert_regular_delta_table(...)
Destination:

bronze delta tables

What else changes?
Metadata table:

jobs_log_raw_bronze
Now full data flow becomes:

Raw Parquet
    ↓
Read into Spark DF
    ↓
Partition logic
    ↓
Upsert into Bronze Delta
    ↓
Update Metadata Log
Now the entire system is understood.

Step 7 — Understand Class Responsibilities
Now identify responsibilities.

WidgetConfigBronze
Purpose:

Store notebook/widget configuration.

EtlJobBronze
Purpose:

Process ONE table from raw → bronze.

This is important.

One object = one table processing job.

Reader
Purpose:

Read files.

Writer
Purpose:

Write/upsert Delta tables.

MetadataConfigReader
Purpose:

Read ETL metadata configuration.

Senior engineers always map:

Class	Responsibility
Reader	Reading
Writer	Writing
EtlJobBronze	Processing
MetadataConfigReader	Config loading
This reduces confusion massively.

Step 8 — Ignore Complexity Initially
Beginners get stuck here:

ThreadPoolExecutor
ConcurrentAppendException
xxhash64
CASE WHEN update query
Senior engineers skip it initially.

Why?

Because these are implementation optimizations.

First understand:

WHAT

WHY

Then:

HOW

Step 9 — Understand Transformations
Now inspect transformation logic.

Example:

source_df = source_df.withColumn(
    self.partition_column,
Question:

Why partitioning?

Then:

xxhash64(col(business_key_col))
Meaning:

Distribute records evenly across partitions.

This improves:

parallelism

write performance

scalability

Now you understand engineering intent.

Step 10 — Identify Error Handling
Senior engineers always check:

retries

exceptions

logging

In your code:

except ConcurrentAppendException:
Meaning:

Multiple jobs may update Delta table simultaneously.

Then:

time.sleep(delay)
Meaning:

Retry with exponential backoff.

Now we know:

pipeline is designed for concurrency

production-grade handling exists

Step 11 — Understand Parallelism
This section:

ThreadPoolExecutor(max_workers=max_workers)
Meaning:

Multiple tables processed simultaneously.

Now system scalability becomes clear.

Step 12 — Understand Metadata Strategy
Very important in ETL systems.

This table:

jobs_log_raw_bronze
tracks:

processed timestamps

inserted rows

updated rows

deleted rows

This enables:

auditing

restartability

incremental loads

monitoring

Now you understand enterprise ETL architecture.

Step 13 — Draw Architecture Mentally
Senior engineers ALWAYS visualize.

Your pipeline architecture:

Metadata Table
      ↓
Read Active Configurations
      ↓
Create ETL Jobs
      ↓
Parallel Processing
      ↓
Read Raw Parquet
      ↓
Transform / Partition
      ↓
Upsert into Bronze Delta
      ↓
Update Audit Metadata
If you can explain this verbally,
you understand the code.

Step 14 — Read Utility Functions Last
Beginners read imports/utilities first.

Wrong approach.

Utilities should be LAST.

Example:

get_raw_external_location_url()
Only after understanding pipeline do we inspect helper functions.

Step 15 — Ask These Questions
Whenever reading ANY codebase:

Architecture Questions
What is this system?

What problem does it solve?

Batch or streaming?

ETL or API?

Parallel or sequential?

Data Questions
Source?

Destination?

Transformation?

Partitioning?

Incremental or full load?

Reliability Questions
Retry handling?

Logging?

Audit?

Metadata?

Failure recovery?

The REAL Secret of Senior Engineers
Senior engineers do NOT read more code.

They:

filter noise

identify patterns

map architecture quickly

recognize standard designs

Your notebook follows a very common enterprise ETL framework pattern.

Once you’ve seen 20–30 pipelines,
you can understand new ones very fast.

How YOU Should Practice
Best method:

Phase 1 — Read High Level
Spend 5 minutes only on:

main()

execute()

architecture

Phase 2 — Explain in English
Force yourself to explain:

“This pipeline reads raw parquet and upserts bronze delta tables using metadata-driven parallel processing.”

If you cannot explain simply,
you don’t yet understand it.

Phase 3 — Trace One Record
Follow:

where one row comes from

how it transforms

where it goes

This is extremely effective.

Phase 4 — Read Utilities
Now inspect:

writer methods

reader methods

helper functions

Phase 5 — Debug Mentally
Ask:

what happens if data is empty?

duplicate keys?

concurrent writes?

schema changes?

This develops senior-level thinking.

Biggest Mistake Beginners Make
They try to understand EVERYTHING at once.

Never do that.

Read code in layers:

Architecture
    ↓
Main Flow
    ↓
Business Logic
    ↓
Transformations
    ↓
Optimizations
    ↓
Utilities
That is how experienced engineers read large production systems efficiently.

Your notebook is actually a very good real-world ETL framework example. 



give list of topics and functions used in this and create a tutorial to understand that topic

Topics and Functions Used in Your ETL Notebook
Your notebook is a production-grade Databricks ETL framework. 


To fully understand it, you should learn topics in the correct order.

Complete Learning Roadmap
I’ll divide this into:

Python Basics

Object-Oriented Programming

PySpark Basics

Delta Lake Concepts

ETL Architecture

Production Engineering Concepts

Advanced Concepts

PART 1 — Python Basics
These are foundational.

1. Imports
Code:

from pyspark.sql import DataFrame
from datetime import datetime
import time, random
What You Learn
Importing modules

Using libraries

Python package structure

Tutorial
Example
from datetime import datetime

current_time = datetime.now()

print(current_time)
Why Used in Your Notebook
To:

handle timestamps

retries

delays

Spark classes

2. Variables
Code:

self.partition_count = 5
Tutorial
Variables store values.

name = "Mukul"
salary = 100000
3. Functions
Code:

def execute(self):
Tutorial
Functions group reusable logic.

def add(a, b):
    return a + b

print(add(2,3))
4. Conditional Statements
Code:

if self.config.is_active:
Tutorial
age = 18

if age >= 18:
    print("Adult")
else:
    print("Minor")
5. Loops
Code:

for attempt in range(max_retries):
Tutorial
for i in range(5):
    print(i)
Used for:

retries

iterations

processing collections

6. List Comprehension
Code:

config_objects = [
    job_conf
    for job_conf in job_conf_list
]
Tutorial
Traditional:

numbers = []

for i in range(5):
    numbers.append(i)
Pythonic:

numbers = [i for i in range(5)]
PART 2 — Object-Oriented Programming (VERY IMPORTANT)
Your notebook is heavily OOP-based.

7. Classes
Code:

class EtlJobBronze(DbNameFormatter):
Tutorial
Class = blueprint.

class Employee:
    pass
8. Constructor (init)
Code:

def __init__(self, config, widgets_config, logger):
Tutorial
Runs automatically when object created.

class Employee:

    def __init__(self, name):
        self.name = name

emp = Employee("Mukul")
9. self Keyword
Code:

self.logger = logger
Tutorial
self refers to current object.

10. Inheritance
Code:

class EtlJobBronze(DbNameFormatter):
Tutorial
Child class inherits parent features.

class Animal:
    pass

class Dog(Animal):
    pass
11. Static Methods
Code:

@staticmethod
Tutorial
Methods not dependent on object state.

class Math:

    @staticmethod
    def add(a,b):
        return a+b
PART 3 — PySpark Basics
Core Data Engineering knowledge.

12. DataFrames
Code:

from pyspark.sql import DataFrame
Tutorial
DataFrame = distributed table.

df.show()
df.select("name")
13. Reading Parquet Files
Code:

Reader().read_parquet(raw_snapshot_path)
Tutorial
df = spark.read.parquet("/path")
Parquet:

columnar format

compressed

fast

14. Spark Transformations
Code:

withColumn()
Tutorial
df = df.withColumn("age_plus_1", col("age") + 1)
Adds/modifies columns.

15. Spark Functions
Code:

col()
when()
xxhash64()
Tutorial
col()
Reference columns.

col("salary")
when()
Conditional logic.

when(col("age") > 18, "Adult")
Equivalent to SQL CASE WHEN.

xxhash64()
Hashing function.

Used for:

partitioning

distribution

16. Partitioning
Code:

self.partition_column = 'partition'
Tutorial
Partitioning improves:

performance

parallelism

scalability

Example
df.repartition(5)
PART 4 — Delta Lake
Critical for Databricks.

17. Delta Tables
Code:

upsert_regular_delta_table()
Tutorial
Delta Lake provides:

ACID transactions

schema enforcement

time travel

merge/upsert

18. Upsert / Merge
Most important ETL concept.

Tutorial
Update existing rows + insert new rows.

SQL example:

MERGE INTO target t
USING source s
ON t.id = s.id
WHEN MATCHED THEN UPDATE
WHEN NOT MATCHED THEN INSERT
19. ConcurrentAppendException
Code:

except ConcurrentAppendException:
Tutorial
Occurs when:

multiple jobs write same table simultaneously

Handled using retries.

PART 5 — ETL Architecture
Production concepts.

20. Bronze Layer
Code references:

bronze_catalog
Tutorial
Medallion architecture:

Raw → Bronze → Silver → Gold
Bronze:

raw ingestion

minimal transformations

21. Metadata-Driven Pipelines
Code:

read_metadata_config()
Tutorial
Pipeline behavior controlled by metadata table instead of hardcoding.

Benefits:

scalable

reusable

configurable

22. Audit Metrics
Code:

inserted_rows
updated_rows
deleted_rows
Tutorial
Tracks:

monitoring

debugging

reconciliation

23. Incremental Load vs Full Load
Code:

LoadType.FULL
LoadType.INCREMENTAL
Tutorial
Full Load
Reload everything.

Incremental Load
Load only changed records.

Most enterprise pipelines use incremental.

PART 6 — Production Engineering
This makes code “senior-level”.

24. Logging
Code:

logger.info()
Tutorial
Logs help:

debugging

monitoring

observability

25. Retry Logic
Code:

for attempt in range(max_retries):
Tutorial
Retries recover transient failures.

26. Exponential Backoff
Code:

delay = random.uniform(base_delay, ...)
Tutorial
Wait time increases gradually.

Avoids:

system overload

retry storms

27. Parallel Processing
Code:

ThreadPoolExecutor
Tutorial
Run multiple tasks simultaneously.

Useful for:

multiple table ingestion

scalability

PART 7 — Advanced Concepts
28. Dynamic SQL
Code:

query = f"""
SELECT ...
"""
Tutorial
Generate SQL dynamically.

29. CASE WHEN SQL Updates
Code:

CASE
WHEN ...
THEN ...
END
Tutorial
Conditional SQL updates.

30. Widgets / Runtime Parameters
Code:

WidgetsConfig
Tutorial
Databricks widgets allow:

parameterized notebook execution

Example:

environment

database

process type

Recommended Learning Order
This is VERY important.

LEVEL 1 — Python Basics
Learn:

variables

functions

loops

conditions

classes

LEVEL 2 — SQL
Learn:

joins

group by

merge

case when

LEVEL 3 — PySpark
Learn:

DataFrames

transformations

actions

partitioning

LEVEL 4 — Delta Lake
Learn:

merge

upsert

ACID

schema evolution

LEVEL 5 — ETL Design
Learn:

medallion architecture

metadata-driven frameworks

incremental loading

LEVEL 6 — Production Engineering
Learn:

logging

retries

concurrency

orchestration

Best Tutorial Plan For YOU
Since you want senior-level understanding:

Week 1
Python OOP

Topics:

class

object

self

inheritance

Week 2
PySpark Basics

Topics:

DataFrame

select

filter

withColumn

Week 3
Advanced PySpark

Topics:

joins

partitioning

optimization

Week 4
Delta Lake

Topics:

merge

incremental loading

CDC

Week 5
ETL Architecture

Topics:

bronze/silver/gold

metadata-driven frameworks

Week 6
Production Engineering

Topics:

retries

logging

parallelism

orchestration

Most Important Topics in YOUR Notebook
Focus heavily on these:

Priority	Topic
HIGH	OOP
HIGH	PySpark DataFrames
HIGH	Delta Merge
HIGH	Incremental Loading
HIGH	Metadata-Driven ETL
HIGH	Parallel Processing
MEDIUM	Retry Logic
MEDIUM	Dynamic SQL
MEDIUM	Partitioning
Final Advice
Do NOT try to memorize the notebook.

Instead:

Learn the concepts behind:

why partitioning exists

why retries exist

why metadata tables exist

why parallel execution exists

Once concepts become clear,
you can understand almost any enterprise ETL pipeline. 



how you read this block widgets_conf = WidgetConfigBronze()

metadata_config_reader = MetadataConfigReader(JobConfigRawBronze)

job_conf_list = metadata_config_reader.read_metadata_config(...)

config_objects = [...]

job_objects = [EtlJobBronze(...)]

with ThreadPoolExecutor(max_workers=max_workers) as executor:
    delta_queries_params = [
        query_params
        for query_params in executor.map(lambda job: job.execute(), job_objects)
    ]

EtlJobBronze.execute_delta_queries(...)

This is exactly the type of thinking that turns someone into a strong Data Engineer.

I’ll show you how a senior engineer reads this block mentally.

The Code Block
widgets_conf = WidgetConfigBronze()

metadata_config_reader = MetadataConfigReader(JobConfigRawBronze)

job_conf_list = metadata_config_reader.read_metadata_config(...)

config_objects = [...]

job_objects = [EtlJobBronze(...)]

with ThreadPoolExecutor(max_workers=max_workers) as executor:
    delta_queries_params = [
        query_params
        for query_params in executor.map(lambda job: job.execute(), job_objects)
    ]

EtlJobBronze.execute_delta_queries(...)
STEP 1 — First Ignore Syntax
Beginners do this:

What is lambda?
What is executor?
What is list comprehension?
Senior engineers do NOT start there.

First question:

“What is the overall workflow?”
STEP 2 — Read Like a Story
I convert code into English.

Line 1
widgets_conf = WidgetConfigBronze()
Senior engineer mental translation:

Load runtime configuration/settings.
Now I ask:

What configuration?

Environment?

Database?

Parameters?

I don’t inspect internals yet.

Line 2
metadata_config_reader = MetadataConfigReader(JobConfigRawBronze)
Mental translation:

Create an object that can read ETL metadata configuration.
Now pattern recognition starts.

As a senior engineer, I immediately think:

This is metadata-driven ETL.
Why?

Because:

“ConfigReader”

“JobConfig”

“Metadata”

are common ETL framework naming patterns.

Line 3
job_conf_list = metadata_config_reader.read_metadata_config(...)
Mental translation:

Read all table/job configurations from metadata table.
Now I visualize:

Metadata Table
--------------
table_name
load_type
schema
is_active
business_keys
Even without seeing the table.

This is experience-based pattern recognition.

Line 4
config_objects = [...]
Senior engineer question:

Why filtering?
Then inspect logic:

if process_type in set(job_conf.process_types)
Mental translation:

Select only configurations relevant for this run.
Example:

Process only:
- bronze jobs
- active tables
- selected database
Line 5
job_objects = [EtlJobBronze(...)]
Mental translation:

Create ETL processor object for each table.
Now architecture becomes VERY clear.

I mentally see:

One object = one table ingestion job
Example:

Customer table → one EtlJobBronze object
Orders table → one EtlJobBronze object
Product table → one EtlJobBronze object
This is huge understanding.

STEP 3 — Identify Parallel Processing
Now this block:

with ThreadPoolExecutor(max_workers=max_workers)
I instantly recognize:

Parallel execution.
This means:

Multiple tables processed simultaneously.
Now I ask:

Why parallelism?
Answer:

faster execution

scalable ingestion

enterprise optimization

STEP 4 — Read Executor.map()
Now:

executor.map(lambda job: job.execute(), job_objects)
Beginners panic here.

Senior engineers simplify.

First Ignore lambda
Focus on:

job.execute()
Meaning:

Run ETL process for each table object.
Now Understand executor.map()
Equivalent simplified version:

for job in job_objects:
    job.execute()
BUT:

Run in parallel instead of sequentially.
STEP 5 — Understand Returned Values
query_params
Question:

What is execute() returning?
From your notebook:

return update_query_params
Meaning:

Each ETL job returns metadata update information.
Example:

inserted_rows
updated_rows
processed_timestamp
STEP 6 — Understand Final Step
EtlJobBronze.execute_delta_queries(...)
Mental translation:

Update metadata/audit table after all jobs complete.
Now the entire workflow is clear.

FINAL MENTAL MODEL
This is what a senior engineer sees:

1. Load runtime configs
        ↓
2. Read metadata configurations
        ↓
3. Filter relevant jobs
        ↓
4. Create ETL job objects
        ↓
5. Execute all jobs in parallel
        ↓
6. Collect processing metrics
        ↓
7. Update audit metadata table
This is how seniors read systems FAST.

Important Skill — Chunking
Senior engineers never read:

line by line
They read:

logical blocks
This entire code is ONE block:

“Orchestration Layer”
Meaning:

This code coordinates ETL jobs.
Not:

transformation logic

merge logic

partitioning logic

Only orchestration.

That categorization is critical.

How You Should Practice
Take every code block and ask:

Question	Example Answer
What is this block doing?	Orchestrating ETL
Is it orchestration or transformation?	Orchestration
Sequential or parallel?	Parallel
Metadata-driven?	Yes
What enters?	Job configs
What exits?	Audit metrics
Another Powerful Trick
Convert code into diagrams.

This code becomes:

Metadata Config
       ↓
Create ETL Jobs
       ↓
Parallel Execution
       ↓
Collect Metrics
       ↓
Update Metadata Table
If you can draw the flow,
you understand the code.

Real Senior Engineer Thought Process
When I read this code, my brain instantly labels:

Pattern	Recognition
WidgetConfig	Runtime parameterization
MetadataReader	Metadata-driven ETL
Job Objects	OOP ETL design
ThreadPoolExecutor	Parallelism
execute()	Main ETL logic
execute_delta_queries()	Audit/metadata update
This happens because experienced engineers recognize patterns repeatedly.

Biggest Mindset Shift
Do NOT try to understand:

syntax first
Understand:

architecture first
Because syntax is temporary.

Architecture patterns repeat across:

Databricks

Airflow

Spark

Kafka

Snowflake

Azure Data Factory

Fabric

That’s how senior engineers understand unfamiliar codebases quickly.


Databricks notebook source
from pyspark.sql import DataFrame
from pyspark.sql.functions import col, when, xxhash64
from delta.exceptions import ConcurrentAppendException
from datetime import datetime
import time, random
from concurrent.futures import ThreadPoolExecutor
from ingestion_framework.configuration import JobConfigRawBronze, LoadType, WidgetsConfig, DbNameFormatter
from ingestion_framework.reader import MetadataConfigReader, Reader
from ingestion_framework.writer import Writer
from ingestion_framework.logger import Log4jLoggerProvider
from ingestion_framework.common_functions import get_notebook_path, get_raw_external_location_url

spark.conf.set("spark.sql.shuffle.partitions", "100")

class WidgetConfigBronze(WidgetsConfig):
widgets = {
**WidgetsConfig.widgets,
"METADATA_SOURCE_TABLE": "source_object",
"METADATA_JOBS_LOG_TABLE": "jobs_log_raw_bronze",
"DB_NAME": "",
"INITIAL_LOAD": "",
"PROCESS_TYPE": "",
"MAX_WORKERS": "4"
}

class EtlJobBronze(DbNameFormatter):

def __init__(self, config: JobConfigRawBronze, widgets_config: WidgetConfigBronze, logger):
    self.logger = logger
    self.config = config
    self.widgets_config = widgets_config
    self.load_datetime = datetime.now()
    self.audit_metrics = {
        "inserted_rows": 0,
        "updated_rows": 0,
        "deleted_rows": 0
    }
    self.partition_column = 'partition'
    self.partition_count = 5
    self.db_name_shortened = self.config.database_name.lower().replace(self.widgets_config.env, '')
    self.bronze_catalog = f'{self.widgets_config.env}_{self.widgets_config.bronze_layer}_{self.db_name_shortened}'
    self.metadata_catalog = f'{self.widgets_config.env}_{self.widgets_config.metadata_layer}'

def execute(self) -> bool | dict:
    # ETL process here

    if self.config.is_active:
        self.logger.info(f'Processing table: {self.config.database_name.lower()}.{self.config.schema_name}.{self.config.table_name.lower()}')
        raw_snapshot_date_formatted, raw_snapshot_date = self.get_latest_snapshot_date()
        if raw_snapshot_date_formatted is not None:
            external_location_url = get_raw_external_location_url(spark, self.widgets_config.env)
            raw_snapshot_path = f'{external_location_url}{self.config.data_source_name}/{self.config.schema_name}/{self.config.table_name.lower()}/{self.database_name}/{raw_snapshot_date_formatted}'

            raw_snapshot_df = Reader().read_parquet(raw_snapshot_path)
 
            source_df_alias = f'source_{self.database_name}_{self.config.table_name.lower()}'
            target_table_alias = f'target_{self.database_name}_{self.config.table_name.lower()}'
            self.upsert_bronze_table(raw_snapshot_df, source_df_alias, target_table_alias)
        else:
            self.logger.warn(f'No unprocessed raw data snapshot was found for the table: {self.config.database_name.lower()}.{self.config.schema_name}.{self.config.table_name.lower()}')

        update_query_params = self.update_proc_job_metadata(raw_snapshot_date)
        return update_query_params

    return False

def get_latest_snapshot_date(self, date_format: str = "%Y%m%d%H%M%S") -> DataFrame:
    self.logger.info(f'Searching delta for table: {self.config.table_name.lower()}, run_id: {self.widgets_config.job_id}')

    query = f"""
        select max(processed_raw_ts) as max_processed_raw_ts 
        from {self.metadata_catalog}.{self.widgets_config.metadata_schema}.{self.widgets_config.metadata_jobs_log_table}
        where 
        (
            database_name = '{self.config.database_name}'
            and data_source_name = '{self.config.data_source_name}'
            and schema_name = '{self.config.schema_name}'
            and table_name = '{self.config.table_name.lower()}'
            and job_log_id = {self.widgets_config.job_id}
        )
        and processed_raw_rows > 0
    """
    snapshot_latest_date = spark.sql(query).head().max_processed_raw_ts
    snapshot_latest_date_formatted = snapshot_latest_date.strftime(date_format) if snapshot_latest_date else None
    return snapshot_latest_date_formatted, snapshot_latest_date

def upsert_bronze_table(
        self, source_df: DataFrame,
        source_df_alias: str = "source", target_table_alias: str = "target",
        max_retries: int = 5, max_delay: int = 32, base_delay: int = 1
    )-> bool:
    business_key_col = self.config.business_keys_col_list[0]
    table_name = self.config.table_name.lower()

    source_df = source_df.withColumn(
        self.partition_column,
        when((source_df[business_key_col].cast('int').isNull()), (xxhash64(
            col(business_key_col)) % self.partition_count).cast('bigint')
        ).otherwise((col(business_key_col) % self.partition_count).cast('bigint'))
    )

    if self.config.load_mode == LoadType.FULL.value or eval(self.widgets_config.initial_load):
        overwrite_table = True
    elif self.config.load_mode == LoadType.INCREMENTAL.value:
        overwrite_table = False
    else:
        return False

    self.logger.info(f"Performing upsert for table {self.bronze_catalog}.{self.config.schema_name}.{table_name}.")

    audit_metrics = {}
    success = False
    for attempt in range(max_retries):
        try:
            writer = Writer(self.config)
            audit_metrics = writer.upsert_regular_delta_table(None,
                                                                   source_df,
                                                                   self.partition_column,
                                                                   source_df_alias,
                                                                   target_table_alias,
                                                                   table_catalog = self.bronze_catalog,
                                                                   table_schema = self.config.schema_name,
                                                                   table_name = table_name,
                                                                   overwrite_table=overwrite_table)
            success = True
            break
        except ConcurrentAppendException:
            self.logger.warn(f"ConcurrentAppendException encountered when upserting table {table_name}. Retrying attempt {attempt + 1} of {max_retries}...")
            delay = random.uniform(base_delay, min(max_delay, base_delay * 2 ** attempt))
            time.sleep(delay)
    if not success:
        raise ConcurrentAppendException(f"Failed to execute upsert for {table_name} due to concurrent updates")
        
    self.audit_metrics["inserted_rows"] = audit_metrics.get("inserted_rows", 0)
    self.audit_metrics["updated_rows"] = audit_metrics.get("updated_rows", 0)
    self.audit_metrics["deleted_rows"] = audit_metrics.get("deleted_rows", 0)

    return True

def update_proc_job_metadata(self, raw_snapshot_date: str) -> dict:
    update_query_params = {
        'data_source_name': self.config.data_source_name,
        'database_name': self.config.database_name,
        'schema_name': self.config.schema_name,
        'table_name': self.config.table_name.lower(),
        'inserted_bronze_rows': self.audit_metrics.get('inserted_rows'),
        'updated_bronze_rows': self.audit_metrics.get('updated_rows'),
        'deleted_bronze_rows': self.audit_metrics.get('deleted_rows'),
        'processed_bronze_ts': self.load_datetime,
        'processed_raw_ts': raw_snapshot_date
    }

    return update_query_params

@staticmethod
def execute_delta_queries(widgets_config: WidgetConfigBronze, delta_queries_params: list) -> None:
    if delta_queries_params:
        cols_to_update = ['inserted_bronze_rows', 'updated_bronze_rows',
                          'deleted_bronze_rows', 'processed_bronze_ts']
        cases = ", ".join(
            f"""
            {col} = CASE
                {" ".join(
                    f'''
                    WHEN data_source_name = '{params['data_source_name']}'
                    AND database_name = '{params['database_name']}'
                    AND schema_name = '{params['schema_name']}'
                    AND table_name = '{params['table_name']}'
                    AND processed_raw_ts = '{params['processed_raw_ts']}'
                    THEN '{params[col]}'
                    '''
                    for params in delta_queries_params
                    )
                }
                ELSE {col}
            END       
            """
            for col in cols_to_update
        )
        where_conditions = " OR ".join(
            f"""
            (data_source_name = '{params['data_source_name']}'
            AND database_name = '{params['database_name']}'
            AND schema_name = '{params['schema_name']}'
            AND table_name = '{params['table_name']}'
            AND processed_raw_ts = '{params['processed_raw_ts']}')
            """
            for params in delta_queries_params
        )
        update_query = f"""
            UPDATE {widgets_config.env}_{widgets_config.metadata_layer}.{widgets_config.metadata_schema}.{widgets_config.metadata_jobs_log_table}
            SET {cases}
            WHERE {where_conditions}
        """

        spark.sql(update_query)
if name == "main":
logger = Log4jLoggerProvider().get_logger(spark, log_details=get_notebook_path(dbutils))
widgets_conf = WidgetConfigBronze()
metadata_config_reader = MetadataConfigReader(JobConfigRawBronze)

logger.info('Reading metadata configuration')

job_conf_list = metadata_config_reader.read_metadata_config(catalog=f'{widgets_conf.env}_{widgets_conf.metadata_layer}',
                                                            schema=widgets_conf.metadata_schema,
                                                            table=widgets_conf.metadata_source_table)

process_type = widgets_conf.process_type
db_name = widgets_conf.db_name

logger.info(f'Filtering jobs for process type: {process_type} and database: {db_name}')

config_objects = [
    job_conf
    for job_conf in job_conf_list
    if (process_type in set(job_conf.process_types)
        and db_name == job_conf.database_name)
]

job_objects = [EtlJobBronze(job_conf, widgets_conf, logger) for job_conf in config_objects]

max_workers = int(widgets_conf.max_workers) if widgets_conf.max_workers.isdigit() else None

logger.info(f'Executing ETL jobs with max workers: {max_workers}')

with ThreadPoolExecutor(max_workers=max_workers) as executor:
    delta_queries_params = [
        query_params
        for query_params in executor.map(lambda job: job.execute(), job_objects)
        if query_params
    ]

logger.info('Updating metadata jobs log table with processed bronze metrics')

EtlJobBronze.execute_delta_queries(widgets_conf, delta_queries_params)

logger.info('ETL process completed successfully')

Close
