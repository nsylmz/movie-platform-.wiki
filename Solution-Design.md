# Business Assumptions
## 1.	Platform Assumptions
-	C-Movie application will integrate with IMDB, Rotten Tomatoes, Movies.com, Allmovie.com and Letterboxd.com platforms.
-	Each platform will generate bulk data in csv format every 1 hours.
-	There will be no rate limit for calling their rest api
## 2.	FTP Assumptions
-	FTP will be used for bulk data. 
-	FTP file will be csv format with headers line.
-	C-movie application will retrieve CSV file from platform's ftp server.
-	FTP file will be used for initial data.
-	FTP job will be triggered every 1 hours for renewing the existing movies ratings or updating movie title or genres that are changed(delta).
## 3.	Rest API Assumptions
-	Rest API will be used for newly added movies. 
-	C-movie application will call platform's rest APIs on every one minute. That will provide c-movie app up to date.
-	Each platform has unique internal identifier which is long and incremental.
-	C-movie application has last retrieved identifier from previous executed job and the last known identifier will be used while querying platform's Rest API bigger than last retrieved identifier.
## 4.	User role Assumptions
There will be 3 different roles in the system
-	**System Admin:** can update movie data manually via admin panel
-	**Guest:** can search and view movies
-	**Premium user:** can filter platforms and can create new c-rating algorithm
## 5.	System Admin User Functionality Assumptions
-	System admin can list movies 
-	System admin can see movie details
-	System admin can change reliable platform of a movie
-	System admin can disable auto assign reliable platform logic for a movie
-	System admin can disable movie and end-users can’t find the movie
## 6.	Guest User Functionality Assumptions
-	Guest can add a movie as favourite 
-	Guest can list favourite movies
-	Guest can search movies by title, genre and title, genre and c-rating, or c-rating
-	Guest can open details of a movie 
## 7.	Premium User Functionality Assumptions
-	Premium user can create c-rating algorithm 
-	Premium user can see saved c-rating algorithm 
-	Premium user can delete c-rating algorithm 

# Problems & Solutions

_**Problem:**_  Determining reliable platform for each movie

_**Solution:**_ In our case study, each movie has reliable platform to determine c-movie's title(s) and genre(s). We can solve this problem within three ways;
1.	Each platform has trusted/reliable genres
* C-movie has pre-defined genre types
* On initial state, pre-defined genres will be assigned to the platforms as a reliable one.
* All platforms have popularity score in c-movie application according to google trends. Popularity score will help c-movie app to determine reliable platform. For example;
  *	Let's say movie X has two genres Comedy and Drama. Comedy is one of IMDB's reliable genre and Drama is one of Rotten Tomatoes's reliable genre. In that time, we will check the platform's popularity score in order to determine which platform will be reliable for the movie X. 
  *	Let's assume movie Y has Drama, Documentary genres in Rotten Tomatoes and where IMDB describe same movie as Biography	and Mystery. In that time, we will collect all genres and movie Y has Drama, Documentary, Biography and Mystery. Assuming, each platform has two reliable genres. Again, the reliable platform will be determined by platform popularity score.
  *	Reliable platform information will be stored in c-movie record on database. This could be changed because c-movie can't get the movie data in same time from all platforms. For example, if we retrieve a movie from IMDB first and c-movie application has to accept IMDB is reliable one. When c-movie application gets data from Rotten Tomotoes for this movie, c-movie recalculates the reliable platform.
  *	System admin can change manually reliable platform and can disable genre based automatic reliable platform logic.
2.	Pre-determined reliable platform for each movie
*	On initial state, c-movie knows which platform reliable for a movie.
*	If there is a new release movie, c-movie application will assign reliable platform from first data provider.
*	System admin can change manually reliable platform.
3.	Based on voter count
*	Each platform will provide ratings with voterCount. 
*	If a platform highest voterCount than the others, will be assigned as reliable platform for the movie.
*	While getting movie data from platforms on each time, we will re-check voterCount and re-determine the reliable platform.
*	System admin can change manually reliable platform and can disable voterCount based automatic reliable platform logic.

Third one is more straight forward and provides more quality data. Hence, voter count based calculation will be used for determining reliable platform. Here are the reasons:
1. 	There is no initial state work
2. 	Ease to adapt to real world conditions
3. 	More voter count means more people checked and reviewed the movie data. In other words, there is a less risk for containing incorrect information in the movie data.

***

_**Problem:**_  Matching same movies in different platforms

_**Solution:**_ 
1.	In real world, there is unique number which is ISAN(the international standard audiovisual number), for each movie. ISAN could be used for matching same movies in different platform while aggregating movies data. 
2.	Platforms isn't using ISAN according to their API documentation. Instead of using ISAN, movie matching can be obtainable by multi fields of a movie data such as original movie poster name and director name of movie must be same in order to match movies from different platforms.
		C-movie application design will assume all platform will send ISAN and ISN will be used for solving matching problem. Second solution could be used but there may still cause mismatch problem because director names and original movie poster name could be different in platforms. To solve that, manual match process must be done by system admin on admin panel.

***

_**Problem:**_  Handling not standardised genres between platforms.

_**Solution:**_ C-rating is normalised total movie rating which contains three categories performance, screenplay, and soundtrack. To calculate c-rating properly, all platforms have to provide three categories. C-movies can handle different category names from different platforms. For example, soundtrack category can be named as music or screenplay can be named as scenario or playbook. 

***

_**Problem:**_  Search All Movies Between given score interval for premium user

_**Solution:**_ C-movie application provides premium user with personalized c-rating algorithm. That means there won’t be any persisted data in database for search. This is most critical problem in C-Movie business problem. 

If we pre-calculate on each move update, that will cause huge amount of update in database

If we use calculated fields, that will cause performance problems in big number of records. For example, let’s assume c-movie database has one million records. While searching movies by rating interval, the database will calculate one million fields and then it will try to filter without any indexing mechanism. Not a good solution for most of databases.

In this point, ElasticSearch comes into play and solve the problem. ElasticSearch has scoring mechanism (FunctionScoreQueryBuilder) which can add weights to document fields. Queries will be prepared programmatically on runtime with spring data. The weights will be set according to premium user rating config while query is prepared programmatically. If a premium user excludes a partner platform, the query will not include excluded platform rating fields while preparing programmatically. More details are explained in the “Elastic Search Database Design” picture.




# Architectural Design Diagram
![Architectural Design](https://github.com/nsylmz/movie-platform-/blob/main/Architectural%20Design.png)

***

# Partner Platform Data Feed Business Flow
![Partner Platform Data Feed Business Flow](https://github.com/nsylmz/movie-platform-/blob/main/Partner%20Platform%20Data%20Feed%20Business%20Flow.png)

***

# Movie Search Business Flow
![Movie Search Business Flow](https://github.com/nsylmz/movie-platform-/blob/main/Movie%20Search%20Business%20Flow.png)

***

# Elastic Search Database Design
![Elastic Search Database Design](https://github.com/nsylmz/movie-platform-/blob/main/Elastic%20Search%20Database%20Design.png)