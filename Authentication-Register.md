## Description

This endpoint provides functionality for registering a user into the nvisibl database.

## URL

`/api/auth/register`

## Method

**POST**

## Query parameters

None.

## Request body

| Parameter | Type | Required | Description |
|:----------|:-----|:---------|:------------|
| `username` | string | required | Must be unique, longer than 3 and less than 50 characters long. |
| `password` | string | required | Must contain at least 6 characters. At least 1 lowercase, 1 uppercase and one numeric characters. |

## Response

`HTTP/200`