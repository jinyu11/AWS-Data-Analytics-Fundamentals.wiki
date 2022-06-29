# Volume - data storage

There are three broad classifications of data source types:

   - **Structured data** is organized and stored in the form of values that are grouped into rows and columns of a table.
   - **Semistructured data** is often stored in a series of key-value pairs that are grouped into elements within a file.
   - **Unstructured data** is not structured in a consistent way. Some data may have structure similar to semi-structured data but others may only contain metadata.

Modern data management platforms must capture data from diverse sources at speed and scale. Data needs to be pulled together in manageable, central repositories—breaking down traditional silos. The benefits of collection and analysis of all business data must outweigh the costs.

## Topic 1: Introduction to Amazon S3

Amazon S3 = Amazon Simple Storage Service = storage platform; This service is an object store, which means you can store just about any kind of discrete object in it. An object is how Amazon S3 refers to files.

The benefits of Amazon S3 include the following:
    - Store anything
    - Secure object storage
    - Natively online, HTTP access
    - Unlimited scalability 
    - 99.999999999% durability

### Amazon S3 concepts:

Amazon S3 stores data as *objects* within *buckets*.

An **object** is composed of a file and any metadata that describes that file. To store an object in Amazon S3, you upload the file you want to store into a bucket. When you upload a file, you can set permissions on the object and add any metadata.

**Buckets** are logical containers for objects. You can have one or more buckets in your account and can control access for each bucket individually. You control who can create, delete, and list objects in the bucket. You can also view access logs for the bucket and its objects and choose the geographical region where Amazon S3 will store the bucket and its contents.

### Accessing your content

Once objects have been stored in an Amazon S3 bucket, they are given an *object key*. Use this, along with the bucket name, to access the object.

An **object key** is the unique identifier for an object in a bucket. Because the combination of a bucket, key, and version ID uniquely identifies each object, you can think of Amazon S3 as a basic data map between "bucket + key + version" and the object itself. Every object in Amazon S3 can be uniquely addressed through the combination of the web service endpoint, bucket name, key, and (optionally) version.

### Data analysis solutions on Amazon S3 

**Decoupling of storage from compute and data processing**
- With Amazon S3, you can cost-effectively store all data types in their native formats. You can then launch as many or as few virtual servers needed using Amazon Elastic Compute Cloud (Amazon EC2) and use AWS analytics tools to process your data. You can optimize your EC2 instances to provide the correct ratios of CPU, memory, and bandwidth for best performance.
- Decoupling your processing and storage provides a significant number of benefits, including the ability to process and analyze the same data with a variety of tools. ```

**Centralized data architecture**
- Amazon S3 makes it easy to build a multi-tenant environment, where many users can bring their own data analytics tools to a common set of data. This improves both cost and data governance over traditional solutions, which require multiple copies of data to be distributed across multiple processing platforms.

- Although this may require an additional step to load your data into the right tool, using Amazon S3 as your central data store provides even more benefits over traditional storage options.

**Integration with clusterless and serverless AWS services** 
- Combine Amazon S3 with other AWS services to query and process data. Amazon S3 also integrates with AWS Lambda serverless computing to run code without provisioning or managing servers. Amazon Athena can query Amazon S3 directly using the Structured Query Language (SQL), without the need for data to be ingested into a relational database.

- With all of these capabilities, you only pay for the actual amounts of data you process or the compute time you consume.

**Standardized Application Programming Interfaces (APIs)** 
- Representational State Transfer (REST) APIs are programming interfaces commonly used to interact with files in Amazon S3. Amazon S3's RESTful APIs are simple, easy to use, and supported by most major third-party independent software vendors (ISVs), including Apache Hadoop and other leading analytics tool vendors. This allows customers to bring the tools they are most comfortable with and knowledgeable about to help them perform analytics on data in Amazon S3.

## Topic 2: Introduction to data lakes

Business challenge

A **data lake** is a *centralized repository* that allows you to store *structured*, *semistructured*, and *unstructured* data at any scale.

On-Premises Data Movement

> Data lakes allow you to import any amount of data. Data is collected from multiple sources and moved into the data lake in its original format.

> This process allows you to scale to data of any size, while saving time from defining data structures, schemas, and transformations.

Real-time Data Movement

> Data lakes allow you to import any amount of data that can come in real time. Data can be collected form multiple stream data sources and moved into the data lake in its original format

Machine Learning

> Data lakes enable organizations to generate different types of insights including reporting on historical data and implementing machine learning where models are built to forecast lifely outcomes and suggest a range of prescribed actions to achieve the optimal result.

Analytics

> This includes open source frameworks such as Apache Hadoop, Presto, and Apache Spark and commercial offerings from data warehouse and business intelligence vendors.

> Data lakes allow you to run analytics without the need to move your data to a separate analytics system.

Storage and protection

> Data lakes allow you to store relational data from places such as operational databases and line-of-business applications and non-relational data from places such as mobile apps, Internet of Things(IoT) devices, and social media.

> Data lakes also give you the ability to understand what data is in the lake through crawling, cataloging, and indexing of data.

> Finally, data must be secured to ensure your data assets are protected.

## Benefits of data lakes:

**Single source of truth** - Be careful not to let your data lake become a swamp. Enforce proper organization

**Store any type of data, regardless of structure** - Be careful to ensure that data within the data lake is relevant and does not go unused. Trains users on how to access the data, and set retention policies to ensure that data stays refreshed.

**Can be analyzed using artificial intelligence (AI) and machine learning** - Be careful to learn how to use data in new ways. Don't limit analytics to typical data warehouse-style analytics, AI and machine learning offer significant insights.

## Benefits of a data lake on AWS

   - Are a cost-effective data storage solution. You can durably store a nearly unlimited amount of data using Amazon S3.
   - Implement industry-leading security and compliance. AWS uses stringent data security, compliance, privacy, and protection mechanisms.
   - Allow you to take advantage of many different data collection and ingestion tools to ingest data into your data lake. These services include Amazon Kinesis for streaming data and AWS Snowball appliances for large volumes of on-premises data.
   - Help you to categorize and manage your data simply and efficiently. Use AWS Glue to understand the data within your data lake, prepare it, and load it reliably into data stores. Once AWS Glue catalogs your data, it is immediately searchable, can be queried, and is available for ETL processing.
   - Help you turn data into meaningful insights. Harness the power of purpose-built analytic services for a wide range of use cases, such as interactive analysis, data processing using Apache Spark and Apache Hadoop, data warehousing, real-time analytics, operational analytics, dashboards, and visualizations.



## Topic 3: Introduction to data storage methods