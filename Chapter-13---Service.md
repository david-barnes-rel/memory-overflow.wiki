# Overview

I decided to skip this chapter in terms of implementation in this git repo. The reason is this is a hybrid of the microservices architecture and will be deeper discussed in that chapter.

## Architecture Review
![image](https://user-images.githubusercontent.com/112966752/201775157-bf6e7a6f-02ee-451a-a65b-fed05cfbcbc1.png)

![image](https://user-images.githubusercontent.com/112966752/201775214-a665bff9-18c4-48fb-b85f-18a5f56540bb.png)

This type of architecture follows similar patterns to the microservices architecture with a small difference in a monolith database. Services are typically coarse grained, meaning they follow a domain area and individually deployed. While the API/UI layer may look like a monolith the back end system tends to be broken down allowing teams to deploy each domain service individually. A lot of thought must go into how each domain is separated or you ended up with a monolith. Example if service A needs customer data from service B one would think to query the database to get this information. While in this pattern that's possible it does lead to a mix of access request further moving the system into a monolith. While this pattern does allow a monolith database it's not a requirement. You can have service A and B's data in one database and Service C's data into another, allowing for some separation but this type of decision should be driven by the business needs and not one determined by the architect.

## Architecture Review
![image](https://user-images.githubusercontent.com/112966752/201775279-9b147742-a843-40f3-bba8-88c6ce64c179.png)

### Partitioning Type
Domain makes sense as each service will be broken up by the business domain it lives in. For example OCR may be a domain and NLP or text extraction may also be a domain. It's important that the architect get the domains from the business and understands how each piece fits in or you will be left with spaghetti domains. 

### Quanta
Quanta being 1 to many means that each service can be deployed independently and therefore can have it's own deployment tools and not rely on each other piece to be deployed.

### Deployability
Deployability rates high because it can be deployed without the need to take down the entire system.

### Elasticity + Scalability
Rates lower due to the fact that each piece is coarse-grained. This is because each service is a type of monolith and doesn't take advantage of the resource granularity that could be achieved by some other patterns.

### Fault Tolerance
Rates high because each service is self contained and if one service goes down it doesn't necessarily take down the entire system.
 
### Evolutionary

### Modularity

### Overall Costs
This rates high as it allows for each service to be given resources specific to its needs. IE one service may need an F5 in azure but another only an E3. This allows the development team to choose what's needed and not rely on a large monolith type design. Where this could rate higher is a smaller breakdown in the services due to the fact that each one is coarse grained going finer grained could allow for further control.

### Performance
Middle of the road as it does require an external system. Since each service is self contained, you are not reliant on many external system. Mostly a datastore.

### Reliability
This type of pattern tends to be more reliable than other distributed systems due to the coarse grained nature of the pattern. Going back to the OCR example. While an external service may need OCR to "work". OCR itself wouldn't require any outside systems. Instead all the functions needed would reside in the OCR domain.


### Simplicity 
This tends to be a simpler pattern to implement in terms of distributed patterns. They are much easier to break down the domain, but do require a sense of monolith in each domain due to the coarse-grain nature of the domain breakdown.

### Testability
This rates high as each part can be individually broken down and tested.