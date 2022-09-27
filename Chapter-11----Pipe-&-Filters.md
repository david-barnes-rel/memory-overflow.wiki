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
ITransformer: Run(TelemetryEvent)

class TelemetryEvent {
  <<POCO>>
  string type
  string payload
}

<<Interface>> IPipelineBulder
IPipelineBulder: Add(IFilter) bool
```