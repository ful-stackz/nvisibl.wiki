## Description

This endpoint provides functionality for requesting a long-term access token.

## Method

**POST**

## URL

`/api/auth/renew-token`

## Query parameters

None.

## Request body

| Parameter | Type | Required | Description |
|:----------|:-----|:---------|:------------|
| `username` | string | required | Login username. |

## Request headers

| Header | Required | Value | Description |
|:-------|:---------|:------|:------------|
| `Authorization` | required | `Bearer [token]` | The `token` can be any valid token, retrieved from [/login](https://github.com/ful-stackz/nvisibl/wiki/Authentication-Login) or [/renew-token](https://github.com/ful-stackz/nvisibl/wiki/Authentication-Renew-Token).

## Response

| Parameter | Type | Description |
|:----------|:-----|:------------|
| `accessToken` | string | An access token valid for 30 minutes. |
| `createdAt` | string | A UTC date-time string, indicating when the token was created. For example, `"2020-02-12T10:00:00.0000000+01:00"`. |
| `validBefore` | string | A UTC date-time string, indicating until when the token is valid. For example, `"2020-02-12T10:00:00.0000000+01:00"`. |
