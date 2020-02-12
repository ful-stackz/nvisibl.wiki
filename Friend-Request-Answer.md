## Description

This endpoint provides a functionality for answering a friend request by accepting or rejecting it.

## Method

**POST**

## URL

`/api/users/{id}/friend-requests/{friend-request-id}`

## URL parameters

| Parameter | Type | Description |
|:----------|:-----|:------------|
| `id` | number | The ID of the user who **received** the friend request. |
| `friend-request-id` | number | The ID of the friend request. |

## Query parameters

None.

## Request body

| Parameter | Type | Required | Description |
|:----------|:-----|:---------|:------------|
| `accept` | boolean | required | Indicates whether the user accepts or rejects the friend request. |

## Request headers

| Header | Required | Value | Description |
|:-------|:---------|:------|:------------|
| `Authorization` | required | `Bearer [token]` | The `token` must be issued to the user who received the friend request.

## Response

`HTTP/200`