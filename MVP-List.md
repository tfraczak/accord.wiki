[Home](https://github.com/tfraczak/accord/wiki/) | MVP-List | [Schema](https://github.com/tfraczak/accord/wiki/Schema) | [Sample State](https://github.com/tfraczak/accord/wiki/Sample-State) | [Backend Routes](https://github.com/tfraczak/accord/wiki/Backend-Routes) | [Frontend Routes](https://github.com/tfraczak/accord/wiki/Frontend-Routes)
# **MVP List**
*Accord is a clone of Discord - a voice, video and text communication service allowing users to connect with each other.*
### 1. Hosting on Heroku (0.5 days)
### 2. Splash/Authentication (1 day)
* Landing page for the root route will have differing views for current state of the user (logged in vs logged out).
* User will be able to sign up for new account, log-in to existing account, and lot out from their current session.
* User can use a demo account to log in with full access to the site instead of creating a new account.
* Upon sign up, users will be prompted to update their profile fields which can be also updated at some time in the future.
* If invalid inputs are provided at any point during log-in  or sign-up, appropriate error messages will be displayed. These will be cleared upon navigating away from the form's page.
* User will not be able to use Accord's services (communications like voice, video, or text, and any other feature associated with these communication services) without being logged in.
### 3. Servers (1.5 days)
* Users can create, join, or leave servers.
* Server owners can delete servers.
* Users can pass ownership of a server.
* User can set their own custom handles on each server.
### 4. Channels within Servers & Server Admins (1.5 days)
* Server will have many channels.
* Each channel contains its own message history.
* Server owners can create new channels, and update/delete existing ones.
### 5. Live Chat via WebSockets (3 days)
* Server members can post messages to a server in real-time.
* Messages are stored in the database upon a successfully saved submission.
* Messages are displayed in real-time for all server members upon a successful database entry.
### 6. Live Chat Direct Messaging via Private Servers (2 days)
* A user can directly message another user with the use of private messages.
* Messages will also be recorded to a database and displayed in real-time.
* Can set up direct group messages.
### 7. README (0.5 days)

***

### BONUS FEATURES

🔴 Users can add/remove friends and block other users.  
🔴 Mention other users in a message.  
🔴 Mentioned messages get listed/rendered to the user's inbox.  
🔴 Mentioned messages trigger notifications on server buttons and channels with the message highlighted in chat.  
🔴 Mutual friends and servers listed on friend's profile.  
🔴 Additional server roles.  
🔴 Add private channels and view restrictions based on roles.  
🔴 GIFs and emojis in messages.  
🔴 Search bars in user's profile, and each server.  
🟢 Available Server CRUD implements WebSockets  
🟢 Available Channel CRUD implements WebSockets  
🟢 Users can invite other users to a server via a URL token either as the standalone token or in the URL path.  
🔴 Voice chat.  

---
