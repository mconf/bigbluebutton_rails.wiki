BigbluebuttonRails uses the method `bigbluebutton_user` to get the current user. This method by default returns `current_user`, a method that should be implemented by the user. In case you're integrating your application with Devise, the `current_user` is already implemented by Devise, so you won't need to do anything to inform BigbluebuttonRails about the current user.

To set up authentication in the BigbluebuttonRails controllers, first learn [[How to: Inherit controllers]]. Then enable authentication in your custom controllers with:

```ruby
class CustomServersController < Bigbluebutton::ServersController
  before_filter :authenticate_user!
end

class CustomRoomsController < Bigbluebutton::RoomsController
  before_filter :authenticate_user!
end
```

For rooms, you might want to allow anonymous users to join conferences, so you can't block every actions. You need to grant anonymous access at least to the actions: `invite`, `join`, `auth`, and `running` (not required, but recommended).

