### Overview

The **SwanSong.Data** project contains the repository classes. The repository classes provide the functions to get data from the database or save/delete data in the database.

The following repositories are in the project.

* AccountRepository
* AlbumRepository
* AlbumSongRepository
* ArtistRepository
* BaseRepository
* BirthPlaceRepository
* CountryRepository
* MemberRepository
* RecordLabelRepository
* RefreshTokenRepository
* SongRepository
* StudioRepository

Each of the repositories is accessed via a unit of work class.

The database is an Azure Sql database, built through the code first approach. The SwanSongContext class is used to describe the tables that are to be created using the domain objects. Base data is also added in the SwanSongContext class. Then the database can be created and altered through migrations.

### Code

The code for **SwanSong.Data** can be found at [code](https://github.com/HammerheadShark666/swansong-api/tree/main/SwanSong.Data)