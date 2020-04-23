# Bot setup
### With Administrator permission
Simply add the bot and use the [Commands](https://github.com/condolent/channel-guardian/wiki/Commands).

### Without Administrator permission
You can use the bot without Administrator permissions, however you will need to do some more setups.  
Channel Guardian needs a few permissions. These permissions are listed below.

1. Create a role named `Channel Guardian`
2. Grant the required [server permissions](#Required-server-permissions) to that role.
3. Assign the bot to the new role.
4. Grant the role the required [channel permissions](#Required-channel-permissions) in the channel(s) you wish to password protect.
5. Done!

#### Required server permissions
* Manage Server
* Manage Roles
* Manage Channels
* Change Nickname
* Read Text Channels & See Voice Channels
* Send Messages
* Read Message History
* Connect

#### Required channel permissions
* Manage Channel
* Manage Permissions
* Read Messages

---

## How to setup the dev environment 
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/condolent/channel-guardian)](https://github.com/condolent/channel-guardian/releases/latest)

1. Start by downloading the latest release of Channel Guardian by clicking the shield above.
2. Create a file named `bot.properties` inside the `/resources/` folder and add the following:
```properties
token=yourtoken
db.host=hostip
db.name=database
db.user=username
db.pass=password
```
3. Replace the above values with yours.
4. Edit, build and test!

---

#### Note
Remember that it is **not** allowed to re-distribute the bot after changes have been made. The purpose of this repository is to give developers opportunity to create more features and add them to a pull request.