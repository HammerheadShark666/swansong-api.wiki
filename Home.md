### SwanSong Api (.Net 8)

The SwanSong Api is a sample project to demonstrate a .NET.

The solution has been created in .Net 8 with an Sql Server database.

The SwanSong Api allows users to manage data about musical artists and albums via api endpoints.

Unit testing and Postman integration testing is used to test the api.
  
The solutions is made up of the following projects.

- [SwanSong.Api](./SwanSong.Api)
- [SwanSong.Azure](./SwanSong.Azure)
- [SwanSong.Business](./SwanSong.Business)
- [SwanSong.Data](./SwanSong.Data)
- [SwanSong.Domain](./SwanSong.Domain)
- [SwanSong.Helper](./SwanSong.Helper)
- [Swansong.Service](./Swansong.Service) 
- [SwanSong.xUnit.Test](./SwanSong.xUnit.Test)

### Database

- [Database](./Database) 

### Libraries

The following libraries are used:

- [AutoMapper](https://automapper.org/)
- [FluentValidation](https://docs.fluentvalidation.net/en/latest/aspnet.html)
- [Azure.Storage.Blobs](https://docs.microsoft.com/en-us/dotnet/api/overview/azure/storage.blobs-readme)
- [SendGrid](https://github.com/sendgrid/sendgrid-csharp/)

### Hosting

The Api and database are hosted on Azure

- [Azure Hosting](./Azure-Hosting) 

### CI/CD 

- [CICD is done through GitHub and Azure Deployment](./CICD) 