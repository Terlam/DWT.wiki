## Welcome to the DWT wiki!

Here's a lite version of the ERD for the DJ Duggy app


User:
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - UserID (PK)
	
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - DJname/UserName
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - first name - string 

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - last name - string

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - email - email

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - password - string

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - IG -string unique

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Twitter - string unique

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - city - string

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - dj - boolean

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - artist - boolean

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - title - string 

	
	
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
	
