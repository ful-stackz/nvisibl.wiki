## Description

This endpoint provides a list of friend requests that a specified user is part of.

## Method

**GET**

## URL

`/api/users/{id}/friend-requests`

## URL parameters

| Parameter | Type | Description |
|:----------|:-----|:------------|
| `id` | number | The ID of the user. |

## Query parameters

None.

## Request body

None.

## Request headers

| Header | Required | Value | Description |
|:-------|:---------|:------|:------------|
| `Authorization` | required | `Bearer [token]` | The `token` must be issued to the user whose id is specified.

## Response

| Parameter | Type | Description |
|:----------|:-----|:------------|
| `friendRequests` | `friendRequest[]` | An array containing all friend requests. |
| `friendRequest.id` | number | The ID of the invitation. |
| `friendRequest.sender` | object | The user who sent the request. |
| `friendRequest.sender.id` | number | - |
| `friendRequest.sender.username` | string | - |
| `friendRequest.receiver` | object | The user who received the request. |
| `friendRequest.receiver.id` | number | - |
| `friendRequest.receiver.username` | string | - |

### Example response

```js
{
    "friendRequests": [
        {
            "id": "number",
            "sender": {
                "id": "number",
                "username": "string"
            },
            "receiver": {
                "id": "number",
                "username": "string"
            }
        },
        ...
    ]
}
```