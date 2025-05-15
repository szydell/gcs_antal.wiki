This document describes the external interfaces for GCS Antal, a NATS-GitLab Authentication Service.

## Overview

GCS Antal provides an authentication bridge between NATS messaging and GitLab credentials, allowing users to authenticate to NATS services using their GitLab Personal Access Tokens.

## Interfaces

GCS Antal exposes several interfaces:

1. HTTP REST API endpoints for monitoring and management
2. NATS Authentication Callout interface
3. Configuration interface via YAML

## HTTP REST API

### Health Check Endpoint

**Endpoint:** `GET /health`

**Purpose:** Provides service health status information for monitoring systems.

**Response:**
```json
{
  "status": "UP",
  "version": "1.0.0",
  "uptime": "3h21m15s",
  "checks": [
    {
      "name": "gitlab",
      "status": "UP"
    },
    {
      "name": "nats",
      "status": "UP"
    }
  ]
}
```
**Status Codes:**
- `200 OK`: Service is healthy and operating normally
- `503 Service Unavailable`: Service is experiencing issues

### Metrics Endpoint
**Endpoint:** `GET /metrics`
**Purpose:** Exposes Prometheus-compatible metrics for monitoring.
**Response Format:** Plain text in Prometheus exposition format
**Example Response:**
```
# HELP gcs_antal_requests_total Total number of authentication requests processed
# TYPE gcs_antal_requests_total counter
gcs_antal_requests_total 1274

# HELP gcs_antal_request_duration_seconds Time taken to process authentication requests
# TYPE gcs_antal_request_duration_seconds histogram
gcs_antal_request_duration_seconds_bucket{le="0.005"} 427
gcs_antal_request_duration_seconds_bucket{le="0.01"} 923
gcs_antal_request_duration_seconds_bucket{le="0.025"} 1196
gcs_antal_request_duration_seconds_bucket{le="0.05"} 1253
gcs_antal_request_duration_seconds_bucket{le="0.1"} 1262
gcs_antal_request_duration_seconds_bucket{le="0.25"} 1269
gcs_antal_request_duration_seconds_bucket{le="0.5"} 1272
gcs_antal_request_duration_seconds_bucket{le="1"} 1273
gcs_antal_request_duration_seconds_bucket{le="2.5"} 1274
gcs_antal_request_duration_seconds_bucket{le="5"} 1274
gcs_antal_request_duration_seconds_bucket{le="10"} 1274
gcs_antal_request_duration_seconds_bucket{le="+Inf"} 1274
gcs_antal_request_duration_seconds_sum 15.343048
gcs_antal_request_duration_seconds_count 1274

# HELP gcs_antal_gitlab_requests_total Total number of GitLab API requests made
# TYPE gcs_antal_gitlab_requests_total counter
gcs_antal_gitlab_requests_total 1274

# HELP gcs_antal_authentication_failures_total Total number of failed authentication attempts
# TYPE gcs_antal_authentication_failures_total counter
gcs_antal_authentication_failures_total{reason="invalid_token"} 42
gcs_antal_authentication_failures_total{reason="expired_token"} 7
gcs_antal_authentication_failures_total{reason="gitlab_api_error"} 3
```
## NATS Authentication Callout Interface
GCS Antal implements the NATS Authentication Callout protocol to provide authentication services.
### Authentication Request
**Input Format:** JSON
**Example Input:**
```json
{
"server_id": "NAABZV7ZOCPLQS6B3FV4JOFQN4VYXTAU4YJAUI2TQTY2SBX36CUW6CKF",
"bearer_token": "glpat-xxxxxxxxxxxxxxxxxx",
"client_info": {
"host": "192.168.1.10",
"id": 14,
"name": "NATS Client",
"lang": "go",
"version": "1.3.0",
"client_id": "client-123",
"client_type": "client"
}
}
```

**Fields:**
- `server_id`: The ID of the NATS server making the request
- `bearer_token`: The GitLab Personal Access Token provided by the client
- `client_info`: Information about the connecting client

