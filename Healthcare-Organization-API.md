# Organization API

This API manages the healthcare organizations data. The API allows for healthcare organization querying, inserting new organizations, and updating organizational data.

## Table of Contents

1. [Base URL](#base-url)  
2. [Authentication](#authentication)  
3. [Endpoints](#endpoints)  
   - [List All Healthcare Organization](#get-organizations)  
   - [Get an Organization](#get-an-organization)  
   - [Create a New Organization](#post-organizations)  
   - [Update an Organization](#update-an-organization)

---

## Base URL

The base URL has not been selected as of yet. Please run the server locally and access it via localhost for all endpoints above.

---

## Authentication

Most routes are protected using an authorization header. Please see each route for more information on its authorization.

---

## Endpoints

### GET /organizations

Returns all organizations in the database. 
> Note: This method will be deleted in a future release if not needed!.

#### Request

_No parameters._

#### Response `200 OK`
```json
[
  {
    "_id": "683caa9ffaabf669718f11f0",
    "organizationName": "Downtown Walk-In Clinic",
    "address": "456 King St W, Toronto, ON",
    "phoneNumber": "647-555-6789",
    "organizationType": "Clinic",
    "estimatedWaitTime": 60,
    "createdAt": "2023-11-08T15:30:00.000Z",
    "updatedAt": "2023-11-08T15:30:00.000Z"
  },
  {
    "_id": "683caa30faabf669718f11ee",
    "organizationName": "St. Mary’s Hospital",
    "address": "123 Main St, Toronto, ON",
    "phoneNumber": "416-555-1234",
    "organizationType": "Hospital",
    "estimatedWaitTime": 45,
    "createdAt": "2023-11-08T14:00:00Z",
    "updatedAt": "2023-11-08T14:00:00Z"
  }
]
```

#### Errors

| Status | Description                |
| ------ | -------------------------- |
| 500    | Could not fetch organizations |

---

### GET /organizations/:orgID

Returns the organization data for the specified `orgID`.


#### Path Parameters

| Name   | In   | Type   | Required | Description                          |
| ------ | ---- | ------ | -------- | ------------------------------------ |
| orgID  | path | string | yes      | MongoDB ObjectId of the organization |

#### Response \`200 OK\`
```json
{
  "_id": "683caa30faabf669718f11ee",
  "organizationName": "St. Mary’s Hospital",
  "address": "123 Main St, Toronto, ON",
  "phoneNumber": "416-555-1234",
  "organizationType": "Hospital",
  "estimatedWaitTime": 60,
  "createdAt": "2023-11-08T14:00:00Z",
  "updatedAt": "2023-11-08T14:00:00Z"
}
```

#### Errors

| Status | Description                                       |
| ------ | ------------------------------------------------- |
| 400    | Invalid \`orgID\` format                          |
| 404    | No organization  found                            |
| 500    | Could not fetch organization                      |

---


### POST /organizations

Adds a new healthcare organization to the database.  
This route **requires an Authorization header** containing a valid Bearer token.

#### Headers

| Header        | Value                      | Required | Description                                 |
| ------------- | -------------------------- | -------- | ------------------------------------------- |
| Authorization | `Bearer YOUR_SECRET_TOKEN` | Yes      | Token used to authorize access to this route |

#### Request Body

```json
{
  "organizationName": "Scarborough Urgent Care",
  "address": "789 Lawrence Ave E, Toronto, ON",
  "phoneNumber": "416-555-7890",
  "organizationType": "Hospital"
}
```

| Field            | Type   | Required | Description                                            |
| ---------------- | ------ | -------- | ------------------------------------------------------ |
| organizationName | string | yes      | Name of the healthcare organization                    |
| address          | string | yes      | Physical address of the organization                   |
| phoneNumber      | string | no       | Contact number (optional, defaults to null if missing) |
| organizationType | string | yes      | Must be either `"Hospital"` or `"Walk-In Clinic"`      |

#### Response `201 Created`

```json
{
  "message": "Successfully created new organization"
}
```

#### Errors

| Status | Description                              |
| ------ | ---------------------------------------- |
| 400    | Validation error in input fields         |
| 400    | Unable to geocode address. Invalid address         |
| 401    | Missing or invalid Authorization header  |
| 500    | Internal server error                    |

---


### PUT /organizations/:orgID

Updates an existing healthcare organization using its unique `orgID`.  
This route **requires an Authorization header** containing a valid Bearer token.

#### Headers

| Header        | Value                      | Required | Description                                 |
| ------------- | -------------------------- | -------- | ------------------------------------------- |
| Authorization | `Bearer YOUR_SECRET_TOKEN` | Yes      | Token used to authorize access to this route |

#### Path Parameters

| Name   | In   | Type   | Required | Description                          |
| ------ | ---- | ------ | -------- | ------------------------------------ |
| orgID  | path | string | yes      | MongoDB ObjectId of the organization |

#### Request Body

```json
{
  "organizationName": "Updated Name",
  "address": "999 Updated St, Toronto, ON",
  "phoneNumber": "647-999-1234",
  "organizationType": "Hospital"
}
```

| Field            | Type   | Required | Description                                            |
| ---------------- | ------ | -------- | ------------------------------------------------------ |
| organizationName | string | no       | Name of the healthcare organization                    |
| address          | string | no       | Physical address of the organization                   |
| phoneNumber      | string | no       | Contact number (optional)                              |
| organizationType | string | no       | Must be either `"Hospital"` or `"Walk-In Clinic"`      |

#### Response `200 OK`

```json
{
  "message": "Organization successfully updated",
  "data": {
    "_id": "683caa30faabf669718f11ee",
    "organizationName": "Updated Name",
    "address": "999 Updated St, Toronto, ON",
    "phoneNumber": "647-999-1234",
    "organizationType": "Hospital",
    "createdAt": "2023-11-08T14:00:00Z",
    "updatedAt": "2023-11-09T12:30:00Z"
  }
}
```

#### Errors

| Status | Description                              |
| ------ | ---------------------------------------- |
| 400    | Invalid `orgID` format or validation error |
| 401    | Missing or invalid Authorization header  |
| 404    | Organization not found                   |
| 500    | Internal server error                    |

### GET /organizations/search/near

**Description**  
Finds healthcare organizations near a given latitude and longitude. If the optional `max` parameter is omitted, the search radius defaults to 10,000 meters (10 km).

**Endpoint**  
`GET /organizations/search/near?lat=<latitude>&lng=<longitude>&max=<maxDistance>`

**Query Parameters**

| Parameter | Type    | Required | Default | Description                                                 |
|-----------|---------|----------|---------|-------------------------------------------------------------|
| lat       | float   | Yes      | —       | User's current latitude                                     |
| lng       | float   | Yes      | —       | User's current longitude                                    |
| max       | integer | No       | 10000   | Maximum search radius in meters (defaults to 10 km)         |

**Response**

- **200 OK**
  Returns a JSON array of organizations sorted by ascending distance. Or returns an empty list if nothing is found. 
A non empty result is outputted as follows:

  ```json
  {
    "_id": "683caa9ffaabf669718f11f0",
    "organizationName": "Downtown Walk-In Clinic",
    "address": "456 King St W, Toronto, ON",
    "location": {
      "type": "Point",
      "coordinates": [-79.386726, 43.645882]
    },
    "estimatedWaitTime": 60
  }
  ```

- **400 Bad Request**  
  If `lat` or `lng` is missing or not a valid number:

  ```json
  { "error": "Invalid lat or lng" }
  ```

- **500 Internal Server Error**  
  On unexpected server errors.

**Example Request**

```bash
curl "http://localhost:4000/organizations/search/near?lat=43.65&lng=-79.38&max=5000"
```

**Example Response**

```json
[
  {
    "_id": "683caa9ffaabf669718f11f0",
    "organizationName": "Downtown Walk-In Clinic",
    "address": "456 King St W, Toronto, ON",
    "location": {
      "type": "Point",
      "coordinates": [-79.386726, 43.645882]
    },
    "estimatedWaitTime": 60
  },
  {
    "_id": "683caa30faabf669718f11ee",
    "organizationName": "St. Mary’s Hospital",
    "address": "123 Main St, Toronto, ON",
    "location": {
      "type": "Point",
      "coordinates": [-79.387000, 43.642000]
    },
    "estimatedWaitTime": 45
  }
]
```
