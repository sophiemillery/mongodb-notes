# Schema Validation
```javascript
db.createCollection("users", {
  validator: { $jsonSchema: { required: ["email"] } }
});
