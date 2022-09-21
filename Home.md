## Welcome to the DWT wiki!

Here's a lite version of the ERD for the DJ Duggy app


User:
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - UserID (PK)
	
         - DJname/UserName

         - first name - string 

	 - last name - string

	 - email - email

	 - password - string

	 - IG -string unique

	 - Twitter - string unique

	 - city - string

	 - dj - boolean

	 - artist - boolean

	 - title - string 

         - photo - string 
	
	
Position:
	- UserID (FK)
	- UserTitle - string
	
Song:
	- SongID (PK)
	- audiofile
	- release Date
	- genre
	- author
	- title
	- userID (FK)

Genre:
	- songID (FK)
	- genre
	- (together are primary keys)

### pages
| name | assignee | link |
| ----------- | ----------- | ----------- |
| landing page | DeAndre
| register | Will
| login | Will |
| profile | Terrell
| upload | Terrell
| music feed | Will
|song page | Terrell |



https://www.djcity.com/

## ERD

### user

| column      | type |
| ----------- | ----------- |
| user_id      | varchar       |
| user_name   | varchar        |
| first_name | varchar |
| lastame | varchar |
| email| varchar | 


	
