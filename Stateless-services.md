**It is important to anticipate that in a K8s or Openshift cluster, the pod will run in multiple instances. In such cases, it is crucial to understand that we cannot predict which pod will receive a given request. Therefore, microservices must not store any data in memory that might be required to handle a request.**

For example:

```java
Long mfaId = startMultiFactorAuthentication("Joe");
...
finalizeMultiFactorAuthentication(mfaId);
```
If the mfaId is not stored in a database, but instead if it would be kept in memory, that would make our service stateful, and only the instance could successfully serve the finalizeMultiFactorAuthentication() method, which issued the mfaId. 

To overcome this problem, we can use **Redis**. Redis is a cache, which runs as an independent service and can store such data out of the microservice. Since each instance of the same microservice will connect to Redis to read and write data in it, no matter which instance receives a particular request.

![](docs/images/07_redis.jpg)

For handling the cache, we will use the `@Cacheable` annotation, which makes the whole logic independent of the currently used cache. 
