# Chapter 10 Layered-architecture style
![](https://camo.githubusercontent.com/fb897acc2233e88d3d8ea19f4ee9f4504b385c7cc983706059b0d00ca28981c3/68747470733a2f2f6c6561726e696e672e6f7265696c6c792e636f6d2f6c6962726172792f766965772f66756e64616d656e74616c732d6f662d736f6674776172652f393738313439323034333434372f6173736574732f666f73615f313030312e706e67)

This separation of concerns within the layered architecture style makes it easy to build separation between the different roles in the architecture. Components in each layer have a specific layer and are limited in scope and responsibilities. The layered architecture is technically partitioned. As a result any particular business domain is spread throughout all the layers of architecture.

In this repo I locked each layer down. The presentation layer can only communicate with the business layer and so forth.
![](https://camo.githubusercontent.com/c10ea475634f048dc1fd847c01f56f9f2545e47416a1ce07a00aa32623903564/68747470733a2f2f6c6561726e696e672e6f7265696c6c792e636f6d2f6c6962726172792f766965772f66756e64616d656e74616c732d6f662d736f6674776172652f393738313439323034333434372f6173736574732f666f73615f313030332e706e67)

This was used to explore the extreme case of using this pattern. I've seen the anti-pattern called the `sinkhole` anti-pattern where each layer is really just a pass through down to the lower layer. It causes more complexity in the code base and extra unneeded operations. For instance why are there 3 representations for the Post object? It causes extra overhead when iterating on the system. 

## Pros
I can now see why this is a good choice for small simple projects as it gives you a the monolith feel and no need to worry about larger more complex systems. You just go straight into implementing the code. As well has have a pretty flat project structure that is straight forward and easy to implement. The author also mentioned [naked objects](https://en.wikipedia.org/wiki/Naked_Objects_for_.NET) as a good sign this pattern may be used. It's simple and straight forward minimal business logic may be needed. 

## Cons
On the con side I also fell trap to the service-based pattern but I will probably copy this branch and do a write up there. Ideally maybe we'd used something like mediatR in this type of project setup since you can encapsulate the commands instead of using the "God" service to do all the work for you. While in this branch it wasn't a problem you can quickly see how adding more methods can get these services to grow to an unrealistic level.

### Ratings
![](https://camo.githubusercontent.com/a772d94344b7edc1ff02f7d27c8945eed49afa2908bfe6013a468ffc8f93d7bc/68747470733a2f2f6c6561726e696e672e6f7265696c6c792e636f6d2f6c6962726172792f766965772f66756e64616d656e74616c732d6f662d736f6674776172652f393738313439323034333434372f6173736574732f666f73615f313030362e706e67)

### Quanta
Number of quanta of 1 makes a lot of sense as the system is self contained and completely encapsulated. This by definition is a monolith repo. 

### Deployability
For deplorability it get's a low rating because it can be a large "ceremony" to deploy and a small change in one area can impact other areas so deployments are high risk and not very frequent. Even small changes requires the whole system to be re-deployed and takes the entire system down until everything is accomplished.

### Elasticity + Scalability
One stare as it requires the whole system to scale. For instance if you need to process a single message or do a small piece of work, you would require the entire new copy of the whole system to be created. This can cause problems due to the monolith nature as well as not optimizing for cost requirements that may be on the system. 

### Fault Tolerance
It makes sense why fault tolerance get's 1 star, if something fails the whole system goes down and a user would be required to wait minutes+ to get the whole system back. Usually in these types of systems there are many dependencies that could take time to get stood up.

### Evolutionary
Evolutionary rates low for the same reason Deployability and fault tolerance are low. This system is not flexible enough to make quick and impactful iterations

### Modularity
Modularity is also low because this is a monolith pattern.

### Overall Costs
This is high due to deployment risk as well as the reasons outlined in Elasticity and scaling

### Performance
Little to no latency is what helps this system. It's not reliant on other services, in our case the post service and the answer service are in the same domain and don't have to communicate over some unreliable network protocol. We are linked directly to sql only and all things are in memory to be used.

### Reliability
Surprised to see reliability at 3 stars. My guess is because it's a monolith so you don't have many external systems to configure and it's easy to conceptually maintain in a developers mind.

### Simplicity  
As mentioned earlier this is easy to follow and you don't need a deep understanding of the system in order to get your head around the code. The code is easily navigable and a developer can debug an application without too much friction.

### Testabilty:
I suppose the monolith makes unit testing easier but given a small 3 line change could break a system in a whole different area that the developer has no idea. Any change can require the entire application to be tested as it's not very clear what all the different dependencies are and what could break. 

---

# Chapter 11 Pipes and Filters
I decided to follow the same pattern as the book. Pipeline architecture style is pretty generic. I could use things like [Mediatr](https://garywoodfine.com/how-to-use-mediatr-pipeline-behaviours/) to do a validation and logging pipeline, but I decided to follow the filter/proceed steps. My use case will now be around "telemetry" of the application and capturing different telemetry events. The ideas is there are 3 events that will be logged to 3 different tables depending on the type.

## Telemetry data
### Create Post
  - id: create_post
  - properties: { titleLength: number, questionLength: number }

### Create Answer
   - id: create_answer
   - properties: { answerLength: number }
### Create Comment
   - id: create_comment
   - properties: {commentLength: number }

While this use case is very trivial the goal is to explore the pipeline filter pattern
```mermaid
  graph LR;
      Producer-->IsCreatePost-->IsCreateAnswer-->IsCreateComment-->End;
      IsCreatePost-->CreatePostTransformer-->WriteToDB;
      IsCreateAnswer-->CreateAnswerTransformer-->WriteToDB;
      IsCreateComment-->CreateCommentTransformer-->WriteToDB;
```

### Code Diagrams
```mermaid
classDiagram
IFilter <|-- PostFilter
IFilter <|-- AnswerFilter
IFilter <|-- CommentFilter
ITransformer <|-- PostTransformer
ITransformer <|-- AnswerTransformer
ITransformer <|-- CommentTransformer
IPipelineBulder <|-- PipelineBuilder
<<Interface>> IFilter
IFilter: CanRun(TelemetryEvent) bool
IFilter: Add(ITransformer) bool

<<Interface>> ITransformer
ITransformer: Run(TelemetryEvent) bool

class TelemetryEvent {
  <<POCO>>
  string type
  string payload
}

<<Interface>> IPipelineBulder
IPipelineBulder: Add(IFilter) bool
```