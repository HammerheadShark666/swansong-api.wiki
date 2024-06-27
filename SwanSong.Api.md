### Overview

The **SwanSong.Api** provides the endpoints for accessing the api.

The following controllers are present in the project.

* AlbumController
* AlbumSongController
* ArtistController
* AuthenticateController
* BaseController
* CountryController
* MemberController
* ProfileController
* ProfilePasswordChangeController
* RecordLabelController
* RegisterController
* ResetPasswordController
* StudioController

The actions in the controllers are called asynchronously.

When adding a record, a data transfer object is received by the action, this is then converted to the domain object via AutoMapper. Business rules are then applied to the domain object. If the domain object is valid then it is passed to the service method to be
saved/deleted.

When editing a record, a data transfer object is received by the action, the current record is obtained from the database and updated with the dto. Business rules are then applied to the current record domain object. If the domain object is valid then it is passed to the service method to be
saved.
 
Errors are handled by the ErrorHandlerMiddleware.

The project uses jwt tokens for authorisation of endpoints.

### Code

The code for **SwanSong.Api** can be found at [code](https://github.com/HammerheadShark666/swansong-api/tree/main/SwanSong.Api)