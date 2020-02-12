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
| `id` | number | The ID of the invitation. |
| `sender` | object | The user who sent the request. |
| `sender.id` | number | - |
| `sender.username` | string | - |
| `receiver` | object | The user who received the request. |
| `receiver.id` | number | - |
| `receiver.username` | string | - |

### Example response

```js
[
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
```