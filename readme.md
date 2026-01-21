# TextHunt  
A high-performance keyword-based document search engine built in C++ using TF-IDF, inverted indexing, and PostgreSQL.


## System Overview

TextHunt is a backend search engine designed to efficiently store, index, and retrieve
text documents based on keyword relevance. The system uses classical Information
Retrieval techniques such as TF-IDF scoring and an inverted index to rank documents.

To achieve low-latency responses, TextHunt combines in-memory caching with persistent
storage, allowing frequently accessed documents and term statistics to be served
without repeated database access.


### TF-IDF score

![TF-IDF score](tf-idf-score.png)

## TextHunt Architecture

TextHunt follows a layered backend architecture where client requests pass through
multiple components responsible for request handling, caching, and persistent storage.
This separation of concerns improves scalability and maintainability.


### 1. API Layer
Handles all incoming HTTP requests and exposes REST endpoints for creating,
retrieving, searching, and deleting documents.

### 2. Cache Layer
Maintains in-memory LRU caches for recently accessed documents and term statistics,
significantly reducing database lookups during repeated searches.

### 3. Storage Layer
Uses PostgreSQL to permanently store document content and the inverted index,
ensuring durability and consistency across restarts.



<br>
<br>
<br>

# Request Flow Architecture

![System Architecture](sys-architecture.png)

## Relevance Scoring (TF-IDF)

TextHunt ranks search results using the Term Frequency–Inverse Document Frequency
(TF-IDF) algorithm. This approach assigns higher importance to terms that are frequent
within a document but rare across the entire document collection.

TF-IDF helps reduce the impact of common words while emphasizing discriminative terms,
leading to more meaningful search results.


## Database Schema

TextHunt uses PostgreSQL for persistent storage and indexing. The schema is optimized
for fast lookup and scalable document storage.

### Documents Table
Stores the complete text of each document along with a unique identifier and timestamp.

### Term Index Table
Stores tokenized words along with their normalized frequencies per document.
Indexes on keywords enable efficient retrieval during search queries.



## In-Memory Caching Strategy

To minimize database access, TextHunt maintains two independent LRU caches:
one for document content and another for term frequency data. The caches are implemented
using hash maps combined with doubly linked lists to ensure constant-time operations.

Cache sizes are configurable via environment variables, allowing flexible tuning
based on system constraints.


## Request Lifecycle



| Operation    | Endpoint                | Description                   | Nature     |
| ------------ | ----------------------- | ----------------------------- | ---------- |
| Add Document | POST `/document`        | Stores and indexes a document | I/O        |
| Get Document | GET `/document/{id}`    | Fetches document by ID        | Cache / DB |
| Search       | GET `/search?q=`        | Returns ranked results        | CPU        |
| Delete       | DELETE `/document/{id}` | Removes document              | I/O        |



## Learning Objectives

This project was developed as a learning-oriented backend systems exercise to explore:

- Core information retrieval algorithms (TF-IDF, inverted index)
- C++ memory-efficient data structures
- Multithreading and synchronization
- Database-backed system design
- Performance bottleneck analysis (CPU vs Disk)


# How to Start Server

#### 1. Environment Setup
A sample environment file `.env.sample` is provided in the project root.  
Copy it to `.env` and update the values as per your local configuration:

```bash
cp .env.sample .env
```

#### 2. Database Initialization
The database schema and indexes can be created using the query.txt file provided in the repo.
Run the script directly on PostgreSQL:
```bash
psql -U <username> -d <dbname> -f query.txt
``` 

#### 3. Build the Project
The project uses CMake for building. From the root directory, run:
```bash
mkdir build && cd build
cmake ..
make
```

#### 4. Start the server
Once the build is complete, start the server executable:
```bash
./server
```


# Load Generator

## Implementation Details

Type of load generator: Closed Loop 

Implementation details:

A custom multi-threaded load generator in C++ using:
1. pthread threads for concurrency
2. libcurl for HTTP GET/POST requests
3. nlohmann/json for JSON encoding/decoding
4. atomic counters for accurate metrics under parallel load

Metrics generated:

The load generator computes:
1. Total requests made
2. Total requests completed (optional)
3. Average latency (ms) from nanosecond timestamps
4. Throughput (requests/second)

Server Side Measurements:

1. I/O utilization
2. CPU utilization

## Bottleneck 1: CPU 

Initial condition:
Database is inserted with about 7k values of documents having 10% popular words containing documents. 
Query is generated for the popular words each time and as they are present in cache, this will cause it to only do processing at CPU and hence resulting in CPU bottleneck.

Request type: GET popular

Steps of testing:
1. Start the server and pin on a single core:
```bash
taskset -c 0 ./server
```
2. Start the load generator and pin on 3 cores. (number of threads argument will vary)
```bash
taskset -c 1-4 ./load_generator <number_of_threads> <duration> 2 
```
3. Measure CPU performance using pidstat command
```bash
pidstat -u 1 >> cpu_2.log
```

Repeat for increasing thread counts until server throughput flattens and bottleneck utilization reaches saturation

The following graphs show throughput flattening and latency rising as the CPU becomes the bottleneck

![alt text](./images/image-2.png)
![alt text](./images/image.png)
![alt text](./images/image-1.png)
![alt text](./images/image-3.png)

More details at : `performance_analysis/GET analysis take2/cpu_analysis.ipynb`


## Bottleneck 2: DISK 

Initial condition:
Database is empty. 1000 word length documents are generated by the load_gen containing random gibberish words for quick creation and sending of requests to ensure that load generator is generating load fast enough to saturate server's disk. Insertion of large words leads to sequential writes causing write throughput.

Request type: Put All

Steps of testing:
1. Start the server and pin on a two cores (Done in order to ensure that we have cpu bottleneck and not disk)
```bash
taskset -c 0-1 ./server 
```
2. Start the load generator and pin on 3 cores. (number of threads argument will vary)
```bash
taskset -c 2-4 ./load-generator-2 <number_of_threads> <duration> http://localhost:8080/documents
```
3. Measure IO performance using iostat command
```bash
iostat -x sda 1 > system_log_4_.log
```

Repeat for increasing thread counts until server throughput flattens and bottleneck utilization reaches saturation
Statistics as observed during testing.

![alt text](./images/image-4.png)
![alt text](./images/image-5.png)
![alt text](./images/image-6.png)
![alt text](./images/image-7.png)

More details at : `performance_analysis/POST analysis/disk_analysis.ipynb`
