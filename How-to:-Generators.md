The basic installation of bigbluebutton_rails require you to use the following generator:

    rails generate bigbluebutton_rails:install

This generator will create a migration and a locale file in your application directories.
Take a look at the migration to see how the models used by bigbluebutton_rails look like.

All models, controllers and views used are embedded in the gem, but you can replace or extend them if you need to. There is one generator to help you with that:

      rails generate bigbluebutton_rails:views

It copies all bigbluebutton_rails views into your application, so you can customize them as you wish.

There is yet another generator that copies the public files (javascripts, images and stylesheets) used by bigbluebutton_rails:

      rails generate bigbluebutton_rails:public

For more information see the dependencies in the [README](https://github.com/mconf/bigbluebutton_rails/blob/master/README.rdoc).