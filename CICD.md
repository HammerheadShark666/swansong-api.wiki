### Overview

The process for CI/CD is:

1. Push local branch to remote branch.

2. Create a pull request for the branch.

3. Merge pull request into the main branch.

4. The Merge triggers the CI/CD pipeline to build, test and deploy the project to the Azure Web App **swansong-api-uat**

### Code

The pipeline workflow file can be found at [main_prod-ap-swansong-api.yml](https://github.com/HammerheadShark666/swansong-api/blob/main/.github/workflows/main_prod-ap-swansong-api.yml)
 
### Testing

Within the CI/CD workflow, unit tests in the **SwanSong.xUnit.Test** are run before deployment, and after deployment Postman integration tests are run.
 
The Postman test collection can be found at [Collection](https://github.com/HammerheadShark666/swansong-api/blob/main/PostmanCollections/SwanSongV1_postman_collection.json) and the environment variables at 
[Environment](https://github.com/HammerheadShark666/swansong-api/blob/main/PostmanCollections/SwanSongV1_postman_collection_env.json).
 
### Completed Pipeline Workflow

![workflow1](https://github.com/user-attachments/assets/6e9e0add-9a6c-4fbc-9604-c4b5a2c2e700)

**Unit Tests** 
 
![workflow2](https://github.com/user-attachments/assets/410bb8e1-8d99-484c-ab43-3ecaa4770d56)

**Postman Integration Tests** 

![workflow3](https://github.com/user-attachments/assets/e109f2cc-c946-40cb-8dca-d3a1dabfcf2c)

 