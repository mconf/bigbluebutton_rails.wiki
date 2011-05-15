The routes to bigbluebutton_rails can be generated with the helper `bigbluebutton_routes`. See the example below:

```ruby
bigbluebutton_routes :default

resources :users do
  bigbluebutton_routes :room_matchers
  resources :spaces do
    bigbluebutton_routes :room_matchers
  end
end
```

The first line generates the default routes. You need to call it at least once to generate the following routes:

```ruby
bigbluebutton_routes :default
```

It generates routes scoped with "bigbluebutton". These routes look like:

    /bigbluebutton/servers
    /bigbluebutton/servers/1/rooms/2
    /bigbluebutton/servers/2/rooms/3/join

You can customize the scope name and also make the routes point to custom controllers.

```ruby
bigbluebutton_routes :default, :scope => 'webconference', :controllers => { :servers => 'custom_servers', :rooms => 'custom_rooms' }
bigbluebutton_routes :default, :scope => '' # to remove the scope
```

If you customize the controllers as in the first line in the example above, be aware that every route generated with `bigbluebutton_routes` after this will use these controllers!

You may also want shorter routes to access conference rooms. For that, use the option `room_matchers`:

```ruby
bigbluebutton_routes :room_matchers
```

It creates routes to the actions used to access the conference room: "show", "join", "auth", "running", "end", and "invite".
So you can allow access to webconference rooms using URLs such as:

    http://myserver.com/user-10/room-5/join
    http://myserver.com/zaphod/public-room/join

Obs: bigbluebutton_rails does not allows the room access using IDs such as "room-5" or "public-room" yet, but soon you it will.

For more information, see the documentation in the file [routes.rb](https://github.com/mconf/bigbluebutton_rails/blob/master/lib/bigbluebutton_rails/rails/routes.rb) (that can also be seen at [rubydoc](http://rubydoc.info/gems/bigbluebutton_rails/0.0.3/ActionDispatch/Routing/Mapper))
.
