Build in Progress was hosted on Heroku.  Follow the instructions here to set up your app on Heroku: 

[Create Heroku App](https://devcenter.heroku.com/articles/creating-apps)

You will need the following Heroku add-ons.

* **[Heroku Postgres](https://elements.heroku.com/addons/heroku-postgresql)** (for your database)
* **[Redis To Go](https://elements.heroku.com/addons/redistogo)** (for sidekiq background tasks like image uploading, notification mailers, etc.)
* **[Websolr](https://elements.heroku.com/addons/websolr)** (for search functionality)

Here are the configuration settings I have for the Build in Progress Heroku app:

```
BUILDPACK_URL:              https://github.com/ddollar/heroku-buildpack-multi
DATABASE_URL:               (automatically set by postgres add-on)
LD_LIBRARY_PATH:            vendor/libfaac/lib:vendor/libvpx/lib:vendor/ffmpeg/lib:vendor/x264/lib:vendor/ffmpegthumbnailer/lib:/usr/local/lib
PATH:                       bin:vendor/libfaac/bin:vendor/x264/bin:vendor/libvpx/bin:vendor/ffmpeg/bin:vendor/ffmpegthumbnailer/bin:vendor/bundle/ruby/1.9.1/bin:vendor/exiftool-9.40/bin:/usr/local/bin:/usr/bin:/bin
REDISTOGO_URL:              (automatically set by redis add-on)
REDIS_PROVIDER:             (automatically set by redis add-on)
TZ:                         America/New_York
WEBSOLR_URL:                (automatically set by websolr add-on)
WEB_CONCURRENCY:            2
WEB_CONCURRENT:             3
```

***

I found this Redis calculator to be helpful to ensure you don't go over your max number of connections with Redis:
[Heroku Redis calculator](http://manuelvanrijn.nl/sidekiq-heroku-redis-calc/)