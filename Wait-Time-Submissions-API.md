# Submissions API

This API manages the wait-time submissions for both healthcare organizations and individual patients.

## Table of Contents

1. [Base URL](#base-url)  
2. [Authentication](#authentication)  
3. [Endpoints](#endpoints)  
   - [List All Submissions](#get-submissions)  
   - [Latest Organization](#get-submissionslatestorganizationorgid)  
   - [Latest Patient](#get-submissionslatestpatientorgid)  
   - [Create Org](#post-submissionsorganizationorgid)  
   - [Create Patient](#post-submissionspatientorgid)  

---

## Base URL

The base URL has not been selected as of yet. Please run the server locally and access it via localhost for all endpoints above.

---

## Authentication

`Bearer <token>`
_(No authection is required as of now. However, in the future, JWT will be implemented.)_

---

## Endpoints

### 1. List All Submissions - GET /submissions

This method returns all wait-time submissions from the database. Note: This method will be deleted in a future release if not needed!.

#### Request

| Parameter | In    | Type   | Required | Description              |
|-----------|-------|--------|----------|--------------------------|
| None      | —     | —      | —        | —                        |

**This route requires no request parameters.**

#### Response `200 OK`
```json

[
{
"_id": "656800a15c4f33a9e3a1b2c4",
"organizationId": "683caa30faabf669718f11ee",
"waitTime": 40,
"submittedBy": "organization",
"ipAddress": "192.0.2.123",
"submissionDateTimeStamp": "2025-06-10T12:00:00.000Z"
},
{
"_id": "6848c3c69c51e20b0cca2884",
"organizationId": "683caa30faabf669718f11ee",
"waitTime": 60,
"submittedBy": "patient",
"ipAddress": "192.0.2.123",
"submissionDateTimeStamp": "2025-06-11T12:00:00.000Z"
},
]