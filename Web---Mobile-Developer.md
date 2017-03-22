## General

- [Api Auth](#api-auth)
- [User Auth](#user-auth)
    - [Get Access Token](#get-access-token)
    - [Use Access Token](#use-access-token)
- [Http Responses](#http-response-codes)
- [Endpoints](#endpoints)
    - [User](#user-endpoints)
    - [Device](#user-devices)

Api is live on: `http://api-startup.yedincisenol.com/` and default version is `v1.0/`.

Every request send `http://api-startup.yedincisenol.com/v1.0/` expect `oauth` requests.
Oauth (Token) request endpoint is `http://api-startup.yedincisenol.com/oauth/token`

## Api Auth

For access Api you need know client credential
`client-id` and `client-secret`. You can obtain these from your Api developer.

For sent `POST` or `PUT` default `Content-Type` is `application/x-www-form-urlencoded`

Example headers:
```
client-id : 1
client-secret : BiFQ0IhXW1pNAhBZFOYGOdQ4i90XMTZ34tfoZE6a
Content-Type : application/x-www-form-urlencoded
```

## User Auth

For user auth you need users Access Token with required Token scope.

### Get access token

`POST` `oauth/token`

Example:
```
username:o@yedincisenol.com
password:123456
grant_type:password
client_id:1
client_secret:BiFQ0IhXW1pNAhBZFOYGOdQ4i90XMTZ34tfoZE6a
scope:*
```

For use `grant_type:password` you must sure your client is [Password Client](https://laravel.com/docs/5.3/passport#password-grant-tokens).
Only password client use `password` type grant.

For more information please visit [Laravel Passport](https://laravel.com/docs/5.3/passport#introduction) page

### Use access token

For access endpoints protected with users token you need `Authorization` header.

`Authorization` runs with `Bearer` algorithm.

Example header:
```
Authorization : Bearer AccessToken
Authorization : Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6IjQ1MGE4MTg3MDI2NjZhOGZhYjY5MDdkZWE5ODM0ZTdlNjA3ZTU3OTZkYzVjOTcwZWNmNjFlZjA0MTRjMDNhNjk4ZTA5MjFjOWYxODE2Zjc1In0.eyJhdWQiOiIxIiwianRpIjoiNDUwYTgxODcwMjY2NmE4ZmFiNjkwN2RlYTk4MzRlN2U2MDdlNTc5NmRjNWM5NzBlY2Y2MWVmMDQxNGMwM2E2OThlMDkyMWM5ZjE4MTZmNzUiLCJpYXQiOjE0ODk1NDI1NzAsIm5iZiI6MTQ4OTU0MjU3MCwiZXhwIjoxNTIxMDc4NTcwLCJzdWIiOiIxIiwic2NvcGVzIjpbIioiXX0.ScUmBZ-_VKsObyJeDGslCd2vORKo0sNz7LxEjcJxh5wBBOHV6Q9GdMoc3-xZk2k63u5wJ088xbtbVu3HiTWvijGj-LksGF_QcB5XROr544fyXEtvw8UscNtLKqTNpAn6m6JkE0JJlTGxesD3eociqG-iqi3-7xr4h1vZrxVW3LmhRuSqxg9RiEA3FMIlS0uoUR-wt3FHRh9LI6TwAfLBZZ_laeyGDfdj6zvhCLiw3vUAa-KYvvzE_flVCnMPq5BuPRWJCZbvrxUuZvNc6A7x2OdgwFXzCxvW64CUauGp7bqSNy3kOKs8XWEf1eVJentb4AjsKPnSs1z_IAyOR61gmOtrs5CpFp-QlTftNzsc6oq1O17K4joF-yl62-4ct6nyBZn5hwmIsdjAGZAGR_gRDU3_RJB960rhfQZXZmOVWrdjMhuXNs8OgiOkAwz0_KKLui_tGSvHDT1vpbSnKY2hP4EXdRSG8VnFglGcKRxlH0ibxAyPdcAr-w5xP-q4xTxGLN_i7Emyjqsc1PXl72PR6H7WnvG7OldDahLkl6Ud12FYbwo1ZxZ1VyHKpjoOq01_Mx5ODiw1cDD8RGauQ57GmrV6q3Yc8jFuyWCrK5TRS-UAKGz1DYTT_U3HeoJkrPYXSXm6LLQPfuK1g0GrohNkvv4D9d9stz4WX74YYTJ--ls
```

For more information you can visit [Php League oAuth 2.0](https://oauth2.thephpleague.com/authorization-server/resource-owner-password-credentials-grant/) package.

## Rate Limiting

All endpoints protect with [Rate Limiting](https://github.com/dingo/api/wiki/Rate-Limiting). In default one ip send max
`200` request in `5` minutes. Over the limit, web services return `500` error.

You can view `RateLimit` status in Response headers
```
X-RateLimit-Limit : 200
X-RateLimit-Remaining : 192
X-RateLimit-Reset : 1490145803
```

## Http Response Codes

All endpoints returns process related http response codes.

| Code      | Means                                 | Response Body |
|-----------|---------------------------------------|---------------|
|200        | Action complete without error         | Yes           |
|204        | Action complete without error         | No            |
|404        | Object not found.                     | Yes           |
|422        | Validation error                      | Yes           |
|500        | Rate limit, api-auth or server error  | Yes           |
|402        | Client or user auth error             | Yes           |

All http methods means same things for all endpoints

| Method        | Means             |   Returns     |
|---------------|-------------------|---------------|
| GET           | List              |   200         |
| GET with id   | Get one object    |   200, 404    |
| POST          | Create new object |   204, 422    |
| PUT with id   | Update one object |   204, 422, 404    |



## Endpoints

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/9622821cf5caf03736c6)

> Important Notice: Some values in postman collection are expired or deleted. Please try again with new values

### User Endpoints

#### Create new User

`POST` `v1.0/register`

| Field     | Means         | Required  |
|-----------|---------------|-----------|
| name      | Users fullname|   Yes     |
| email     | Users email   |   Yes     |
| password  | Users password|   Yes     |

Returns

`204` or `422` response codes

#### Obtain access token with password

`POST` `oauth/token`

| Field         | Means             | Required  |
|---------------|-------------------|-----------|
| username      | Users email       |   Yes     |
| password      | Users password    |   Yes     |
| grant_type    | In general is (*) |   Yes     |
| client_id     | Your client id    |   Yes     |
| client_secret | Your client secret|   Yes     |
| scope         | Scope for token   |   Yes     |

Returns

`200`, `401` response codes

### User Devices

Important notice: The endpoints in under `v1.0/self` requires user Auth. For auth you must
 have access token and send with [Authorization](#use-access-token) header.

#### Get users devices

`GET` `v1.0/self/device`

| Field         | Means             | Required  |
|---------------|-------------------|-----------|
| page          | Page number       |   No      |

Returns `200` code

Return body
```
{
  "data": [
    {
      "id": 11,
      "device_id": "3",
      "device_type": "android",
      "created_at": "2017-02-19 17:45:52"
    },
    {
      "id": 12,
      "device_id": "2",
      "device_type": "web",
      "created_at": "2017-02-23 17:40:59"
    },
    {
      "id": 15,
      "device_id": "4",
      "device_type": "web",
      "created_at": "2017-03-15 04:55:10"
    }
  ],
  "meta": {
    "pagination": {
      "total": 3,
      "count": 3,
      "per_page": 10,
      "current_page": 1,
      "total_pages": 1,
      "links": []
    }
  }
}
```

#### Get single device

`GET` `v1.0/self/device/:id`

Returns `200`, `404` response codes

Return body

```
{
  "data": {
    "id": 11,
    "device_id": "3",
    "device_type": "android",
    "created_at": "2017-02-19 17:45:52"
  }
}
```

#### Add new device

`POST` `v1.0/self/device`

| Field         | Means                                 | Required  |
|---------------|---------------------------------------|-----------|
| device_id     | Device registration id (From FCM)     | Yes       |
| device_type   | Device type (ios,android or web)      | Yes       |

Returns `204` or `422` http code

#### Remove a device

`DELETE` `v1.0/self/device/:id`

Returns `204` or `404`