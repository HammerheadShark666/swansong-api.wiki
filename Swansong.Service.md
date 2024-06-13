### Overview

The **SwanSong.Service** project contains the service classes. The service class provide the functions that do the actual work for the endpoints. This includes getting data and the add/edit/delete of domain object. The **SwanSong.Business** rules sets are called in the service classes, as are the **SwanSong.Data** functions.

The following services are in the project.

* AccountService
* AlbumService
* AlbumSongService
* ArtistService
* AuthenticateService
* BaseService
* BirthPlaceService
* CountryService
* MemberService
* ProfilePasswordChangeService
* ProfileService
* RecordLabelService
* RegisterService
* RegisterVerifyEmailService
* ResetPasswordService
* SongService
* StudioService

When adding, editing or deleting domain objects, a data transfer object is passed into the appropriate function, this is then converted to the domain object via AutoMapper. Business rules are then applied to the domain object. If the domain object is valid then it can be saved/deleted.

### Code

The code for **SwanSong.Service** can be found at [code](https://github.com/HammerheadShark666/swansong-backend/tree/main/SwanSong.Service)