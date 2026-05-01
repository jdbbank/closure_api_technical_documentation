# Technical Documentation — Closure Request API (Partner)

> **Version:** v2 · **Base URL:** `https://{host}/api/v2/v1`  
> **Authentication:** API Key (`api-key` header)  
> **Rate Limit:** 60 requests / 15 minutes per IP

---

## Table of Contents

1. [Overview](#1-overview)
2. [Authentication](#2-authentication)
3. [Status Lifecycle](#3-status-lifecycle)
4. [Endpoints](#4-endpoints)
   - [4.1 Submit Closure Request — `POST /closure-requests`](#41-submit-closure-request)
   - [4.2 Get Closure Request — `GET /closure-requests/:requestId`](#42-get-closure-request)
   - [4.3 List Closure Requests — `GET /closure-requests`](#43-list-closure-requests)
5. [Response Codes](#5-response-codes)
6. [HTTP Status Codes](#6-http-status-codes)
7. [Error Reference](#7-error-reference)

---

## 1. Overview

The **Closure Request API** allows Partners to submit and track requests to close customer accounts, cards, and Internet Banking (IB) services.

There are **two closure types**:

| Type | Description |
|------|-------------|
| `FULL_CLOSE` | System automatically closes **account + card + IB** |
| `PARTIAL_CLOSE` | Partner selects specific items to close (at least one required) |

> [!IMPORTANT]
> `partnerId` is **never** accepted from the request body.  
> It is extracted securely from the decrypted `api-key` header by the server.

---

## 2. Authentication

All endpoints require an `api-key` header.

| Header | Type | Required | Description |
|--------|------|----------|-------------|
| `api-key` | `string` | ✅ Yes | AES-encrypted partner key issued by the platform |


**Authentication failure responses:**

| Scenario | HTTP | `responseCode` | Message |
|----------|------|----------------|---------|
| `api-key` header missing | `401` | `11` | Missing or invalid api-key header |
| Key cannot be decrypted | `401` | `11` | Partner key is invalid |
| Decrypted payload missing fields | `401` | `12` | Missing fields in api-key: `<fields>` |
| Partner not found in database | `401` | `13` | No partner information found |
| DB error during verification | `500` | `99` | Internal server error during API key verification |

---

## 3. Status Lifecycle

Each closure request moves through the following statuses:

```
PENDING → UNDER_REVIEW → APPROVED → PROCESSING → SUCCESS
                       ↘ REJECTED
                                  ↘ FAILED
```

| Status | Description |
|--------|-------------|
| `PENDING` | Request received, awaiting staff review |
| `UNDER_REVIEW` | Staff is reviewing the request |
| `APPROVED` | Request approved, system will begin processing |
| `REJECTED` | Request was rejected by staff |
| `PROCESSING` | System is executing the closure steps |
| `SUCCESS` | All requested items have been successfully closed |
| `FAILED` | Processing failed (see `failure_reason`) |

---

## 4. Endpoints

---

### 4.1 Submit Closure Request

**`POST /api/v2/v1/closure-requests`**

Submit a new closure request. The operation is **idempotent** — re-submitting the same `requestId` returns the existing record without creating a duplicate.

#### Request Headers

| Header | Value |
|--------|-------|
| `Content-Type` | `application/json` |
| `api-key` | `<encrypted partner key>` |

#### Request Body

```json
{
  "requestId":   "PARTNER-20240501-001",
  "requestType": "FULL_CLOSE",
  "reason":      "Customer requested account closure",
  "requestedAt": "2024-05-01T08:00:00.000Z",
  "data": {
    "accountNumber": "1234567890",
    "cardId":        "CARD-001",
    "closeAccount":  true,
    "closeCard":     true,
    "closeIB":       true
  }
}
```

#### Request Body Fields

| Field | Type | Required | Constraints | Description |
|-------|------|----------|-------------|-------------|
| `requestId` | `string` | ✅ Yes | Non-empty, max 100 chars | Unique partner-generated ID (used for idempotency) |
| `requestType` | `string` | ✅ Yes | `FULL_CLOSE` or `PARTIAL_CLOSE` | Type of closure |
| `reason` | `string` | ✅ Yes | Non-empty, max 500 chars | Reason for closure |
| `requestedAt` | `string` | ✅ Yes | Valid ISO 8601 datetime | Timestamp of the closure request |
| `data` | `object` | ✅ Yes | — | Closure target details |
| `data.accountNumber` | `string` | ✅ Yes | Non-empty | Customer account number |
| `data.cardId` | `string` | ⚠️ Conditional | — | Required if `requestType=PARTIAL_CLOSE` and closing a card |
| `data.closeAccount` | `boolean` | ⚠️ Conditional | — | `PARTIAL_CLOSE` only — set `true` to close the account |
| `data.closeCard` | `boolean` | ⚠️ Conditional | — | `PARTIAL_CLOSE` only — set `true` to close the card |
| `data.closeIB` | `boolean` | ⚠️ Conditional | — | `PARTIAL_CLOSE` only — set `true` to close Internet Banking |

> [!NOTE]
> For `FULL_CLOSE`, the `data.closeAccount`, `data.closeCard`, `data.closeIB` fields are **ignored** — the system closes everything automatically.  
> For `PARTIAL_CLOSE`, **at least one** of `closeAccount`, `closeCard`/`cardId`, or `closeIB` must be set to `true`.

---

#### Response — `201 Created` (New Request)

```json
{
  "status":       true,
  "responseCode": "00",
  "message":      "Closure request received successfully",
  "data": {
    "id":            1,
    "requestId":     "PARTNER-20240501-001",
    "requestType":   "FULL_CLOSE",
    "accountNumber": "1234567890",
    "cardId":        "CARD-001",
    "close_account": true,
    "close_card":    true,
    "close_ib":      true,
    "status":        "PENDING",
    "requestedAt":   "2024-05-01T08:00:00.000Z"
  }
}
```

#### Response — `200 OK` (Duplicate / Idempotent)

Returned when the same `requestId` is submitted again.

```json
{
  "status":       true,
  "responseCode": "07",
  "message":      "Request already exists",
  "data": {
    "requestId": "PARTNER-20240501-001",
    "status":    "PENDING"
  }
}
```

#### Response Data Fields

| Field | Type | Description |
|-------|------|-------------|
| `data.id` | `integer` | Internal auto-increment database ID |
| `data.requestId` | `string` | Your original `requestId` |
| `data.requestType` | `string` | `FULL_CLOSE` or `PARTIAL_CLOSE` |
| `data.accountNumber` | `string` | Target account number |
| `data.cardId` | `string\|null` | Target card ID (null if not applicable) |
| `data.close_account` | `boolean` | Whether account closure is flagged |
| `data.close_card` | `boolean` | Whether card closure is flagged |
| `data.close_ib` | `boolean` | Whether IB closure is flagged |
| `data.status` | `string` | Current status (always `PENDING` on creation) |
| `data.requestedAt` | `string` | ISO datetime you provided |

---

#### Error Responses — POST /closure-requests

| Scenario | HTTP | `responseCode` | Message |
|----------|------|----------------|---------|
| Missing required field(s) | `400` | `01` | Missing required fields: requestId, requestType, data, reason, requestedAt |
| `requestId` invalid (empty / >100 chars) | `400` | `01` | requestId must be a non-empty string (max 100 chars) |
| `reason` invalid (empty / >500 chars) | `400` | `01` | reason must be a non-empty string (max 500 chars) |
| `data.accountNumber` missing | `400` | `01` | data.accountNumber is required |
| `requestType` invalid | `400` | `04` | requestType must be one of: FULL_CLOSE, PARTIAL_CLOSE |
| `requestedAt` not a valid date | `400` | `04` | requestedAt must be a valid ISO datetime string |
| `PARTIAL_CLOSE` with no close flags | `400` | `04` | PARTIAL_CLOSE requires at least one of: data.closeAccount, data.closeCard/cardId, data.closeIB |
| Account not found / not owned by partner | `403` | `13` | Account number does not belong to this partner or does not exist |
| Server error | `500` | `99` | Internal server error |

---

### 4.2 Get Closure Request

**`GET /api/v2/v1/closure-requests/:requestId`**

Retrieve details and full history of a single closure request. Only returns requests belonging to the authenticated partner.

#### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `requestId` | `string` | ✅ Yes | The partner-generated request ID |

#### Request Headers

| Header | Value |
|--------|-------|
| `api-key` | `<encrypted partner key>` |

#### Response — `200 OK`

```json
{
  "status":       true,
  "responseCode": "00",
  "message":      "Success",
  "data": {
    "id":             1,
    "request_id":     "PARTNER-20240501-001",
    "partner_id":     42,
    "request_type":   "FULL_CLOSE",
    "account_number": "1234567890",
    "card_id":        "CARD-001",
    "close_account":  1,
    "close_card":     1,
    "close_ib":       1,
    "reason":         "Customer requested account closure",
    "status":         "PENDING",
    "failure_reason": null,
    "requested_at":   "2024-05-01T08:00:00.000Z",
    "created_at":     "2024-05-01T08:00:05.000Z",
    "updated_at":     "2024-05-01T08:00:05.000Z",
    "processed_at":   null,
    "history": [
      {
        "status":     "PENDING",
        "remark":     "Request received",
        "created_at": "2024-05-01T08:00:05.000Z"
      }
    ]
  }
}
```

#### Response Data Fields

| Field | Type | Description |
|-------|------|-------------|
| `data.id` | `integer` | Internal DB ID |
| `data.request_id` | `string` | Your `requestId` |
| `data.partner_id` | `integer` | Your partner ID (from API key) |
| `data.request_type` | `string` | `FULL_CLOSE` or `PARTIAL_CLOSE` |
| `data.account_number` | `string` | Target account number |
| `data.card_id` | `string\|null` | Target card ID |
| `data.close_account` | `0\|1` | Account closure flag |
| `data.close_card` | `0\|1` | Card closure flag |
| `data.close_ib` | `0\|1` | IB closure flag |
| `data.reason` | `string` | Closure reason |
| `data.status` | `string` | Current request status |
| `data.failure_reason` | `string\|null` | Populated if status is `FAILED` |
| `data.requested_at` | `string` | Partner's original request timestamp |
| `data.created_at` | `string` | Server-recorded creation timestamp |
| `data.updated_at` | `string` | Last update timestamp |
| `data.processed_at` | `string\|null` | Populated when status reaches `SUCCESS`, `FAILED`, or `REJECTED` |
| `data.history` | `array` | Ordered list of status transitions (oldest first) |
| `data.history[].status` | `string` | Status at that point |
| `data.history[].remark` | `string\|null` | Staff or system remark |
| `data.history[].created_at` | `string` | Transition timestamp |

#### Error Responses — GET /closure-requests/:requestId

| Scenario | HTTP | `responseCode` | Message |
|----------|------|----------------|---------|
| `requestId` not provided | `400` | `01` | requestId is required |
| Request not found (or belongs to another partner) | `404` | `02` | Closure request not found |
| Server error | `500` | `99` | Internal server error |

---

### 4.3 List Closure Requests

**`GET /api/v2/v1/closure-requests`**

Retrieve a paginated list of closure requests for the authenticated partner.

#### Request Headers

| Header | Value |
|--------|-------|
| `api-key` | `<encrypted partner key>` |

#### Query Parameters

| Parameter | Type | Required | Default | Constraints | Description |
|-----------|------|----------|---------|-------------|-------------|
| `status` | `string` | ❌ No | — | Any valid status | Filter by status |
| `limit` | `integer` | ❌ No | `50` | Max `200` | Number of records to return |
| `offset` | `integer` | ❌ No | `0` | Min `0` | Number of records to skip (for pagination) |

**Example Request:**
```
GET /api/v2/v1/closure-requests?status=PENDING&limit=10&offset=0
```

#### Response — `200 OK`

```json
{
  "status":       true,
  "responseCode": "00",
  "message":      "Success",
  "total":        2,
  "data": [
    {
      "id":             1,
      "request_id":     "PARTNER-20240501-001",
      "request_type":   "FULL_CLOSE",
      "account_number": "1234567890",
      "status":         "PENDING",
      "created_at":     "2024-05-01T08:00:05.000Z"
    },
    {
      "id":             2,
      "request_id":     "PARTNER-20240501-002",
      "request_type":   "PARTIAL_CLOSE",
      "account_number": "9876543210",
      "status":         "APPROVED",
      "created_at":     "2024-05-01T09:15:00.000Z"
    }
  ]
}
```

#### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `total` | `integer` | Number of records returned in this page |
| `data` | `array` | List of closure request records (sorted by `created_at DESC`) |

#### Error Responses — GET /closure-requests

| Scenario | HTTP | `responseCode` | Message |
|----------|------|----------------|---------|
| Server error | `500` | `99` | Internal server error |

---

## 5. Response Codes

These are the `responseCode` values returned in the JSON body (separate from HTTP status codes):

| `responseCode` | Meaning | Typical HTTP |
|----------------|---------|--------------|
| `00` | Success | `200` / `201` |
| `01` | Missing or invalid required field | `400` |
| `02` | Resource not found | `404` |
| `04` | Invalid value / business rule violation | `400` |
| `07` | Duplicate request (idempotent replay) | `200` |
| `11` | API key missing or invalid | `401` |
| `12` | API key payload missing required fields | `401` |
| `13` | Partner not found / account not owned by partner | `401` / `403` |
| `99` | Internal server error | `500` |

---

## 6. HTTP Status Codes

| HTTP Code | Meaning |
|-----------|---------|
| `200 OK` | Success (GET) or idempotent duplicate (POST) |
| `201 Created` | New closure request created successfully |
| `400 Bad Request` | Validation error in request body or parameters |
| `401 Unauthorized` | Missing, invalid, or unrecognized API key |
| `403 Forbidden` | Account does not belong to authenticated partner |
| `404 Not Found` | Requested record does not exist |
| `429 Too Many Requests` | Rate limit exceeded (60 req / 15 min) |
| `500 Internal Server Error` | Unexpected server-side error |

---

## 7. Error Reference

All error responses follow this standard format:

```json
{
  "status":       false,
  "responseCode": "<code>",
  "message":      "<human readable message>"
}
```

### Complete Error Table

| Endpoint | Scenario | HTTP | `responseCode` | Message |
|----------|----------|------|----------------|---------|
| All | Missing `api-key` header | `401` | `11` | Missing or invalid api-key header |
| All | Decryption failed | `401` | `11` | Partner key is invalid |
| All | Key payload missing fields | `401` | `12` | Missing fields in api-key: `<fields>` |
| All | Partner not in database | `401` | `13` | No partner information found |
| All | Rate limit exceeded | `429` | `99` | Too many requests, please try again later. |
| All | DB error on auth | `500` | `99` | Internal server error during API key verification |
| POST | Missing top-level field | `400` | `01` | Missing required fields: requestId, requestType, data, reason, requestedAt |
| POST | Invalid `requestId` | `400` | `01` | requestId must be a non-empty string (max 100 chars) |
| POST | Missing `data.accountNumber` | `400` | `01` | data.accountNumber is required |
| POST | Invalid `reason` | `400` | `01` | reason must be a non-empty string (max 500 chars) |
| POST | Invalid `requestType` value | `400` | `04` | requestType must be one of: FULL_CLOSE, PARTIAL_CLOSE |
| POST | Invalid `requestedAt` format | `400` | `04` | requestedAt must be a valid ISO datetime string |
| POST | No close flags in PARTIAL_CLOSE | `400` | `04` | PARTIAL_CLOSE requires at least one of: data.closeAccount, data.closeCard/cardId, data.closeIB |
| POST | Account not found / not owned | `403` | `13` | Account number does not belong to this partner or does not exist |
| POST | Server error | `500` | `99` | Internal server error |
| GET `/:requestId` | Missing requestId param | `400` | `01` | requestId is required |
| GET `/:requestId` | Not found / wrong partner | `404` | `02` | Closure request not found |
| GET `/:requestId` | Server error | `500` | `99` | Internal server error |
| GET `/` | Server error | `500` | `99` | Internal server error |

---

## Appendix — FULL_CLOSE Processing Steps

When a `FULL_CLOSE` request is approved, the system executes these steps automatically in order:

| Step | Action | Description |
|------|--------|-------------|
| 1 | Transfer Balance | Transfer remaining balance to partner master account |
| 2 | Close Card | Deactivate and close the customer's card |
| 3 | Close Internet Banking | Deactivate IB credentials |
| 4 | Close Account | Close the core banking account |

If any step fails, the request transitions to `FAILED` and `failure_reason` is recorded.

---

*Documentation generated: 2026-05-01 · API: `/api/v2/v1/closure-requests`*
