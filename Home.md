### SwanSong Api (.Net 6)

The SwanSong Api is a sample project to demonstrate a .NET.

The solution has been created in .Net 6 with an Sql Server database.

The SwanSong Api allows users to manage data about musical artists and albums via api endpoints.
  
The solutions is made up of the following projects.

- [SwanSong.Api](./SwanSong.Api)
- [SwanSong.Azure](./SwanSong.Azure)
- [SwanSong.Business](./SwanSong.Business)
- [SwanSong.Data](./SwanSong.Data)
- [SwanSong.Domain](./SwanSong.Domain)
- [SwanSong.Helper](./SwanSong.Helper)
- [Swansong.Service](./Swansong.Service) 
- [SwanSong.xUnit.Test](./SwanSong.xUnit.Test)

### Libraries

The following libraries are used:

- [AutoMapper](https://automapper.org/)
- [FluentValidation](https://docs.fluentvalidation.net/en/latest/aspnet.html)
- [Azure.Storage.Blobs](https://docs.microsoft.com/en-us/dotnet/api/overview/azure/storage.blobs-readme)
- [SendGrid](https://github.com/sendgrid/sendgrid-csharp/)

### Hosting

The Api is hosted on Azure, within an App service. 

The database is an Azure Sql database.

Images are stored in Azure Storage Containers.

### CI/CD 

The process for CI/CD is:

1. Push local branch to remote branch.

2. Create a pull request for the branch.

3. Merge pull request into the main branch.

4. The Merge triggers the CI/CD pipeline to build, test and deploy the project to the Azure Web App **swansong-api-uat**

### Code

The pipeline workflow file can be found at [main_swansong-api.yml](https://github.com/HammerheadShark666/swansong-backend/blob/main/.github/workflows/main_swansong-api.yml)

### Testing

Within the CI/CD workflow, unit tests in the **SwanSong.xUnit.Test** are run, as are Postman Api Platform tests via 
[newman](https://www.npmjs.com/package/newman) utility.
 
The Postman test collection can be found at [Tests](https://github.com/HammerheadShark666/swansong-backend/blob/main/Postman%20Collections/swansong-api.json)

### Completed Pipeline Workflow

**Build**

<img src="https://github.com/HammerheadShark666/swansong-backend/assets/103519731/d2eef8d4-be48-424d-a603-c68d1e3177b1" width="700"/>

**Deploy**

<img src="https://github.com/HammerheadShark666/swansong-backend/assets/103519731/cacdb3d5-7583-4c3a-a379-88edd18e1c2d" width="700"/>

**Postman Tests**

<img src="https://github.com/HammerheadShark666/swansong-backend/assets/103519731/d808426f-2bd2-4dc4-9272-7708d35f4d25" width="700"/>
 
