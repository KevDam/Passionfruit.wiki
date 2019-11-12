# Frontend Routes and Components
### The Component Hierarchy:
* `Root`
  * `App`
    * `NavBar`
    * (main component)
    * `Footer`

***
### Frontend Routes:
**These routes are defined in App. The relevant component(s) will be rendered between `NavBar` and `Footer`**

* `/` - Splash page
  * `Splash`
* `/login` - Login page
  * `SessionForm`
* `/signup` - Signup page
  * `SessionForm`
* `/profile` - View the logged in user's profile
* `/profile/edit` - Edit or add information to user's profile
* `/users/:userId` - View other user's profile
* `/users` - Browse other users
* `/conversations` - Index of all conversations
* `/conversations/:conversationId` - Lists all messages for a specific conversation
* `/passions` - Index of available passions, user can select their relevant interests
* `/passions/:passionId/events` - Index of available events nearby that pertain to the user's passions