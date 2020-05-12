https://docs.microsoft.com/en-us/dotnet/core/testing/unit-testing-with-dotnet-test

I added ".Net Core Test Explorer" to run tests within VS Code: https://marketplace.visualstudio.com/items?itemName=formulahendry.dotnet-test-explorer

We should use [Swashbuckle](https://github.com/domaindrivendev/Swashbuckle.AspNetCore) to add/generate [Swagger](https://swagger.io/)

* "Configuration.* reads from Application Configuration files. You're looking for `Environment.GetEnvironmentVariable("CUSTOMCONNSTR_MyContextDb")`" - https://stackoverflow.com/questions/53527234/how-can-i-use-a-windows-environment-variable-in-my-net-core-api

DATABASE WITH ENTITY FRAMEWORK
* Mostly followed these 2 links to get it working
** https://docs.microsoft.com/en-us/dotnet/architecture/microservices/multi-container-microservice-net-applications/data-driven-crud-microservice
** http://thesushil.com/2019/07/asp-net-core-entity-framework-core-and-mysql-integration/
* "Entity Framework will use the same name (capitalization, etc) as is declared for the object. ... You can change this by adding annotations to your models." - https://stackoverflow.com/questions/9445678/entity-framework-with-mysql-table-capitalization-issue-between-linux-and-window
* https://docs.microsoft.com/en-us/ef/core/miscellaneous/configuring-dbcontext
* http://thesushil.com/2019/07/asp-net-core-entity-framework-core-and-mysql-integration/
* https://www.c-sharpcorner.com/article/how-to-connect-mysql-with-asp-net-core/

API/INTEGRATION TESTING
* Followed this mostly for API tests but used real DB during testing locally https://fullstackmark.com/post/20/painless-integration-testing-with-aspnet-core-web-api

