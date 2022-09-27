# Chapter 11 Pipes and Filters
![image](https://user-images.githubusercontent.com/112966752/192645034-10299b43-6430-4f4b-be74-72e5422bdff7.png)

I decided to follow the same pattern as the book. Pipeline architecture style is pretty generic. I could use things like [Mediatr](https://garywoodfine.com/how-to-use-mediatr-pipeline-behaviours/) to do a validation and logging pipeline, but I decided to follow the filter/proceed steps. My use case will now be around "telemetry" of the application and capturing different telemetry events. The ideas is there are 3 events that will be logged to 3 different tables depending on the type. There are 4 components to this style

- Producer => the starting point of the process, in my case it's an http end point but it could be any business logic that can create an event.
- Filter/Tester => function in the pipeline that is responsible for testing the input and determining if the input is relevant to the transformer.
- Transformer => After the filter has ensured this data is appropriate for this use case the transformer runs the business logic to map or transform the data to the correct structure, either creating more messages/pipes or saving it to a datastore. In my case we just saved it to a sql table.
- Consumer => Similar to the transformer, I combined the Transformer and consumer. The correct way to implement this would be the transformer deserializes the data and the consumer saves the data into the database.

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
ITransformer: Run(TelemetryEvent)

class TelemetryEvent {
  <<POCO>>
  string type
  string payload
}

<<Interface>> IPipelineBulder
IPipelineBulder: Add(IFilter) bool
```

## Data Model
Similar to the telemetry events, each event has it's own table. While this may not be true in a production application I added it to show off it's strengths.

## Architecture Review

![image](https://user-images.githubusercontent.com/112966752/192645132-0892664a-8ca7-4345-982e-753f3e16d745.png)

### Partitioning Type
Technical makes sense, you don't have to have much knowledge about the domain you are working in to implement this pattern.

### Quanta
Number of quanta of 1 makes a lot of sense as the system is self contained and completely encapsulated. This by definition is a monolith pattern.

### Deployability
Not really sure why this rates higher on the deployability scale, possibly due to the fact it's more modular and easier to test. The author mentions that due to the higher level of modularity it will rate higher. While this might be true it's still a monolith application and comes with the complexity of the "ceremony" to deploy


### Elasticity + Scalability
Due to this being a monolith pattern, I can see why this rates so low. While the author mentions parts of the application can be broken out into small pieces they do mention it's very complex to do such an effort. I'm guessing they mean things like moving the filters to external services and having some kind of orchestration manage the pipe. That type of pattern would suffice but since there are better patterns out there we'll stay in the scope of monolith pipeline/filter.

### Fault Tolerance
There is no fault tolerance again because of a monolith deployment. If a filter, transformer, or consumer errors in anyway the whole system comes down and it would be difficult to continue processing the work, as well as the recovery time it quite large, again due to the monolith nature.

### Evolutionary
Same theme in monolith deployed solutions. The system is not flexible enough to make quick and iterative iterations.

### Modularity
Modularity rates higher similar to why testability got the bump the code base can be broken down into smaller and smaller parts.

### Overall Costs
This pattern is simple to understand and easy to build and maintain, which is a strength for this pattern.

### Performance
I can see performance being impacted because you wouldn't be able to tune the application the the specific needs of a pipeline. There can be a small memory footprint work as well as a large item requiring a lot of cpu time. This would allow for general architecture and not let the team optimize for the needs.

### Reliability
Since this is still a monolith the reliability factor is the same as the Layer Architecture. Since there is no dependency on network traffic, bandwidth, latency, etc found in distributed architectures.

### Simplicity 
This pattern is very straight forward and easy to understand. The architecture code was very minimal and may require some small changes, but since it's modular it doesn't leave a lot of room for 2nd guessing and interpretations.

### Testability:
I can see why this may rate higher than the layered architecture, you can decouple each piece and test each piece without a lot of dependency. This can allow for more flexibility to unit tests as well as breaking down the parts during integration testing to test the different configurations.


