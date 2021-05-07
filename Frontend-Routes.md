<a name="top"></a>
[Home](https://github.com/tfraczak/accord/wiki/) | [MVP-List](https://github.com/tfraczak/accord/wiki/MVP-List) | [Schema](https://github.com/tfraczak/accord/wiki/Schema) | [Sample State](https://github.com/tfraczak/accord/wiki/Sample-State) | [Backend Routes](https://github.com/tfraczak/accord/wiki/Backend-Routes) | Frontend Routes

---

# Frontend Routes

*TABLE OF CONTENTS*

[`Root`](#root)

[`Logged Out`](#logged-out)
  * [`/`](#landing)
  * [`/login`](#login)
  * [`/register`](#register)

[`Logging In`](#logging-in)
  * [`/app`](#app)

[`Logged In`](#logged-in)
  * [`Profile`](#profile)
  * [`Server`/`Channel`](#server)

[`Modals`](#modals)

---

## Organization for Frontend Components

### `Root` <a name="root"></a>
* `App`
  * `[Main component]`

[Top](#top)

---

The following routes will be defined in the `App` Component, and will render the components as the `[Main Component]` in the above org tree.

## If not logged in <a name="logged-out"></a>

### `/` <a name="landing"></a>
* `SplashContent`
  * `Header`
     * `HeaderLogo`
     * `HeaderNav`
     * `HeaderLogin`
  * `MainIntroSection`
  * `AdditionalInfo1`
  * `AdditionalInfo2`
  * `AdditionalInfo3`
  * `AdditionalInfo4`
  * `SignUpButton`
  * `Footer`
     * `SocialNav`
     * `...otherNavs`

### `/login` <a name="login"></a>
* `LoginForm`
* `...otherStylingContent`

### `/register` <a name="register"></a>
* `RegisterForm`
* `...otherStylingContent`

*NOTES*
* `SocialNav` and `...otherNavs` will contain links to my GitHub/LinkedIn and other information info about me, similar to a resumé.
* `...otherStylingContent` will be added content to mimic Discord's overall look and feel.
* Upon logging out, redirect user to `/login`.

[Top](#top)

---

## When logging in with an existing account <a name="logging-in"></a>

### `/app` <a name="app"></a>
* `LoadingContent`

*NOTES*
* `LoadingContent` will be a Component responsible for showing some sort of "loading" graphic while it fetches all the necessary data.

[Top](#top)

---

## When logged in <a name="logged-in"></a>

### `/channels/@me` <a name="profile"></a>
* `SearchOwnData`
* `ProfileHeader`
  * `Relationships`
  * `Toolbar`
* `ServersSidebar`
* `FocusSidebar`
  * `DirectConversations`
* `MainFocus`
  * `DirectChat`/`RelationshipsInfo`/`AddFriendForm`
    * (if `DirectChat`) => `Messages`
      * `Message`
    * (if `RelationshipInfo`) => 'UsersList'
      * `Friend`/`BlockedUser`
* `FocusMembersInfo`
* `CurrentUser`
  * `CurrentUserInfo`
  * `CurrentUserSettings`
* `MessageForm`

*NOTES*
* `SearchOwnData` - Triggers `SearchOwnData` modal.
* `Relationships` - Can check online friends, all friends, pending friend requests, blocked users, and add friend button.
  * Add friend button brings up the `AddFriendForm` on the `MainFocus`
* `Toolbar` - Can start a new direct message by searching and/or selecting friends, check new activity in all of the servers, channels, and direct messages the current user belongs to. BONUS: "Help" opens a new page to a support page.
* `ServerSidebar` - Has current user's profile page, all of the servers the current user belongs to, add a new server option, and (BONUS) explore public servers option. Right-clicking makes a dropdown menu appear with sever settings as an option and "leave server".
* `FocusSideBar` - Contains all of the direct message conversations of the current user.
* `MainFocus` - Renders the `DirectChat` with `MessageForm`, `RelationshipsInfo` by clicking on one of the tabs in `RelationshipsHeader`, or `AddFriendForm` when clicking on the "add friend" button in `RelationshipsHeader`.
  * Any rendered messages will appear newest at the bottom, and older as the user scrolls up.
* `FocusMemberInfo` - Renders which friends are currently online. BONUS: Also render what they are currently doing if they have it allowed in settings.
* `CurrentUser` - Displays the current user's basic info: avatar, online status, username, and username_id.
* `CurrentUserToolbar` - Has (BONUS) voice settings, and gear icon triggers `UserSettings` modal.
* `MessageForm` - Only renders when there is an active chat in the `MainFocus`.

[Top](#top)

`/channels/:server_id` OR `/channels/:server_id/:channel_id` <a name="server"></a>
* `CurrentServer`
* `InfoHeader`
  * `CurrentTextChannel`
  * `Toolbar`
    * BONUS: `SearchServer`
* `ServersSidebar`
* `FocusSidebar`
  * `ServerChannels`
* `MainFocus`
  * `ChannelChat`
    * `Messages`
      * `Message`
* `FocusMembersInfo`
* `CurrentUser`
  * `CurrentUserInfo`
  * `CurrentUserToolbar`
* `MessageForm`

*NOTES*
* `CurrentServer` - Displays current server name and with a clickable dropdown menu for server settings.
* If a logged-in user navigates to `/channels/:server_id` by altering the URL, show the Components above with that particular server and showing the first text channel listed in `ServerChannels` in the `MainFocus` component.
* `Toolbar` in this view has additional features: muting channel, pinned messages, `FocusMembersInfo` toggle, and `SearchServer` search bar.
* `MainFocus` renders the current channel that is selected from `ServerChannels`
* `FocusMembersInfo` - Displays a list of server members who have access to the current channel.

[Top](#top)

Modals: <a name="modals"></a>
* `CreateFirstServer` - `/channels/@me` after a successful sign-up.
* `CreateAServer` - Can be clicked and displayed at any path except `/`, `/login`, `/register`, and `/app`.
* `UserSettings` - Can be clicked and displayed at any path except `/`, `/login`, `/register`, and `/app`.
  * Has options to edit the current user's info or log out.
* `ServerSettings` - Can be clicked and displayed at any path except `/`, `/login`, `/register`, and `/app`.
  * Has options to edit the clicked server's info: Overview, Roles, Members, Invites, Bans
* `UserProfile` - When a user's "Profile" button is clicked, shows that user's profile.
* BONUS: `SearchOwnDataModal` - Searches the current user's joined servers, joined channels, direct messages, and friends.

[Top](#top)


