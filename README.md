# MC Salesforce Lead Sync API

A MuleSoft System API that synchronizes Lead records between Salesforce and a relational database. The API ensures reliable lead creation using idempotent processing, transactional execution, and rollback mechanisms.

---

## Features

- Create Salesforce Lead
- Store Lead information in Database
- Idempotent Message Validation
- Transaction Management
- Rollback on Database Failure

---


## API Endpoint

### Create Lead

```
POST /api/leadsync
```

Sample Request

```json
{
  "Firstname":"John",
  "Lastname":"Doe",
  "Email":"john@example.com",
  "Company":"ABC Pvt Ltd"
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Lead created successfully."
}
```

---

## Error Handling

The API handles:

- Salesforce Connectivity Errors
- Database Errors
- Duplicate Lead Requests
- Validation Errors
- Internal Server Errors

---

## Author

Birundha K
