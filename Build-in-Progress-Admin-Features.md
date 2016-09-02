Here are some "secret" Build in Progress features for admins.  

## Creating an admin users
First, to use these tools, you should create an admin user.  You can promote an existing user to admin through the console by setting the user's "admin" attribute to `true`, e.g.

`User.find(xx).update_attributes(:admin => true)`

## Dashboard
When you are logged in as an admin user, you can access the Dashboard page at `/dashboard`, which gives you information about newly registered users, newly created and updated projects, collections, and comments from the past 24 hours.  You will also get graphs of how user registration, project creation, step creation, and comments have changed over time since the creation of the app.

![alt text](https://github.com/LLK/Build-In-Progress-Website/blob/open_source/doc/images/dashboard.png)

## Featuring Projects
The homepage highlights four featured projects at the top of the page: 

![alt text](https://github.com/LLK/Build-In-Progress-Website/blob/open_source/doc/images/featured_projects.png)

In order to feature a project, identify the project in the rails console and then run the method `feature` on the project, e.g.,

`Project.find(xx).feature`

By default, the last uploaded image will be shown for a featured project.  If you want to manually set the "cover image" for the project, you can do so by setting the ID of the corresponding image under the project attribute ``cover_image``, e.g.

``Project.find(xx).update_attributes(:cover_image => 1)``

If you change your mind and want to unfeature a project, you can run the method `unfeature`, e.g.,

`Project.find(xx).unfeature`

For full documentation of these methods, look at the file **app/models/project.rb**

## Generating news items
The news section of the website is automatically generated from steps created in two different projects: the Build in Progress Website Project and the Build in Progress Mobile project (check out **app/views/home/news.html** for more info). I used these projects to share new features on the site by drawing from existing projects (rather than double posting).  When a new step is created within these projects and should be shared as a news item, I run the following:

``Step.find(xx).generate_news``

This generates a News item that by default uses the title of the step.  You need to manually set the description of the News item in the console:

``News.find(xx).update_attributes(:description => "")``

The description should be very short (< 10 words) and describe briefly what the change is.

Creating a news item does three things:

1) It creates a news item banner on the homepage to highlight a new feature

![alt text](https://github.com/LLK/Build-In-Progress-Website/blob/open_source/doc/images/homepage_news.png)

2) It puts the news item underneath the news section on the homepage

![alt text](https://github.com/LLK/Build-In-Progress-Website/blob/open_source/doc/images/homepage_short_news.png)

3) It creates a news item that appears on the news page (`/news`)

![alt text](https://github.com/LLK/Build-In-Progress-Website/blob/open_source/doc/images/news.png)