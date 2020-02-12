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
| `friendRequest.userId` | number | The ID of the user to whom the invitation is sent. |

### Example response

```js
{
    "friendRequests": [
        { "userId": "number" },
        ...
    ]
}
```