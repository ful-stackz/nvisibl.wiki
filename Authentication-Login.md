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
| `accessToken` | string | A short-lived access token to be used for requesting a long-term one. |
| `userId` | number | The ID of the user corresponding to the provided `username` and `password`. |
