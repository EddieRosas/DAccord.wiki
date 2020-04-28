* `Root`
  * `App`
    * `Main`

The following routes, defined in `App`, will render the main component and any nested components.

* `/`
  * `Splash`
* `/login`
  * `LogInForm`
* `/signup`
  * `SignUpForm`

* `/channels/@me`
  * `ServerIndex`
    * `ServerIndexItem`
  * `FriendIndex`
    * `FriendIndexItem`
  * `CurrentUserDisplay` 

* `/channels/@me/friendId`
  * `ServerIndex`
    * `ServerIndexItem`
  * `FriendIndex`
    * `FriendIndexItem`
  * `DirectMessageIndex`
    * `DirectMessageIndexItem`
  * `CurrentUserDisplay`

* `/channels/:serverId/:channelId`
  * `ServerIndex`
    * `ServerIndexItem`
  * `ChannelIndex`
    * `ChannelIndexItem`
  * `ChannelMessageIndex`
    * `ChannelMessageIndexItem`
  * `ServerMemberIndex`
    * `ServerMemberIndexItem`
  * `CurrentUserDisplay`