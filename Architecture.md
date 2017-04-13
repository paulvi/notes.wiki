[Anemic](http://martinfowler.com/bliki/AnemicDomainModel.html) vs Rich Domain Model

Three-tier architecture: [wiki](https://en.wikipedia.org/wiki/Multitier_architecture)

- Presentation tier
- Application tier (business logic, logic tier, or middle tier)
- Data tier

simpler (from [example](https://code.msdn.microsoft.com/windowsdesktop/traditional-n-tier-80f841c2))
![](https://code.msdn.microsoft.com/site/view/file/95230/1/sa-21.png)

more detailed
![](https://i-msdn.sec.s-msft.com/dynimg/IC351032.png)

from [msdn ch2](https://msdn.microsoft.com/en-us/library/ee658124.aspx)

## Crosscutting Concerns

from [msdn ch4](https://msdn.microsoft.com/en-us/library/ee658084.aspx)

Crosscutting concerns are the features of your design that may apply across all layers, components, and tiers. These are also the areas in which high-impact design mistakes are most often made. Examples of crosscutting concerns are:

-    Authentication and Authorization. How you choose appropriate authentication and authorization strategies, flow identity across layers and tiers, and store user identities.
-    Caching. How you choose an appropriate caching technology, determine what data to cache, where to cache the data, and a suitable expiration policy.
-    Communication. How you choose appropriate protocols for communication across layers and tiers, design loose coupling across layers, perform asynchronous communication, and pass sensitive data.
-    Configuration Management. How you determine what information must be configurable, where and how to store configuration information, how to protect sensitive configuration information, and how to handle configuration information in a farm or cluster.
-    Exception Management. How you handle and log exceptions, and provide notification when required.
-    Logging and Instrumentation. How you determine which information to log, how to make the logging configurable, and determine what level of instrumentation is required.
-    Validation. How you determine where and how to perform validation; the techniques you choose for validating on length, range, format, and type; how you constrain and reject input invalid values; how you sanitize potentially malicious or dangerous input; and how you can define and reuse validation logic across your application's layers and tiers.

### LInks 

- http://www.open-open.com/lib/view/open1460209702222.html
- https://en.wikipedia.org/wiki/Multitier_architecture
- https://en.wikipedia.org/wiki/GRASP_(object-oriented_design)
- https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)
