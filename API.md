## List properties

```
GET /properties
```

Parameters

| Name | Type | Description |
|----------|--------|-----------------|
| `price_min` | `int` | Minimum asking price |
| `price_max` | `int`| Maximum asking price |

Response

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