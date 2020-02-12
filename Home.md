Welcome to the nvisibl wiki!

## Authentication

Base `/api/auth`

- [POST /register](https://github.com/ful-stackz/nvisibl/wiki/Authentication-Register)
- [POST /login](https://github.com/ful-stackz/nvisibl/wiki/Authentication-Login)
- [POST /renew-token](https://github.com/ful-stackz/nvisibl/wiki/Authentication-Renew-Token)

## Users

Base `/api/users`

### Main

- GET - get a list of users
- GET /{id} - get a specific user
- GET /{id}/friends - get a list of user's friends
- GET /{id}/chatrooms - get a list of chat rooms in which a user participates
- [GET /{id}/friend-requests](https://github.com/ful-stackz/nvisibl/wiki/Friend-Requests-Get) - get a list of a user's friend requests
- POST - create a new user
- POST /{id}/friends - add new friend to a user
- [POST /{id}/friend-requests](https://github.com/ful-stackz/nvisibl/wiki/Friend-Request-Create) - send a friend request
- [POST /{id}/friend-requests/{friend-request-id}](https://github.com/ful-stackz/nvisibl/wiki/Friend-Request-Answer) - answer a friend request (accept/reject)

## Chatrooms

Base `/api/chatrooms`

- GET /
- GET /{id}
- GET /{id}/messages
- POST /
- POST /{id}/users
- DELETE /{id}

## Messages

Base `/api/messages`

- POST /