# Overview

![image](https://user-images.githubusercontent.com/112966752/195198636-dd92773b-ccbb-4c4b-abe1-f013b411824b.png)


I decided to overly simplify this pattern and implement an INotifier meaning anytime there is a post that is created the user is notified. I broke the "plugins" into different projects. MO.Notifications.Email and MO.Notifications.Slack. The goal was to show how breaking each plugin into a different project works and how you can use reflection to load the tool. In a large code base you'd probably implement something like this but via rest to remove any dependencies on language as well as separate any harmful code into it's own domain. This example while overly trivial is to explore the pattern. I find this pattern also quite interesting because again MediatR could do this type of pattern with Inotification. But in the spirit of the pattern I want to implement it per the documentation. In this case I used reflection but when doing the implementation in production you'd want to use your dependency injection's constructs. For example Castle windows has `IWindsorInstaller`. This would make the logic much cleaner to implement. I also believe projects like [MEF](https://learn.microsoft.com/en-us/dotnet/framework/mef/) are much better implementations than rolling your own.


## Architecture Review

![image](https://user-images.githubusercontent.com/112966752/195199366-4a2ec4d9-97a3-4e43-a3f5-72f945283621.png)

### Partitioning Type

### Quanta

### Deployability


### Elasticity + Scalability

### Fault Tolerance

### Evolutionary

### Modularity

### Overall Costs

### Performance

### Reliability

### Simplicity 

### Testability

