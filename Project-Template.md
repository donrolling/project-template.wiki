The main goal of this project is to give the developer a jumping-off place to start a new project that should not only fast-forward the first couple of days of development, but also be conducive to a healthy long-term project organization.

The project setup features: 
1. dotnet core 2.1
1. A stand-alone database-first entity-driven [code generator](https://donaldrolling-pcg.visualstudio.com/project-template/_wiki/wikis/project-template.wiki?wikiVersion=GBwikiMaster&pagePath=%2FCode%20Generator%20Usage) whose templates can be added to and tweaked dramatically.
1. An integrated [Service layer pattern](https://en.wikipedia.org/wiki/Service_layer_pattern)
1. An integrated [Repository layer pattern](https://docs.microsoft.com/en-us/dotnet/standard/microservices-architecture/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-design?view=aspnetcore-2.1#the-repository-pattern)
1. A SQL Server Data Tools (SSDT) project for storage of the project database. This serves to keep the database schema in source control and will provide the backbone for deployment of any database schema changes.
1. Model, Data, Business, Common, Common_Web, and Test projects all ready to go and connected to each other.
1. Dependency Injection support and configuration from the start.
