Documentation of REST API from which test plan is derived.

## Inventory Endpoints

### Add New Inventory

This adds a new item to the system's inventory. Should be passed with a fixed ID supplied by vendor (central database).

Resource Method: `POST`

Resource URL: `/1/inventory`

#### Parameters

|Name|Required|Description|Default Value|Example|
|---|---|---|---|---|
|`id`|Yes|Unique integer identifier of inventory item||`723`|
|`name`|Yes|String name of inventory item||`French Press`|
|`quantity`|No|Initial (positive) integer quantity of new item|`0`||

### Obtain list of all item id-name pairs

After some (or no) items have been added to the inventory with the above `POST` method, this one will allow for the query each item's name and ID as an array of such pairs.

Resource Method: `GET`

Resource URL: `/1/inventory`

#### Example Response Body

```json
[
  {
    "id": 1,
    "name": "French Press"
  },
  {
    "id": 5,
    "name": "Medium Roast Coffee Bean"
  }
]
```

### Read quantity of specific item

Given an ID, return the quantity of the item.

Resource Method: `GET`

Resource URL: `/1/inventory/{id}`

#### Parameters

|Name|Required|Description|Default Value|Example|
|---|---|---|---|---|
|`id`|Yes|Unique integer identifier of inventory item||`723`|

#### Example Response Body

```json
250
```

### Add new stock to specific item

Given an ID that already exists, increases its quantity.

Resource Method: `PUT`

Resource URL: `/1/inventory/{id}/add/{quantity}`

#### Parameters

|Name|Required|Description|Default Value|Example|
|---|---|---|---|---|
|`id`|Yes|Unique integer identifier of inventory item||`723`|
|`quantity`|Yes|Positive amount of stock to add to item||`100`|

### Remove stock from specific item

Given an ID that already exists, decreases its quantity. Cannot remove more stock than exists in item.

Resource Method: `PUT`

Resource URL: `/1/inventory/{id}/remove/{quantity}`

#### Parameters

|Name|Required|Description|Default Value|Example|
|---|---|---|---|---|
|`id`|Yes|Unique integer identifier of inventory item||`723`|
|`quantity`|Yes|Positive amount of stock to remove from item||`100`|

## Order Endpoints

### Create New Order

Provide unique identifiers for order recipient and items.

Resource Method: `POST`

Resource URL: `/1/order`

#### Parameters

|Name|Required|Description|Default Value|Example|
|---|---|---|---|---|
|`pickup_name`|Yes|String name of order recipient||`Robert C. Martin`|
|`pickup_dob`|Yes|String DOB for pickup validation||`1970/01/01`|
|`items`|Yes|Array of id-quantity pairs for items||See example request|

#### Example Request Body

```json
{
  "pickup_name": "Robert C. Martin",
  "pickup_dob": "1970/01/01",
  "items": [
    {
      "id": 1,
      "quantity": 10
    },
    {
      "id": 5,
      "quantity": 25
    }
  ]
}
```

#### Example Response Body

Returns order ID

```json
7
```

### Read Order by ID

Resource Method: `GET`

Resource URL: `/1/order/{id}`

#### Parameters

|Name|Required|Description|Default Value|Example|
|---|---|---|---|---|
|`id`|Yes|Unique integer ID of order||`7`|

#### Example Response Body

```json
{
  "pickup_name": "Robert C. Martin",
  "pickup_dob": "1970/01/01",
  "items": [
    {
      "id": 1,
      "quantity": 10
    },
    {
      "id": 5,
      "quantity": 25
    }
  ],
  "status": "placed"
}
```

### Read Order Statuses

Get list of potential status strings. May be useful for validation, and should be returned in an ordered format.

Request Method: `GET`

Request URL: `/1/order_statuses`

#### Example Response Body

```json
["placed", "packaged", "picked_up"]
```

### Read Order IDs by Status

Status is stored as a string; this method will allow orders to be queried by that string. Exact matches only.

Request Method: `GET`

Request URL: `/1/order/status/{status}`

#### Parameters

|Name|Required|Description|Default Value|Example|
|---|---|---|---|---|
|`status`|Yes|String status of orders||`placed`, `packaged` or `picked_up`|

#### Example Response Body

```json
[1, 3, 5, 6, 8]
```

### Read Order IDs by Name and DOB

Search for names containing last name and exact matches for DOB.

Request Method: `GET`

Request URL: `/1/order/filter`

#### Parameters

|Name|Required|Description|Default Value|Example|
|---|---|---|---|---|
|`last_name`|Yes|Last name of order recipient||`Martin`|
|`dob`|Yes|DOB of order recipient||`1970/01/01`|

#### Example Response Body

```json
[1, 3, 5, 6, 8]
```

### Increment Order Status

Updates order to read next value available in order statuses, if such a status exists. If not, a 400-error will be returned.

Request Method: `PUT`

Request URL: `/1/order/{id}/increment`

#### Parameters

|Name|Required|Description|Default Value|Example|
|---|---|---|---|---|
|`id`|Yes|ID of order to increment||`1`|