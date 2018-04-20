## List properties

```
GET /properties
```

__Parameters__

| Name | Type | Description |
|----------|--------|-----------------|
| `price_min` | `int` | Minimum asking price |
| `price_max` | `int`| Maximum asking price |

__Response__

```
Status: 200 OK

[
  {
    "url": "/property/:id",
    "id": 1,
    "name": "Expensive Dublin Shed",
    "asking_price": 400000,
    "last_bid_price": 700000,
    "time_remaining_seconds": 120,
  }
]
```

---

## Login

```
POST /login
```

__Parameters__

| Name | Type | Description |
|----------|--------|-----------------|
| `email` | `string` | User email address |
| `password` | `string`| User password. This may or may not be already somewhat secured by the client-side. But the server should use this to compare |

__Response__

```
Status: 200 OK

{
  "token": "abc123def456"
}
```

The token is used for each request which requires the user to be logged in.

__Response in case of bad login__

```
Status: 403 Forbidden

{
  "error":"Email or password incorrect"
}
```

---

## Register

```
POST /register
```

__Parameters__

| Name | Type | Description |
|----------|--------|-----------------|
| `email` | `string` | Email address of the user |
| `password` | `string` | User's password |

__Response__

```
Status: 200 OK

{
  "token": "abc123def456"
}
```
In case of successful registration the user would automatically be logged in as well

__Response in case the registration fails__

```
Status: 403 Forbidden

{
  "error":"email already in use"
}
```

---

## Create Property

```
POST /property/new
```

__Parameters__

| Name | Type | Description |
|----------|--------|-----------------|
| `token` | `string` | User token used to make sure the user is logged in |
| `eircode` | `string` | Eircode of the property |
| `description` | `string` | User defined description, in Markdown, plain text or (escaped) HTML |
| `asking_price` | `int` | Minimum request price |
| `bedrooms` | `int` | Number of bathrooms |
| `bathrooms` | `int` | Number of bathrooms |
| `area` | `int` | Area of the house |
| `garage` | `bool` | Has garage, both for houses and apartments |
| `parking` | `bool` | Parking available |
| `alarm` | `bool` | Alarm is equipped |
| `pets_allowed` | `bool` | Pets are allowed |
| `self_sustainable` | `bool` | The house is self sustainable, green, carbon neutral |

__Response__

```
Status: 200 OK
```

__Response in case of failure__

```
{
  "error":"invalid token",
}
```