> Last updated: 2025-09-14

## Overview

The Tournament Tracker API provides programmatic access to various types of data and functionality. Access is controlled through API keys with scope-based permissions.

> [!TIP]
> If you only care about using the Mappool Compliance API in your pooling sheet, consult the [Compliance API Usage Example](https://github.com/Hiviexd/tournament-tracker/wiki/Compliance-API-Example-Usage) article.

>[!NOTE]
> If you're experiencing any issues, or want to report a bug, [open a GitHub issue](https://github.com/Hiviexd/tournament-tracker/issues/new) or contact me on Discord (hivie).

## Base URL

The base URL for the API is: `https://tcomm.hivie.tn/api/{endpoint}`

## Authentication

All API requests must include an API key in the `Authorization` header:

```text
Authorization: Bearer YOUR_API_KEY
```

## Creating an API Key

1. Log in to [the Tournament Tracker website](https://tcomm.hivie.tn/) with your osu! account

![](https://nats.are-la.me/4ZKGWQN.png)

2. Navigate to Settings, you'll find the "API Keys" section

![](https://nats.are-la.me/8ZDh4qr.gif)

3. Provide a descriptive name for your key
4. Select the required scopes (see [Scopes](#scopes) below)
5. Click "Generate API Key"

<img width="632" height="438" alt="image" src="https://github.com/user-attachments/assets/87f3f7eb-32d6-4e00-8707-f1914d7f0f82" />

> [!IMPORTANT]
> The raw API key is only shown once after creation. Save it securely as it cannot be retrieved later.

## Scopes

| Scope | Description | Access Level |
|-------|-------------|--------------|
| `compliance:read` | Access mappool compliance checking | Read |
| `tournaments:read` | Access tournament data and listings | Read |
| `votings:read` | Access public voting data and results | Read |
| `resources:read` | Access resource library | Read |
| `users:read` | Access your own user profile data | Read |
| `tickets:read` | Access ticket/report data | Read |

## Rate Limits

The API allows for **100 requests per 10 minutes**. Rate limit headers are included in responses:

- `RateLimit-Limit`: Maximum requests allowed
- `RateLimit-Remaining`: Requests remaining in current window
- `RateLimit-Reset`: Time when the rate limit resets

>[!NOTE]
> If these rate limits are posing an issue to your use case, reach out to me on Discord (hivie) and we'll figure something out.

## Available Endpoints

### Compliance

#### Check Beatmap Compliance

```http
POST /api/compliance/validate
```

**Required Scope:** `compliance:read`

**Request Body:**

- `input`: list of beatmap (not beatmapset) IDs, and/or URLs. Separators like spaces, commas, and newlines are supported

**Response:**

```jsonc
{
  "message": "Beatmaps validated successfully!",
  "allowed": [...], // IValidationResult []
  "partial": [...], // IValidationResult []
  "disallowed": [...], // IValidationResult []
  "errors": [...], // string[] (beatmap IDs that were not found in the response)
}
```

*References:*

- [IValidationResult](https://github.com/Hiviexd/tournament-tracker/blob/1b4a27cabdd600fdf90d2c25493620bcebaabc22/interfaces/ComplianceApi.ts#L1)

### Tournaments

#### Search Tournaments

```http
GET /api/tournaments
```

**Required Scope:** `tournaments:read`

**Query Parameters:**

- `search` (string): Search tournaments by name or tags
- `mode` (string): Filter by game mode (`osu`, `taiko`, `catch`, `mania`)
- `host` (string): Filter by host's osu! username or ID
- `type` (string): Filter by tournament type (`tournament`, `contest`)
- `status` (string): Filter by [official support status](https://github.com/Hiviexd/tournament-tracker/blob/main/interfaces/Tournament.ts#L11)
- `state` (string): Filter by state (`active` by default, can specify `archived` or `all`)
- `page` (number): Page number (default: 1)

**Response:**

```jsonc
{
  "tournaments": [...], // A censored version of ITournament[]
  "totalCount": 150,
  "currentPage": 1,
  "totalPages": 15
}
```

*References:*

- [ITournament](https://github.com/Hiviexd/tournament-tracker/blob/main/interfaces/Tournament.ts#L53)

#### Get Tournament by ID

```http
GET /api/tournaments/{tournamentId}
```

**Required Scope:** `tournaments:read`

**Path Parameters:**

- `tournamentId` (string): Tournament's MongoDB document ID

**Response:**

```jsonc
{
  "tournament": { ... }, // A censored version of ITournament
}
```

*References:*

- [ITournament](https://github.com/Hiviexd/tournament-tracker/blob/main/interfaces/Tournament.ts#L53)

### Votings

#### Search Votes

```http
GET /api/votes
```

**Required Scope:** `votings:read`

**Query Parameters:**

- `title` (string): Search votes by title
- `category` (string): Filter by voting category
- `assignedGroup` (string): Filter by assigned group (`tc` or `cc`)
- `page` (number): Page number (default: 1)

**Response:**

```jsonc
{
  "votings": [...], // A censored version of IVoting[]
  "totalCount": 150,
  "currentPage": 1,
  "totalPages": 15
}
```

*References:*

- [IVoting](https://github.com/Hiviexd/tournament-tracker/blob/main/interfaces/Voting.ts#L55)

#### Get Vote by ID

```http
GET /api/votes/{voteId}
```

**Required Scope:** `votings:read`

**Path Parameters:**

- `voteId` (string): Vote's MongoDB document ID

**Response:**

```jsonc
{
  ..., // A censored version of IVoting
}
```

*References:*

- [IVoting](https://github.com/Hiviexd/tournament-tracker/blob/main/interfaces/Voting.ts#L55)

### Resources

#### Get Resources

```http
GET /api/resources
```

**Required Scope:** `resources:read`

**Query Parameters:**

- `search` (string): Search resources by name or description
- `author` (string): Filter by author's osu! username or ID
- `category` (string): Filter by [category](https://github.com/Hiviexd/tournament-tracker/blob/main/interfaces/Resource.ts#L4)
- `type` (string): Filter by [type](https://github.com/Hiviexd/tournament-tracker/blob/main/interfaces/Resource.ts#L6) (`official` or `community`)
- `page` (number): Page number (default: 1)

**Response:**

```jsonc
{
  "resources": [...], // IResource[]
  "totalCount": 150,
  "currentPage": 1,
  "totalPages": 15
}
```

*References:*

- [IResource](https://github.com/Hiviexd/tournament-tracker/blob/main/interfaces/Resource.ts#L26)

### Users

#### Get Current User

```http
GET /api/users/me
```

**Required Scope:** `users:read`

**Response:**

```jsonc
{
  ..., // IUser
}
```

*References:*

- [IUser](https://github.com/Hiviexd/tournament-tracker/blob/main/interfaces/User.ts#L30)

### Tickets/Reports

> [!NOTE]
> Tickets and reports are the same entity, they're differentiated by the `type` field.

#### Search Tickets/Reports

```http
GET /api/tickets
```

**Required Scope:** `tickets:read`

**Query Parameters:**

> [!IMPORTANT]
> Querying reports is not possible, you'll only get reports that you own if you set `type` to `report`, other queries are ignored.

- `type` (string): Filter by ticket type (`ticket` or `report`)
- `title` (string): Search by title or content
- `assignedGroup` (string): Filter by assigned group (`tc` or `cc`)
- `showOwn` (string): Filter by own tickets (`true` or `false`)
- `isActive` (string): Filter by state (`true` or `false`)
- `page` (number): Page number (default: 1)

**Response:**

```jsonc
{
  "tickets": [...], // A censored version of ITicket[]
  "totalCount": 150,
  "currentPage": 1,
  "totalPages": 15
}
```

*References:*

- [ITicket](https://github.com/Hiviexd/tournament-tracker/blob/main/interfaces/Ticket.ts#L31)

#### Get Ticket/Report by ID

```http
GET /api/tickets/{ticketId}
```

**Required Scope:** `tickets:read`

**Path Parameters:**

- `ticketId` (string): Ticket/Report's MongoDB document ID

**Response:**

```jsonc
{
  ..., // A censored version of ITicket
}
```

*References:*

- [ITicket](https://github.com/Hiviexd/tournament-tracker/blob/main/interfaces/Ticket.ts#L31)

## Error Responses

### Authentication Errors

#### 401 Unauthorized

```jsonc
{
  "error": "Invalid or revoked API key"
}
```

#### 403 Forbidden

```jsonc
{
  "error": "Missing required scope"
}
```

#### 403 Forbidden (CORS)

```jsonc
{
  "error": "Access denied. This endpoint is only accessible from the client application or with a valid API key."
}
```

### Rate Limiting

#### 429 Too Many Requests

```jsonc
{
  "error": "Rate limit exceeded"
}
```

### General Errors

#### 400 Bad Request

```jsonc
{
  "error": "Validation error"
}
```

#### 404 Not Found

```jsonc
{
  "error": "API endpoint not found"
}
```

#### 500 Internal Server Error

```jsonc
{
  "error": "Something went wrong!"
}
```

## Examples

### Python Example

```python
import requests
import time

class TournamentTrackerAPI:
    def __init__(self, api_key, base_url="https://tcomm.hivie.tn"):
        self.api_key = api_key
        self.base_url = base_url
        self.headers = {
            "Authorization": f"Bearer {api_key}",
            "Content-Type": "application/json"
        }
    
    def get_tournaments(self, **params):
        response = requests.get(
            f"{self.base_url}/api/tournaments/",
            headers=self.headers,
            params=params
        )
        response.raise_for_status()
        return response.json()
    
    def get_tournament(self, tournament_id):
        response = requests.get(
            f"{self.base_url}/api/tournaments/{tournament_id}",
            headers=self.headers
        )
        response.raise_for_status()
        return response.json()

# Usage
api = TournamentTrackerAPI("your-api-key")
tournaments = api.get_tournaments(search="Suiji", status="badgeApproved", state="all")
```

### JavaScript Example

```javascript
class TournamentTrackerAPI {
    constructor(apiKey, baseUrl = 'https://tcomm.hivie.tn') {
        this.apiKey = apiKey;
        this.baseUrl = baseUrl;
        this.headers = {
            'Authorization': `Bearer ${apiKey}`,
            'Content-Type': 'application/json'
        };
    }
    
    async getTournaments(params = {}) {
        const url = new URL(`${this.baseUrl}/api/tournaments/`);
        Object.keys(params).forEach(key => 
            url.searchParams.append(key, params[key])
        );
        
        const response = await fetch(url, {
            headers: this.headers
        });
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        return await response.json();
    }
    
    async getTournament(tournamentId) {
        const response = await fetch(
            `${this.baseUrl}/api/tournaments/${tournamentId}`,
            { headers: this.headers }
        );
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        return await response.json();
    }
}

// Usage
const api = new TournamentTrackerAPI('your-api-key');
const tournaments = await api.getTournaments({ search: 'Suiji', status: 'badgeApproved', state: 'all' });
```

### Google Sheets Example for Mappool Compliance purposes

Consult [this article](https://github.com/Hiviexd/tournament-tracker/wiki/Compliance-API-Example-Usage) for a comprehensive guide on how to use the Mappool Compliance API in your mappooling sheets.
