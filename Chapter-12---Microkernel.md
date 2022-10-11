# Overview

![image](https://user-images.githubusercontent.com/112966752/195198636-dd92773b-ccbb-4c4b-abe1-f013b411824b.png)


I decided to overly simplify this pattern and implement an INotifier meaning anytime there is a post that is created the user is notified. I broke the "plugins" into different projects. MO.Notifications.Email and MO.Notifications.Slack. The goal was to show how breaking each plugin into a different project works and how you can use reflection to load the tool. In a large code base you'd probably implement something like this but via rest to remove any dependencies on language as well as separate any harmful code into it's own domain. This example while overly trivial is to explore the pattern. I find this pattern also quite interesting because again MediatR could do this type of pattern with Inotification. But in the spirit of the pattern I want to implement it per the documentation. In this case I used reflection but when doing the implementation in production you'd want to use your dependency injection's constructs. For example Castle windows has `IWindsorInstaller`. This would make the logic much cleaner to implement. I also believe projects like [MEF](https://learn.microsoft.com/en-us/dotnet/framework/mef/) are much better implementations than rolling your own.


## Architecture Review

![image](https://user-images.githubusercontent.com/112966752/195199366-4a2ec4d9-97a3-4e43-a3f5-72f945283621.png)

### Partitioning Type
Domain and technical makes a lot of sense. It's domain specific as you can't have a global plugin tool for your application, it's more problem type specific. Perfect example is the notification services outlined above. It's also part of the technical domain as it's a technical pattern that has clear implementation considerations.

### Quanta
1 makes sense as you can only have the "plugin" architecture in a monolith type of application.

### Deployability
3 makes some sense, surprised the author is going higher here than previous patterns. But if the implementation was done in a specific way. IE every time the class is needed you'd dispatch the "register" event. This helps deployability since you wouldn't need to deploy the whole application over, you can just deploy that plugin.

### Elasticity + Scalability
Part of a monolith repository type, so it can't be elastic and scalable.

### Fault Tolerance
Part of a monolith repository type, so it can't be fault tolerant. One very large consideration is if there is an unhandled exception in the plugin the host application must be prepared to handle this. If that error occurs and it's not handled correctly it can take down the whole application. This also shouldn't have any external resources and all logic should be contained in the library. If there are external calls then the pattern is no longer considered a plugin architecture.

### Evolutionary

### Modularity
Higher on modularity than some other patterns. Perfect example is the email vs slack notification type. Each library or plugin can be self-contained and not share code with another plugin.

### Overall Costs
I'm surprised costs are 5 stars, while the pattern is pretty straight forward there is some overhead in understanding the pattern as well as the code complexity of loading and managing the plugins in the system. I would not give this 5 stars while the pattern is easy to understand in text, implementing it and maintaining it can be confusing.

### Performance
Middle of the road, assuming your plugin framework is performant then you aren't reliant on any external systems.

### Reliability
Middle of the road, you aren't reliant on any external systems.

### Simplicity 
I can see how simplicity get's a 4 star see my note in overall costs around easy to understand pattern, but could be difficult to follow in code.

### Testability
Surprised this gets 3 stars, since it's quite modular it should be easy to unit test. Possibly due to integration testing would be difficult to swap in/out plugins would lower the testability scores.
