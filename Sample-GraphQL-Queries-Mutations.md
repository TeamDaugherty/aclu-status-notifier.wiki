## Get Complaint Query
```json
{
  Complaint(id: "2020-001") {
    id,
    complaintStatus,
    emailAddress,
    complaintUpdated{ 
      statusTo,
      statusFrom,
      dateUpdated,
      updatedBy
    },
  }
}
```

## Update Complaint Mutation
```json
mutation update($id: ID!, $c: ComplaintUpdate!){
  UpdateComplaint(id: $id, complaint: $c){
    id,
    emailAddress
  }
}
```

#### Query Variables 
```
{
    "id": "2020-001",
    "c": {
      "complaintStatus": "Next Status",
      "emailAddress": "Updated ID"
    }
}

```
