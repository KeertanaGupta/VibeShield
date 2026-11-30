# VibeShield API — Draft Endpoints

Every shape below is a placeholder, marked **TO BE AGREED**, following the API flow in [architecture.md §7](architecture.md#7-api-flow). Owners must agree the final request/response shapes here before building against them (see `CLAUDE.md` team rules).

## Health

### `GET /api/health/`
Owner: Chitresh (built in Feature 0).

**Response — TO BE AGREED**
```json
{
  "status": "ok",
  "database": "ok",
  "redis": "ok"
}
```

## Projects

### `POST /api/projects/`
Create a VibeShield project.

**Request — TO BE AGREED**
```json
{
  "name": "string"
}
```

**Response — TO BE AGREED**
```json
{
  "id": "uuid",
  "name": "string",
  "owner": "uuid",
  "created_at": "datetime"
}
```

### `POST /api/projects/{id}/repository/`
Connect an authorized GitHub repository to a project.

**Request — TO BE AGREED**
```json
{
  "github_url": "string",
  "default_branch": "string"
}
```

**Response — TO BE AGREED**
```json
{
  "id": "uuid",
  "project": "uuid",
  "github_url": "string",
  "default_branch": "string"
}
```

## Scans

### `POST /api/scans/`
Create a security scan for a project.

**Request — TO BE AGREED**
```json
{
  "project": "uuid"
}
```

**Response — TO BE AGREED**
```json
{
  "id": "uuid",
  "project": "uuid",
  "status": "queued",
  "created_at": "datetime"
}
```

### `GET /api/scans/{id}/`
Retrieve scan status and summary.

**Response — TO BE AGREED**
```json
{
  "id": "uuid",
  "status": "string",
  "started_at": "datetime",
  "finished_at": "datetime",
  "findings_count": 0
}
```

## Findings

### `GET /api/scans/{id}/findings/`
List findings for a scan.

**Response — TO BE AGREED**
```json
[
  {
    "id": "uuid",
    "category": "string",
    "severity": "string",
    "confidence": "string",
    "status": "string",
    "owasp_category": "string",
    "cwe_id": "string"
  }
]
```

### `GET /api/findings/{id}/`
Retrieve a single finding with its evidence.

**Response — TO BE AGREED**
```json
{
  "id": "uuid",
  "category": "string",
  "severity": "string",
  "confidence": "string",
  "status": "string",
  "evidence": []
}
```

## Agents

### `GET /api/scans/{id}/tasks/`
List agent tasks for a scan (orchestrator/audit view).

**Response — TO BE AGREED**
```json
[
  {
    "id": "uuid",
    "type": "string",
    "agent": "string",
    "status": "string",
    "attempt_count": 0
  }
]
```

## Remediation

### `GET /api/findings/{id}/patches/`
List patch versions proposed for a finding.

**Response — TO BE AGREED**
```json
[
  {
    "id": "uuid",
    "version": 1,
    "diff": "string",
    "status": "string"
  }
]
```

### `POST /api/patches/{id}/approval/`
Record a human approval/rejection decision for a patch.

**Request — TO BE AGREED**
```json
{
  "decision": "approved | rejected",
  "comment": "string"
}
```

**Response — TO BE AGREED**
```json
{
  "id": "uuid",
  "patch": "uuid",
  "decision": "string",
  "decided_by": "uuid",
  "decided_at": "datetime"
}
```

## Integrations

### `POST /api/patches/{id}/pull-request/`
Create a GitHub pull request for an approved patch. Requires an existing `Approval` record.

**Response — TO BE AGREED**
```json
{
  "id": "uuid",
  "patch": "uuid",
  "github_url": "string",
  "pr_number": 0,
  "status": "open"
}
```
