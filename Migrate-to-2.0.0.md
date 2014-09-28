**Note: Version 2.0.0 was not released yet.**

Use this guide to migrate from 1.4.x to 2.0.0.

### Migration

Generate the new migration and apply it:

```bash
bundle exec rails generate bigbluebutton_rails:install 2.0.0 --migration-only
bundle exec rake db:migrate
```

### Locales

Copy the new locale file [config/locales/en.yml](https://github.com/mconf/bigbluebutton_rails/blob/v2.0.0/config/locales/en.yml) to your application replacing the old one.

### Dependencies

You don't need to require the dependencies in your Gemfile anymore, they are required by
the gem.

If you're not using these gems directly in your application, you can remove them from your `Gemfile`:

```ruby
gem 'strong_parameters' # Rails 4 includes it automatically
gem 'resque'
gem 'browser'
gem 'whenever' # not a dependency anymore
```

### Cron jobs

The dependency on the gem Whenever was removed. So the files it used can also be removed.

If not in use by your application, you can remove the files:

* `config/schedule.rb`

### Resque-scheduler

BigbluebuttonRails now uses [resque-scheduler](https://github.com/resque/resque-scheduler) instead of Whenever to schedule background jobs. You can start it with:

```
rake resque:scheduler
```

Make sure you read the documentation of this gem to learn more about it.