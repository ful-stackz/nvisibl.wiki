## Description

This endpoint allows sending a friend request to a specified user.

## Method

**POST**

## URL

`/api/users/{id}/friend-requests`

## URL parameters

| Parameter | Type | Description |
|:----------|:-----|:------------|
| `id` | number | The ID of the user who will receive the friend request. |

## Query parameters

None.

## Request body

| Parameter | Type | Required | Description |
|:----------|:-----|:---------|:------------|
| `senderId` | number | required | The ID of the user sending the friend request. |

## Request headers

| Header | Required | Value | Description |
|:-------|:---------|:------|:------------|
| `Authorization` | required | `Bearer [token]` | The `token` must be issued to the user sending the friend request.

## Response

| Parameter | Type | Description |
|:----------|:-----|:------------|
| `id` | number | The ID of the newly created friend request. |
| `user.id` | number | The ID of the user to whom the friend request was sent. |
| `user.username` | string | The username of the user to whom the friend request was sent. |

### Example response

```js
{
    "id": "number",
    "user": {
        "id": "number",
        "username": "string"
    }
}
```