### Authentication Response
**Output Format:** JSON
**Example Output:**
```json
{
  "user_nkey": "",
  "bearer_token": "",
  "issuer_account": "APP",
  "user_jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user_permissions": {
    "publish": {
      "allow": ["topic.>", "_INBOX.>", "user.john", "user.john.>", "global.>"],
      "deny": ["private.>"]
    },
    "subscribe": {
      "allow": ["topic.>", "_INBOX.>", "user.john", "user.john.>", "global.>"],
      "deny": ["private.>", "user.!john.private.>"]
    }
  }
}
```
**Fields:**
- `user_jwt`: JWT token containing user authentication and permission details
- `issuer_account`: The NATS account under which this user will operate
- `user_permissions`: The granted permissions for publish/subscribe operations

## Configuration Interface
GCS Antal is configured via a YAML configuration file.
### Input File Format
**File:** `config.yaml`
```yaml
# Server configuration
server:
  host: "0.0.0.0"
  port: 8080
  timeout: 10

# GitLab configuration
gitlab:
  url: "https://gitlab.example"
  timeout: 5

# NATS configuration
nats:
  url: "nats://localhost:4222"
  user: "auth"
  pass: "auth"
  audience: "APP"
  issuer_seed: "SAXXXXXX..."
  xkey_seed: ""
  permissions:
    publish:
      allow:
        - "topic.>"
        - "_INBOX.>"
        - "user.{{.Username}}"
        - "user.{{.Username}}.>"
        - "global.>"
      deny:
        - "private.>"
    subscribe:
      allow:
        - "topic.>"
        - "_INBOX.>"
        - "user.{{.Username}}"
        - "user.{{.Username}}.>"
        - "global.>"
      deny:
        - "private.>"
        - "user.!{{.Username}}.private.>"

# Logging configuration
logging:
  level: "info"

# Sentry configuration (optional)
sentry:
  dsn: ""
  environment: "development"
  sample_rate: 1.0
  enable_tracing: false
  debug: false
```

### Configuration Sections
#### Server Configuration
Controls the HTTP server settings:
- `host`: The IP address to bind to (default: "0.0.0.0")
- `port`: The port to listen on (default: 8080)
- `timeout`: Request timeout in seconds (default: 10)

#### GitLab Configuration
Settings for GitLab integration:
- `url`: URL of your GitLab instance (no trailing slash)
- `timeout`: Timeout for GitLab API requests in seconds

#### NATS Configuration
Settings for NATS server connectivity and authentication:
- `url`: NATS server URL
- `user`: Username for connecting to NATS
- `pass`: Password for connecting to NATS
- `audience`: Default audience for user claims
- : Private key for signing responses `issuer_seed`
- : Optional encryption key `xkey_seed`
- `permissions`: Default permission templates for authenticated users

#### Logging Configuration
Controls the logging behavior:
- `level`: Log level (debug, info, warn, error)

#### Sentry Configuration (Optional)
Error reporting integration:
- `dsn`: Sentry DSN (empty to disable)
- `environment`: Environment name
- : Sample rate for error reporting `sample_rate`
- : Whether to enable detailed tracing `enable_tracing`
- `debug`: Enable debug mode for Sentry

## Template Variables
GCS Antal supports template variables in permission settings:

| Variable | Description | Example Usage |
| --- | --- | --- |
| `{{.Username}}` | Authenticated GitLab username | `user.{{.Username}}.>` |
When a user is authenticated, these templates are rendered with the user's details before being applied as permissions.
## Error Responses
### Authentication Errors
**Format:** JSON
**Example Error Response:**
```json
{
  "error": "authentication_failed",
  "message": "Invalid GitLab personal access token"
}
```
**Common Error Codes:**
- `authentication_failed`: The provided GitLab token is invalid or expired
- `gitlab_unavailable`: Unable to communicate with GitLab API
- `permission_denied`: The authenticated user does not have sufficient permissions
- `internal_error`: An unexpected internal error occurred

