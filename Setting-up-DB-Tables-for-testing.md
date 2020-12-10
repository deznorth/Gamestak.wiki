Below I'll include "schemas" for recreating the DB tables used on this project. Currently there's no way to add the following entities through the ui:
- Categories
- Features
- Games
- FeaturedGames
- UserRoles

You'll have to update those manually or by hitting the API endpoints using postman or similar software. Updating user roles to a different one other than the default role is not available through the API.

The "schema" for each table will follow the following format:
### Table Name
- Columns
  - ColA
    - ColA notes
  - ColB
    - ColB notes
- Keys
  - PrivateKey
  - ForeignKey (PK Table) Cascade updates/deletes?
    - FK Notes

***
### Users Table
- Columns
  - UserID (PK, int, not null, identity)
  - Username (varchar(50), not null)
  - Password (varchar(50), not null)
  - CreatedAt (datetime, not null) default to getdate()
  - RoleID (int, not null) default to non-admin role after creating UserRoles Table and adding roles
- Keys
  - PK_UserID
***
### UserRoles Table
- Columns
  - RoleID (PK, int, not null, identity)
  - Title (varchar(50), not null)
  - ManagementAccess (bit, not null)
- Keys
  - PK_RoleID
***
### Games Table
- Columns
  - GameID (PK, int, not null, identity)
  - Title (varchar(250), not null)
  - Publisher (varchar(250), not null)
  - Description (varchar(500), not null)
  - Price (decimal(18,2), not null)
  - DiscountRate (decimal(18,2), not null)
  - ReleaseDate (datetime, not null)
  - ThumbnailUrl (varchar(500), not null)
- Keys
  - PK_GameID
***
### GameKeys Table
- Columns
  - KeyID (PK, int, not null, identity)
  - GameID (FK, int, not null)
  - UserID (FK, int, not null)
  - KeyCode (uniqueidentifier, not null)
- Keys
  - PK_KeyID
  - FK_GameID (Games Table) Cascade Updates/Deletes
  - FK_UserID (Users Table) Cascade Updates/Deletes
***
### GameImages Table
- Columns
  - ImageID (PK, int, not null, identity)
  - GameID (FK, int, not null)
  - Url (varchar(288), not null)
- Keys
  - PK_ImageID
  - FK_GameID (Games Table) Cascade updates/deletes
***
### FeaturedGames Table
- Columns
  - GameID (FK, int, not null)
- Keys
  - FK_GameID (Games Table) Cascade updates/deletes
***
### Categories Table
- Columns
  - CategoryID (PK, int, not null, identity)
  - CategoryName (varchar(80), not null)
- Keys
  - PK_CategoryID
***
### Features Table
- Columns
  - FeatureID (PK, int, not null, identity)
  - FeatureName (varchar(80), not null)
- Keys
  - PK_FeatureID
***
### CategoryAssignments Table
- Columns
  - AssignmentID (PK, int, not null, identity)
  - GameID (FK, int, not null)
  - CategoryID (FK, int, not null)
- Keys
  - PK_AssignmentID
  - FK_GameID (Games Table) Cascade updates/deletes
  - FK_CategoryID (Categories Table) Cascade updates/deletes
***
### FeatureAssignments Table
- Columns
  - AssignmentID (PK, int, not null, identity)
  - GameID (FK, int, not null)
  - FeatureID (FK, int, not null)
- Keys
  - PK_AssignmentID
  - FK_GameID (Games Table) Cascade updates/deletes
  - FK_FeatureID (Categories Table) Cascade updates/deletes