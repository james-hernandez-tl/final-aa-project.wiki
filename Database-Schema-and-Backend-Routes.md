# Database Schema

![db](https://media.discordapp.net/attachments/934145502252003410/1128401394706165810/Screen_Shot_2023-07-11_at_2.30.59_PM.png?width=1882&height=1068)
## Users
> GET /api/users/ 
* Returns the information for all users

> GET /api/users/:id
* Returns the information for one user

## Sessions
> GET /api/auth/
* Returns the information for the logged in user

> POST /api/auth/signup
* Signs a new user up

> POST /api/auth/login
* Logs in a user

> DELETE /api/auth/
* Logs out a user

## Sets 
> GET /api/sets
* returns all sets

> Post /api/sets
* creates a new sets

> GET /api/sets/:setId
* get the information of one set

> PUT /api/sets/:setId
* edits the info of one set

> DELETE /api/sets/:setId
* deletes a set

## folders
> GET /api/folders/:userId
* returns all of a user's folders

> Post /api/folders
* creates a new folder

> GET /api/folder/:folderId
* get the information of a folder and their sets

> PUT /api/folders/:folderId
* edits the info of one folder

> DELETE /api/folders/:folderId
* deletes a set

> POST /api/folders/sets
* adds a set to folder

> DELETE /api/folders/sets/:setId
* removes a set from a folder

