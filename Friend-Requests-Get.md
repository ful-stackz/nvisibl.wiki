## Description

This endpoint provides a list of friend requests sent by a specified user.

## Method

**GET**

## URL

`/api/users/{id}/friend-requests`

## URL parameters

| Parameter | Type | Description |
|:----------|:-----|:------------|
| `id` | number | The ID of the user who owns the requests. |

## Query parameters

None.

## Request body

None.

## Request headers

| Header | Required | Value | Description |
|:-------|:---------|:------|:------------|
| `Authorization` | required | `Bearer [token]` | The `token` must be issued to the user who owns the friend requests.

## Response

| Parameter | Type | Description |
|:----------|:-----|:------------|
| `friendRequests` | `friendRequest[]` | An array containing all friend requests. |
| `friendRequest.id` | number | The ID of the invitation. |
| `friendRequest.user` | object | The user to whom the invitation was sent. |
| `friendRequest.user.id` | number | The ID of the user to whom the invitation was sent. |
| `friendRequest.user.username` | string | The username of the user to whom the invitation was sent. |

### Example response

```js
{
    "friendRequests": [
        {
            "id": "number",
            "user": {
                "id": "number",
                "username": "string"
            }
        },
        ...
    ]
}
```