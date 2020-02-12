Welcome to the nvisibl wiki!

## Authentication

Base `/api/auth`

- [POST /register](https://github.com/ful-stackz/nvisibl/wiki/Authentication-Register)
- [POST /login](https://github.com/ful-stackz/nvisibl/wiki/Authentication-Login)
- [POST /renew-token](https://github.com/ful-stackz/nvisibl/wiki/Authentication-Renew-Token)

## Users

Base `/api/users`

- GET /
- GET /{id}
- GET /{id}/friends
- GET /{id}/chatrooms
- POST /
- POST /{id}/friends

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