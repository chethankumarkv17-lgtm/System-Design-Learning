
# Phase 4 - Topic 4: REST vs GraphQL

## 1. What is REST?

REST (Representational State Transfer) is an architectural style for designing APIs.

It commonly uses HTTP methods and resource-based endpoints.

### Common HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create data |
| PUT | Replace data |
| PATCH | Partially update data |
| DELETE | Delete data |

### Advantages
- Simple to understand
- Widely supported
- Easy HTTP caching
- Good tooling and documentation

### Disadvantages
- Can cause over-fetching
- Can cause under-fetching
- Multiple requests may be needed

## 2. What is GraphQL?

GraphQL is a query language for APIs and a runtime for fulfilling queries.

The client specifies exactly which fields it needs.

Example:

```graphql
query {
  student(id: 101) {
    name
    courses {
      title
    }
  }
}
```

### Advantages
- Clients request specific fields
- Can retrieve related data in one query
- Useful for multiple client types
- Strong schema and type system

### Disadvantages
- More complex server implementation
- Caching needs extra planning
- Complex queries can overload servers
- Requires query depth and complexity limits

## 3. REST vs GraphQL

| Feature | REST | GraphQL |
|---|---|---|
| Structure | Multiple endpoints | Commonly one endpoint |
| Data selection | Endpoint-defined | Client-selected fields |
| Over-fetching | Can happen | Can be reduced |
| Under-fetching | Can happen | Can be reduced |
| Caching | HTTP caching is straightforward | Needs additional planning |
| Complexity | Usually simpler | Usually more complex |

## 4. Important Terms

### Over-fetching
Receiving more data than the client needs.

### Under-fetching
Not receiving all required data from one request, so additional requests are needed.

## 5. When to Use

REST:
- Simple CRUD applications
- Resource-based APIs
- Standard web services

GraphQL:
- Complex related data
- Multiple clients with different data requirements
- Applications requiring flexible data selection

## 6. Summary

REST uses resource-based endpoints.

GraphQL lets clients request specific fields.

Neither is universally better. Choose based on application requirements.
