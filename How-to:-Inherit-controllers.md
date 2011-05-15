The process is the same whether you want to inheriting servers or rooms. This page shows an example for servers only.

At first, create a controller that inherits `Bigbluebutton::ServersController`. In `app/controllers/custom_servers_controller.rb`:

```ruby
class CustomServersController < Bigbluebutton::ServersController
end
```

Change your `routes.rb` to use the new controller:

```ruby
bigbluebutton_routes :default, :controllers => { :servers => 'custom_servers' }
```

See [routes](https://github.com/mconf/bigbluebutton_rails/blob/master/lib/bigbluebutton_rails/rails/routes.rb) for more information on how to customize your routes.

The views for this controller should be at `app/views/custom_servers/`, so you need to move BigbluebuttonRails views to this path:

    mkdir app/views/custom_servers/
    mv app/views/bigbluebutton/servers/* app/views/custom_servers/
    rmdir app/views/bigbluebutton/servers/

If you don't have the BigbluebuttonRails views in your application yet, you can generate them with:

    rails generate bigbluebutton_rails:views
