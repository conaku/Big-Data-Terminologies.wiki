## **Common Cross-Industry Use-Cases of Hadoop**
         -> Active Archive
         -> Ad Placements and Offers
         -> ETL EDW Offload
         -> Single View of Customer
         -> Recommendation Engine
         -> Customer Targeting and Acquisition
         -> Supply Chain Optimization
         -> New data for Product Management
         -> Vehicle Data
         -> Web Personalization and Experience

## **Use-Cases for Data-in-Motion**
          -> Physical Data Movement  
                 - Data movement within/between data centers , cloud , on-premise
          -> Continuous Data Ingest
                 - Ingest data from any data source 
          -> Streaming ETL
                 - Full data lineage across extract , transform and load
          -> Streaming Analytics
                 - Build Descriptive, prescriptive and predictive analytics
                 - Model scoring for streaming events
                 - Real time alerting
                 - Correlation, aggregation , application of rules in real-time

## **Data Workflow Engines : Moving the data around**

## SQOOP    
        -> Efficiently bulk transfer data between hadoop and structured data stores like Teradata, Netezza, Oracle, SQLServer, MySQL, Postgress
        -> It helps offload certain tasks like certain tasks like ETL Offload from EDW to Hadoop 

## FLUME
         -> Distributed, reliable and highly available service for collecting, aggregating and moving large amount of log data to hadoop
         -> Currently it is being superceded by Apache Nifi and this can go off eventually

## KAFKA
         -> fast , scalable , fault tolerant publish-subscribe messaging system      
         -> Used in place of JMS ( Java Messaging System ) and AMQP ( Advanced Message Queuing Protocol )
         -> Popular for higher throughput , reliability and replicability
         -> Used in conjunction with Storm , HBase and Spark
         -> Key features of Kafka are : Distributed , Partitioned , Replicated
         -> Key components of Kafka are :  Producer , Consumer , Broker
         -> Kafka uses Zookeeper to coordinate brokers with producers

## **Data Access Engines : Processing the data on hadoop**

## Hive
          -> Provides SQL on Hadoop : Querying and managing large datasets
          -> explore , structure and analyze the data using SQL syntax
          -> HCatalog provides global metadata management which can be used to expose hive tables to other applications
          -> ACID Merge : It allows to intermingle Inserts , Updates and Deletes
          -> Hive LLAP is MPP speed at Hadoop Scale
          -> Hive LLAP introduced the concept of "Hive LLAP SSD Cache" where-by if the worker nodes have SSDs that it can be used to extend DRAM Cache
          -> In order to use Hive LLAP , Go to Hive View in Ambari and setup the property "Interactive View = true"
          -> We can create a Materialized Views with Hive OLAP Queries and push it to Druid
          -> Hive and Druid integration gives us sub-second queries , merge real-time data and historical data
          -> Star Schema Benchmark

## Pig
           -> Scripting technologies for data operations
           -> Easy to build ETL (Extract , Transform , Load)
           -> Developed as part of Yahoo Research Project

## HBase
            -> NoSQL Columnar Database
            -> Random read/write access to data
            -> Designed on the concepts of Google's Bigtable

## Accumulo
            -> Low latency and large tables data store/retrieval system
            -> Provides cell level security
            -> Specialized for data access security policy implementation that are too complex to implement in HBase

## Phoenix
          -> Provides capability for both SQL on Hadoop and JDBC
          -> Full ACID compliance
          -> Provides NoSQL capabilities with HBase in backend
          -> Supports Spark , Hive , Pig , Flume , MapReduce
          -> Developed as part of Salesforce.com
## Druid
          -> Distributed real-time column oriented datastore
          -> Designed for real-time query
          -> Key Feature : Sub-millisecond OLAP Query Support , Multi-Dimension filtering , adhoc attribute grouping , extremely fast aggregation
          -> Key Feature : Real-time streaming data ingest
          -> Druid has UI called Superset that enables working with the database . This UI also provides dash boarding technology for data visualization

## Storm
          -> Distributed real-time Computation Framework for processing large volumes of data
          -> Preferred when sub-millisecond latency becomes critical
          -> Storm is also used by lot of IoT scenarios like telecos of the world 
          -> Apache Storm is a distributed computation system for processing continuous streams of real-time data
          -> Enterprises choose Storm for the following reasons :
                  -> It is Highly Scalable and Fast
                  -> It provides Fault Tolerance
                  -> It is Language Agnostic
          -> A Storm Topology consists of Spouts and Bolts
          -> A TUPLE is the fundamental data unit in Storm, consisting of an ordered list of values
          -> The Storm architecture consists of a Nimbus (master node daemon), Supervisors (slave node daemons) and Zookeeper for cluster coordination
 

## Solr
          -> Search engine that runs as a standalone service using Apache Lucene
          -> Apache Lucene is a java text library for full text indexing and search
          -> Has support for REST like HTTP/XML and JSON APIs
          -> Can be used in a multi-instance cloud mode (SolrCloud) and co-ordination between various instances is taken care by Zookeeper

## **Data Lifecycle and Governance : Governing the data on hadoop**

## Falcon
           -> Users can define , schedule and monitor data management policies 
           -> Leverage Apache Oozie to manage the application workflow
           -> It address enterprise challenges like : Data Replication , business continuity , data lineage tracing
           -> Capabilities have now been replaced by Data Life-Cycle Manager

