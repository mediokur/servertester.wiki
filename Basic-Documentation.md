# Purpose
To realize that I called this a server tester when I wanted to be more specific as a database connection tester. Right now it performs a basic function. It connects to an established MYSQL server/or Postgres coming later. Then it uses the faker library in python to generate a user-defined number of fake records and places them in the database to ensure the connection is good and to allow for connection testing in what would be the back end of an ETL pipeline. 

This will get worked on by me eventually to create a special test database, load it, read it and verify, and then delete the database so that connections can be verified and tested without having to worry about me forgetting and leaving in test databases filled with fake info. Here be a screenshot of how database ER diagram and what a run through the script produces before I DROP the database.

![database dr](https://user-images.githubusercontent.com/70727720/185267043-3b07b707-1ca4-4921-aa28-6c5828144afd.PNG)



And the results(some of them for one of my runs)...

![results](https://user-images.githubusercontent.com/70727720/185267155-8db29fa3-af7b-45fe-8d3d-db5187099557.PNG)


if we update this or finish it later remember that we have to preserve the ability to have duplicates in many of our fields since things like names, cities, etc. are likely going to have many many duplicates
