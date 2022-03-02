The Photosite project describes the MVC (model-view-controller) based photo-sharing website using Ruby-on-Rails with SQLite database and deploying into an Amazon EC2 instance along with hosting the images on Amazon S3. This website provides photos of users with full name and date on which the photo was posted. The website also provides the comments on photos with date and name of the user who posted that comment. With the help of database connectivity the data is fetched from the database and posted it on the website. It is an easily navigable website.

Procedure:

* Create Photo-site Application using RubyMineIDE
* Create and use Docker container
* Deploy the Photo-site Application to the docker container
* Deploy the application using the Docker Container to an EC2 (AWS) instance

In the RubyMineIDE I have created 3 models they are, User, Photo and Comment. This will generate migration files for each model. The migration file is used to create tables in the database. Also we can load the data using the migration file. Then I have created two controllers they are photo_controller and user_controller. They act as mediator between models and views. The controllers will automatically create the views where we create the html.erb file that will implement the two URLs as shown below.

Following URLs are created:

localhost:3000/user/index - This page displays all the users
localhost:3000/photo/id - This page navigates and displays the photos of the selected user and along with the comments

The YouTube URL for Creating a ruby on rails application: photosite using RubyMine IDE is https://youtu.be/cavJ7an_Dpk

The YouTube URL for  creating Docker locally is https://youtu.be/fOoXu1tGZUk

The YouTube URL for Deploy the application using the Docker Container to an EC2 (AWS) instance is https://youtu.be/1jxtbbpmFks
