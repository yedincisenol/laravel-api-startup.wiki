## General

- [Api Auth](#api-auth)
- [User Auth](#user-auth)
    - [Get Access Token](#get-access-token)
    - [Use Access Token](#use-access-token)
- [Http Responses](#http-response-codes)
- [Endpoints](#endpoints)
    - [User](#user-endpoints)
    - [Device](#user-devices)
    - [User Settings](#user-settings)
    - [Notification](#notification)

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
| POST          | Create new object |   204, 422, 201    |
| PUT with id   | Update one object |   204, 422, 404    |



## Endpoints

[![Run in Postman](https://run.pstmn.io/button.svg)](https://www.getpostman.com/collections/9622821cf5caf03736c6)

> Important Notice: Some values in postman collection are expired or deleted. Please try again with new values

Environments for my example api:
```
api_base_endpoint:http://api-startup.yedincisenol.com/
client_id:6
client_secret:VqDWlRQ8V8D30v61QdhguvQg54NyldALVhop0d7I
test_auth:Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6IjI1ZmVhOGE0NDE3MTBjNzgzNDhlNTY4MzExYWEwMjM5Zjc5NjRiNmFhYjJhZWNiMWI1MjI0ZGY0ODJhNDI0ZWU1NTcwOGZkOGFhZTIxNmM5In0.eyJhdWQiOiI2IiwianRpIjoiMjVmZWE4YTQ0MTcxMGM3ODM0OGU1NjgzMTFhYTAyMzlmNzk2NGI2YWFiMmFlY2IxYjUyMjRkZjQ4MmE0MjRlZTU1NzA4ZmQ4YWFlMjE2YzkiLCJpYXQiOjE0OTAxNDU1OTAsIm5iZiI6MTQ5MDE0NTU5MCwiZXhwIjoxNTIxNjgxNTkwLCJzdWIiOiIzIiwic2NvcGVzIjpbIioiXX0.ix-BkwCfT8OFQ-afIpROWSttrUQxx6OtVGePhumj9dz-f88INpJVWpSr5kKAjFX2timbUAYmqmBi1elhSJKlIU1PAgrpYgsE6pETRw8SDmDKA7psFiK07r5FLkXK6Iwn13VgB0ssWqxLlrbfTG8_Dq9Gue_Wt6BkgxwehDPEq_3Y4dcO3z1P30YJSO27F-61lrGG5gVtNlKeJdlamEmNoxnoboEU3Kp3sCNMDOoEnDOAW1vlzifv_aMOie9B_psHiR6hAt4u_K9j73ySHoa41GK7EgGzT6xj3djBtodurpVdId6u3uM5PdS272gMfjGBkmIYN3cBAUG93Pz4ULIYKUnzZECpOq_9zPR4E3nlemLQjxa9ru4DG9w_uW0uXJjoG6QM5qNWhld-fwlMjNzqPuSFfU3gLS90V1t4t59aZchSnyzyzLDc7OarwYAENo56D0hBSJ3C0L6ezCUe-rrSeksCerfy-p8kk-mQnI85AeAYt2W3Ethjjcv5hccSD7cgBXZTak86mxPIlOSU-KvHIuH8xeKbdhC39ZrfZ_kexY-of_HEQhOdj9ydnh-FBxVTllC3Nz2ReqCr3AFPsXydMfv-QmMKmS1963kmcSKmcolKBqblu0Jy1XFWnZPVhvAHXHFPHMg45BwM1A2BucRYpsLUzXnUY3t09ij8ZX5wqa8
content_type:application/x-www-form-urlencoded
lasRandomEmail:1492030291758@yedincisenol.com
lasRandomDeviceId:1492029895888
lastRandomDeviceID:1492030403449
test_refresh_token:DellxtEjPvxpXNyuHq+siJfI9ANiAk9Igea0mXx4zUC80y2c4qt/rZEnrrQ/gFGKxo/Uno/ChqWoGC3CJ9f1GMNMD9ARMUNuDGziGtoxstVmqrHbSd4AN5FRx26H2DA2Dvd95Qq/CUOgeLjyrBg/ddk0RBaqIK2ZkqDwadFSKOMmur3x6MthP+fG7kFPX229xC1fV8iaYno/S65BIvd6xn8ZDJ7YQDnnUz/VPDVxxemLd6c6/M9TLrfHe85LvtZ+d9MaFbUH43vjW3kePUCXXooncAkN0kIKfbY7rRy1aHw75WvHPg1WhO/Z5NISyaj4EPSL7PtAuBEFjMLQYM54Ouh3wSVomSjR/CaXDwRFrtBOBDR45ehAHGfDscYejrmZZYfCXLiUAZl6mdctt0beFLjHJCT9JAG2Q8nxNEhgRlNmkAZNJDieL9KuwjruvQorpAW7VlTUzyXOMDKeu7BtNCC12jsETXeTdQnJwNuCtfTUDIViXhhXr/JsiNgv63b6mEtwd6KK8NoU3QAb9OrQoPQ9Gp0MOixGxCk2Skz5cqcWII6AxFFl0kEhgDD7sXHy1P3EmYzgzSbCqLcklTp/AeMuIxB0eZF8rX2VLBERlMhBFAaBYkyr36NHjMJELufP77W6Blf9ELIynw7iCnjXiR+IMTVM1uGlKKE1g1s77bw=
```

> For more information about Postman environments, you can visit [help page](https://www.getpostman.com/docs/environments)
### User Endpoints

#### Create new User

`POST` `v1.0/register`

| Field     | Means         | Required  |
|-----------|---------------|-----------|
| name      | Users fullname|   Yes     |
| email     | Users email   |   Yes     |
| password  | Users password|   Yes     |

Returns

`201` or `422` response codes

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

### Login-Register with Social media (Provider) <a name="login-with-provider"></a>

`POST` `oauth/token`

> This endpoint returns fresh Api access token

| Field                 | Means                                                 | Required  |
|-----------------------|-------------------------------------------------------|-----------|
| name                  | Users fullname                                        | Yes       |
| email                 | Users email                                           | Yes       |
| access_token          | Access token obtain from provider                     | Yes       |
| refresh_token         | Refresh token obtain from provider                    | Yes       |
| expires_at            | Access token expire date (Format: 2017-05-15 19:23)   | Yes       |
| grant_type            | In general is (*)                                     |   Yes     |
| client_id             | Your client id                                        |   Yes     |
| client_secret         | Your client secret                                    |   Yes     |
| scope                 | Scope for token                                       |   Yes     |

Returns 

`200`, `422` response codes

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
| device_id     | Device registration id (From Onesignal)     | Yes       |
| device_type   | Device type (ios,android or web)      | Yes       |

Returns `204` or `422` http code

#### Remove a device

`DELETE` `v1.0/self/device/:device-id`

> This device-id : onesignal token, not object id

Returns `204` or `404`

### User settings

#### List settings

`GET` `v1.0/self/setting`

```
{
  "data": {
    "is_notification_on": "1"
  }
}
```

#### Save or Update setting

`POST` `v1.0/self/setting`

> These field names defined by Api Developer. In our example:

| Field                 | Means                      | Required  |
|-----------------------|----------------------------|-----------|
| is_notification_on    | Notification active status | No        |

## Send Notification to Custom Device <a name="notification"></a>

`POST` `v1.0/notification`

| Field                 | Means                      | Required  |
|-----------------------|----------------------------|-----------|
| device_id             | Notification token         | Yes       |
| notification_body     | Notification header        | Yes       |
| notification_data     | Notification data array    | No        |