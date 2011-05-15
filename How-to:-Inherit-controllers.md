The process is the same whether you want to inheriting servers or rooms. This page shows an example for servers only.

* Create a controller that inherits `Bigbluebutton::ServersController`

    _app/controllers/custom_servers_controller.rb_

        class CustomServersController < Bigbluebutton::ServersController
        end

* Change your routes.rb to use the new controller:

    _config/routes.rb_

        bigbluebutton_routes :default, :controllers => { :servers => 'custom_servers' }

    See [routes](https://github.com/mconf/bigbluebutton_rails/blob/master/lib/bigbluebutton_rails/rails/routes.rb) for more information on how to customize your routes.

* Move bigbluebutton_rails views to the new path:

        mkdir app/views/custom_servers/
        mv app/views/bigbluebutton/servers/* app/views/custom_servers/
        rmdir app/views/bigbluebutton/servers/

    If you don't have the views yet, you can generate them with:

        rails generate bigbluebutton_rails:views
