Welcome to the nvisibl wiki!

## HTTP API
In this section you will find the documentation for working with the nvisibl HTTP API. 

**Note:** All routes described below are relative to `https://nvisibl.azurewebsites.net/api`.

### Authentication

 - [POST /auth/register](https://github.com/ful-stackz/nvisibl/wiki/Authentication-Register)
 - [POST /auth/login](https://github.com/ful-stackz/nvisibl/wiki/Authentication-Login)
 - [POST /auth/renew-token](https://github.com/ful-stackz/nvisibl/wiki/Authentication-Renew-Token)

### Users

 - GET /users - get a list of users
 - GET /users/{id} - get a specific user
 - POST /users - create a new user

### Friend requests

 - POST /friend-requests - send a friend request
 - POST /friend-requests/{id} - respond to a friend request (accept/reject)

### Chatrooms

 - GET /chatrooms - get the details for a list of chatrooms
 - GET /chatrooms/{id} - get the details of a specific chatroom
 - POST /chatrooms/ - create a new chatroom
 - POST /chatrooms/{id}/users - add a user to a chatroom

### Messages

- POST /messages - send a message