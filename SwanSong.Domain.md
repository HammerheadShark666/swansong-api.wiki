### Overview

The **SwanSong.Domain** project contains the following domain objects.

- Account
- Album
- AlbumSong
- Artist
- BaseEntity
- BirthPlace
- Country
- Member
- RecordLabel
- RefreshToken
- Song
- Studio

The following are the data transfer objects (dto).

#### Requests

- AlbumAddRequest
- AlbumSongAddRequest
- AlbumSongSongAddRequest
- AlbumSongSongUpdateRequest
- AlbumSongUpdateRequest
- AlbumUpdateRequest
- ArtistAddRequest
- ArtistUpdateRequest
- BirthPlaceAddRequest
- BirthPlaceUpdateRequest
- CountryAddRequest
- CountryUpdateRequest
- JwtRefreshTokenRequest
- LoginRequest
- MemberAddRequest
- MemberUpdateRequest
- ProfilePasswordChangeRequest
- ProfileRequest
- RecordLabelAddRequest
- RecordLabelUpdateRequest
- RegisterRequest
- RegisterVerifyEmailRequest
- ResetPasswordRequest
- StudioAddRequest
- StudioUpdateRequest 

#### Responses

- AlbumLookUpResponse
- AlbumResponse
- AlbumActionResponse
- AlbumPhotoActionResponse
- AlbumSongResponse
- AlbumSongActionResponse
- ArtistLookUpResponse
- ArtistResponse
- ArtistActionResponse
- ArtistPhotoActionResponse
- BirthPlaceResponse
- BirthPlaceActionResponse
- CountryResponse
- CountryActionResponse
- LoginActionResponse
- JwtRefreshTokenActionResponse
- MemberResponse
- MemberActionResponse
- MemberPhotoActionResponse
- MessageResponse
- ProfilePasswordChangeActionResponse
- ProfileResponse
- ProfileActionResponse
- RecordLabelResponse
- RecordLabelActionResponse
- RegisterActionResponse
- RegisterVerifyEmailActionResponse
- ResetPasswordActionResponse
- SongResponse
- SongActionResponse
- StudioResponse
- StudioActionResponse
 
Below are other class objects that are used within the solution.

#### Authentication

* ForgotPasswordRequest
* JwtRefreshToken
* Login
* Register
* RegisterVerifyEmail 
* ResetPassword
* ValidateResetTokenRequest.

#### Paging

* BasePagesResponse 
* PagedResponse

#### Profile

* Profile 
* ProfilePasswordChange
 
### Code

The code for **SwanSong.Domain** can be found at [code](https://github.com/HammerheadShark666/swansong-backend/tree/main/SwanSong.Domain)