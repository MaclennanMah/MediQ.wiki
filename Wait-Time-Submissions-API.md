# Submissions API

This API manages the wait-time submissions that are submitted by the organization itself and users.

## Table of Contents

1. [Base URL](#base-url)  
2. [Authentication](#authentication)  
3. [Endpoints](#endpoints)  
   - [List All Wait Time Submissions](#get-submissions)  
   - [Get Latest Organization-Reported Wait Time](#get-submissionslatestorganizationorgid)  
   - [Get Latest User-Reported Wait Time](#get-submissionslatestuserorgid)  
   - [Submit Wait Time as Organization](#post-submissionsorganizationorgid)  
   - [Submit Wait Time as User](#post-submissionsuserorgid)   

---

## Base URL

The base URL has not been selected as of yet. Please run the server locally and access it via localhost for all endpoints above.

---

## Authentication

`Bearer <token>`
_(No authection is required as of now. However, in the future, JWT will be implemented.)_

---

## Endpoints

### GET /submissions

Returns all wait-time submissions in the database. Note: This method will be deleted in a future release if not needed!.

#### Request

_No parameters._

#### Response `200 OK`
```json
[
  {
    "_id": "656800a15c4f33a9e3a1b2c4",
    "organizationId": "683caa30faabf669718f11ee",
    "waitTime": 40,
    "submittedBy": "organization",
    "ipAddress": "192.0.2.123",
    "submissionDate": "2025-06-10T12:00:00.000Z",
    "createdAt": "2025-06-10T12:00:00.000Z",
    "updatedAt": "2025-06-10T12:00:00.000Z"
  },
  {
    "_id": "6848c3c69c51e20b0cca2884",
    "organizationId": "683caa30faabf669718f11ee",
    "waitTime": 60,
    "submittedBy": "user",
    "ipAddress": "192.0.2.123",
    "submissionDate": "2025-06-11T12:00:00.000Z",
    "createdAt": "2025-06-11T12:00:00.000Z",
    "updatedAt": "2025-06-11T12:00:00.000Z"
  }
]
```

#### Errors

| Status | Description                |
| ------ | -------------------------- |
| 500    | Could not fetch submissions |

---

### GET /submissions/latest/organization/:orgID

Returns the **most recent** submission **reported by the organization** for the specified \`orgID\`.


#### Path Parameters

| Name   | In   | Type   | Required | Description                          |
| ------ | ---- | ------ | -------- | ------------------------------------ |
| orgID  | path | string | yes      | MongoDB ObjectId of the organization |

#### Response \`200 OK\`
\`\`\`json
{
  "_id": "656800a15c4f33a9e3a1b2c4",
  "organizationId": "683caa30faabf669718f11ee",
  "waitTime": 40,
  "submittedBy": "organization",
  "ipAddress": "192.0.2.123",
  "submissionDate": "2025-06-10T12:00:00.000Z",
  "createdAt": "2025-06-10T12:00:00.000Z",
  "updatedAt": "2025-06-10T12:00:00.000Z"
}
\`\`\`

#### Errors

| Status | Description                                       |
| ------ | ------------------------------------------------- |
| 400    | Invalid \`orgID\` format                          |
| 404    | No organization-reported submissions found        |
| 500    | Could not fetch submission                        |

---

### GET /submissions/latest/user/:orgID

Returns the **most recent** submission **reported by a user** for the specified \`orgID\`.

#### Path Parameters

| Name   | In   | Type   | Required | Description                          |
| ------ | ---- | ------ | -------- | ------------------------------------ |
| orgID  | path | string | yes      | MongoDB ObjectId of the organization |

#### Response \`200 OK\`
\`\`\`json
{
  "_id": "6848c3c69c51e20b0cca2884",
  "organizationId": "683caa30faabf669718f11ee",
  "waitTime": 60,
  "submittedBy": "user",
  "ipAddress": "192.0.2.123",
  "submissionDate": "2025-06-11T12:00:00.000Z",
  "createdAt": "2025-06-11T12:00:00.000Z",
  "updatedAt": "2025-06-11T12:00:00.000Z"
}
\`\`\`

#### Errors

| Status | Description                                       |
| ------ | ------------------------------------------------- |
| 400    | Invalid \`orgID\` format                          |
| 404    | No user-reported submissions found                |
| 500    | Could not fetch submission                        |

---

### POST /submissions/organization/:orgID

Adds a new **organization-reported** wait-time submission for the specified \`orgID\`.

#### Path Parameters

| Name   | In   | Type   | Required | Description                              |
| ------ | ---- | ------ | -------- | ---------------------------------------- |
| orgID  | path | string | yes      | MongoDB ObjectId of the organization     |

#### Request Body

\`\`\`json
{
  "waitTime": 45
}
\`\`\`

| Field     | Type   | Required | Description                             |
| --------- | ------ | -------- | --------------------------------------- |
| waitTime  | number | yes      | Non-negative minutes of estimated wait  |

#### Response \`201 Created\`
\`\`\`json
{
  "message": "Successfully added the wait time submission: { …submission object… }"
}
\`\`\`

#### Errors

| Status | Description                                       |
| ------ | ------------------------------------------------- |
| 400    | Invalid \`orgID\` or \`waitTime\`                     |
| 404    | Organization not found                            |
| 500    | Could not add organization submission             |

---

### POST /submissions/user/:orgID

Adds a new **user-reported** wait-time submission for the specified \`orgID\`.

#### Path Parameters

| Name   | In   | Type   | Required | Description                              |
| ------ | ---- | ------ | -------- | ---------------------------------------- |
| orgID  | path | string | yes      | MongoDB ObjectId of the organization     |

#### Request Body

\`\`\`json
{
  "waitTime": 30
}
\`\`\`

| Field     | Type   | Required | Description                             |
| --------- | ------ | -------- | --------------------------------------- |
| waitTime  | number | yes      | Non-negative minutes of estimated wait  |

#### Response \`201 Created\`
\`\`\`json
{
  "message": "Successfully added the user wait time submission: { …submission object… }"
}
\`\`\`

#### Errors

| Status | Description                                       |
| ------ | ------------------------------------------------- |
| 400    | Invalid \`orgID\` or \`waitTime\`                     |
| 404    | Organization not found                            |
| 500    | Could not add user submission                     |

---