## Atlas
           -> Provides centralized meta-data repository that enable access to meta data from other tools in or outside of hadoop ecosystem
           -> Provides capabilities like : 
                   ** Data Classification
                   ** Centralized Auditing
                   ** Centralized Lineage
                   ** Security and Policy Engine
           -> Atlas has integration with Ranger so that Atlas can provide features like data classification and Ranger can provide capabilities to create security policies ( like specified set of users can have access to specific classified data ) 

## **Data Security : Securing the data on hadoop**

## Key Security Features in Hadoop Ecosystem are 
           -> Apache Knox provided Gateway to guard/check identity
           -> Identity of users ( Guards ) can be integrated with LDAP Authentication and Active Directory
           -> Apache Ranger can provide mechanism to create Security Policies 
           -> Network Segmentation and Firewall can be implemented 
           -> Data stored on HDFS can be encrypted
           -> 5 Pillars of Hadoop Security are 
                 1. **Administration **: Centralized management and consistent security
                    Single administrative consoles to set policies across cluster with Apache Ranger
                 2. **Authentication **: Authenticate users and systems
                    Authentication for perimeter and cluster. Integrates with existing Active Directory and LDAP solutions with Kerberos and Knox
                 3. **Authorization **: Provision access to data
                    Consistent authorization controls across all hadoop ecosystem with Apache Ranger
                 4. **Audit **: Maintaining a record of data access
                    Record of data access events across all components that are consistent and accessible with Apache Ranger
                 5. **Data Protection **: Protect data at rest and in motion
                    Secure data at rest and data in motion with Ranger and KMS . PCI compliance requires that keys are stored in Hardware Security Modules (HSMs) rather than a software KMS .

## RANGER
           -> Centralized Security Framework to manage fine grained access control over hadoop data access components like Hive , HBase
           -> Provides means to manage policies to access files , folders , databases , tables , columns etc
           -> Policies can be setup for individual users/groups and enforced within hadoop
           -> Provides centralized dashboard for monitoring various logs of hadoop ecosystem . It uses Banana dashboard

## KNOX
           -> Provides perimeter security for Hadoop Cluster 
           -> Single Point of Entry for all REST interactions
           -> Hadoop security is simplified for users who access hadoop cluster for accessing data and executing jobs
           -> Integrates with existing enterprise SSO like LDAP or Active Directory

## **Data Operations : Managing operations of Hadoop Cluster**

## Ambari
           -> Open Source centralized management - provisioning , managing , monitoring , securing hadoop clusters

## Zookeeper
           -> Provides distributed configuration service , config synchronization service
           -> Provides naming registry for distributed systems
           -> distributed applications use Zookeeper to store and mediate updates to important configurations

## Zeppeline
           -> Web notebooks for interactive data analytics

## **Data In Motion**
           Data Flow Management 
             - Nifi : Ingest , Routing , Management , Delivery
                - Get data from the Edge
                - Simple transformation and data routing
                - Simple Event processing
             - Minify
                - Minify provides agents that are deployed on edge devices . Agents are available in C++ , Java 
           Stream Processing 
             - Streaming Analytics Manager : Design , Develop , Deploy and Manage Streaming Analytics App
                - Build streaming analytics without coding
                - Perform pattern matching
                - Build Prescriptive and Predictive Analytics
             - Storm 
             - Kafka
           Enterprise Services
                - Ambari based Cluster Management
                - Ranger based Cluster security
           Centralized Schema Registry

## **Big Data in Cloud**
           Key Drivers : 
              - Operator -> A platform that is easy to run and operate
                     -> Increased business agility -> Ease of use and prescription
                     -> Reduced Operational Efficiency -> Automated Ops , Scaling and Tuning
              - Data Analysts -> Fast accurate and reliable access of data
                     -> Ephemeral Workload with Cloud Storage
                     -> Consistent Security of systems and data
     
              - AWS Offering : Marketplace Offering     
                     -> Step #1 : HDP Cloud Controller
                     -> Step #2 : HDP Cluster Create
                     -> Step #3 : HDP Cluster Resize : Resize/Clone/Terminate

                     Cluster Types : Ephemeral Cluster
                       -> EDW-ETL : Hive Spark
                       -> BI : Druid
                       -> Data Science : Spark + Zepelline
                       -> EDW-Analytics : Hive + Zepelline
              - Microsoft Azure Offering :  HDInsights -> Hortonworks cluster on Microsoft Azure
                       -> Multi-User support through Azure Active Directory
                       -> Role based access control and auditing => through Apache Ranger Integration
                       -> Apache Kafka specially designed for IoT Streaming use-cases
                       -> Enterprise monitoring through OMS (Operations Management Suite) for monitoring the HDInsights cluster 
                       -> Spark 2.0 , Hive based Datawarehousing , Zepelline Notebook
                       -> Integration with leading Productivity Applications ( primarily ISV Applications ) 

**Realtime Analytics vs Batch Analytics**

| Factors | Real-time | Batch |
|---------|-----------|-------|
| Data    | Age of data is usually less than 15 minutes  | Age of data is usually more than 15 minutes |
| Data    | Data is in-memory and pushed to disk after processing | Data is usually on disk and brought in-memory for processing |
| Processing | Data is processed in sub-second to few seconds | Data is processed in seconds to hours |
| Processing | Processing is continuously running | Processing is sporadic to periodic |
| Clients    | Execution is only done by automated systems | Execution is done by Human/automated system |


**Realtime Analytics Reference Architecture**    
            https://app.box.com/s/neo8h4j8uoft47nx16maeaoh7qqbryqn

