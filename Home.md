Build in Progress is built on Ruby on Rails and was hosted on [Heroku](heroku.com).  This documentation will outline how to get a version of Build in Progress up and running locally and parameters to set up the web application on Heroku.

Build in Progress relies on the following libraries and resources:

* [Devise](https://github.com/plataformatec/devise) - for user authentication
* [Redis](https://github.com/redis/redis-rb) - for background tasks
* [Sidekiq](https://github.com/mperham/sidekiq) - for background tasks
* [FFMPEG](https://ffmpeg.org/) - for video and image processing
* [AWS S3](https://aws.amazon.com/s3/) - for storing assets
* [Google Omniauth](https://github.com/zquestz/omniauth-google-oauth2) - for enabling Google Login
* [Sunspot Solr](https://github.com/sunspot/sunspot) - for search

If you are interested in creating your own instance of Build in Progress, please follow the instructions described in [Running Locally](https://github.com/LLK/Build-In-Progress-Website/wiki/Running-Locally) first.  If you would like to host the app on Heroku, you can find instructions for how to do so on [Running on Heroku](https://github.com/LLK/Build-In-Progress-Website/wiki/Running-on-Heroku)

For a description of some of the admin features on Build in Progress, refer to [Build in Progress Admin Features](https://github.com/LLK/Build-In-Progress-Website/wiki/Build-in-Progress-Admin-Features).