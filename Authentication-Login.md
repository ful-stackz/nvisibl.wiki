## Description

This endpoint provides the functionality for obtaining an initial access token. The provided token is valid for 5 minutes. The token should be used for requesting a long-term one using the [/renew-token](https://github.com/ful-stackz/nvisibl/wiki/Authentication-Renew-Token) endpoint.

## URL

`/api/auth/login`

## Method

**POST**

## Query parameters

None.

## Request body

| Parameter | Type | Required | Description |
|:----------|:-----|:---------|:------------|
| `username` | string | required | Login username. |
| `password` | string | required | Login password. |

## Response

| Parameter | Type | Description |
|:----------|:-----|:------------|
| `auth.accessToken` | string | Access token. |
| `auth.createdAt` | string | A UTC date-time string, indicating when the token was created. For example, `"2020-02-12T10:00:00.0000000+01:00"`. |
| `auth.validBefore` | string | A UTC date-time string, indicating until when the token is valid. For example, `"2020-02-12T10:00:00.0000000+01:00"`. |
| `userId` | number | The ID of the user corresponding to the provided `username` and `password`. |

### Example response

```json
{
    "auth": {
        "accessToken": "string",
        "createdAt": "UTC date-time string",
        "validBefore": "UTC date-time string"
    },
    "userId": "number"
}
```