# Slap Routes

## Frontend Routes
* ```/login```
* ```/signup```
* ```/channels/:channelId``` - channel show
* ```/channels/new``` - channel create

## API Endpoints

### Users
* ```POST api/users``` - sign up

### Channels
* ```GET api/channels/:id``` - show the current channel
* ```POST api/channels``` - create a channel

### Messages
* ```GET api/messages/:channel_id``` - show all the messages for a channel
* ```POST api/messages``` - create a message
* ```GET api/messages/:message_id``` - show a message
* ```EDIT api/messages/:message_id``` - edit a message
* ```DELETE api/messages``` - delete a message

