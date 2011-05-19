To control who can join a room, override the method `bigbluebutton_role(room)` in your `application_controller.rb`. The default implementation can be seen in [controller_methods.rb](https://github.com/mconf/bigbluebutton_rails/blob/master/lib/bigbluebutton_rails/controller_methods.rb) and is very simple, so you _really should_ implement your own method.

In this method, it can be useful to use `owner_type` and `owner_id` to check who is the owner of the room and `private` to check if the room is private or public. By default, a room has _no owner_ (both `owner_type` and `owner_id` are nil) and is _public_ (`private` is set to false).

Here's an example for an application where rooms can belong to users:

```ruby
  def bigbluebutton_role(room)
    unless bigbluebutton_user.nil?           # there's a logged user
      if room.owner_type == "User"           # the room belongs to a user
        if room.owner.id == current_user.id
          :moderator                         # join as moderator if current_user is the room owner
        else                                 # the current_user is not the owner
          if room.private
            nil                              # ask for a password if the room is private
          else
            :attendee                        # join as attendee if the room is public
          end
        end
      end
    else
      nil                                    # ask for a password for anonymous users
    end
  end
```

Note that this only allows you to control if the current user can _join_ a room or not. If you need to control the access to controller actions (show, edit, destroy, etc.) you should check [[How to: Inherit controllers]].