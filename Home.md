### SwanSong Api (.Net 8)

The SwanSong Api is a sample project to demonstrate a .NET.

The solution has been created in .Net 8 with an Sql Server database.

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

The pipeline workflow file can be found at [main_swansong-api.yml](https://github.com/HammerheadShark666/swansong-api/blob/main/.github/workflows/main_prod-ap-swansong-api.yml)
 
### Testing

Within the CI/CD workflow, unit tests in the **SwanSong.xUnit.Test** are run and after deployment Postman integration tests are run.
 
The Postman test collection can be found at [Collection](https://github.com/HammerheadShark666/swansong-api/blob/main/PostmanCollections/SwanSongV1_postman_collection.json) and the environment variables at 
[Environment](https://github.com/HammerheadShark666/swansong-api/blob/main/PostmanCollections/SwanSongV1_postman_collection_env.json).
 

### Completed Pipeline Workflow

**Build** 

<img src="https://github.com/HammerheadShark666/swansong-api/assets/103519731/80824994-560c-4ed3-99af-ed5625d15f78" width="400"/>  

**Deploy** 

<img src="https://github.com/HammerheadShark666/swansong-api/assets/103519731/b85a5124-5189-4d6c-864e-c295729de966" width="400"/>

**Automated Api Tests**

<img src="https://github.com/HammerheadShark666/swansong-api/assets/103519731/f97398a3-c4f7-453c-afd2-e5fb4bc4af24" width="400"/>


