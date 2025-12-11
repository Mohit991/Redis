# Redis 
## Introduction
- In-memory data store
- Used as a cache, vector database, document database, streaming engine and message broker.
- Mostly for cache

### In-memory
- Data is stored in main memory or RAM.
- Faster access than HDD.
- Less access time.

## Why Caching
- Frequently accessed data should be stored in a faster memory for better performance.
- Why should we query the database each time for a data that we are accessing again and again.
- Too many queries for same data.
- Some data is there which does not change frequently over time. That also we can cache.
- Better UI and customer exp because faster response since frequently access data is cached.

## Process
- Before querying the db, first check the redis if data is already there in chache.
- If data is there, it is cache hit and you return this data directly without querying the db.
- If data is not there, it is chache miss, you must query the db and then fetch data and possible put in cache for future.
- TTL - Time to Live, for how much time our data in cache is valid. After this time, data is invalidated and we must fetch it from db and put in cache. We will specify this while setting value in redis. 

## Dependency
- **spring-boot-starter-data-redis**

## Setup
- Put redis host and port in application.properties
- **spring.redis.host** and **spring.redis.port**
- Redis is running on this host and port.
- Our application will be able to connect to redis using this info. 

## Working
- Redis will store key value pairs.
- We will use **RedisTemplate** class to interact with redis in spring boot.
- Use the set method with key and value pairs to store something in redis.
- Use get method with key to get the value from redis.
