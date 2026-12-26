# Transactions
```javascript
const session = db.getMongo().startSession();
session.startTransaction();
// operations
session.commitTransaction();
