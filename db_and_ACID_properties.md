# Database Transactions and ACID Properties

## 1. What is a Database Transaction?

A database transaction is a group of operations treated as one logical unit of work.

A transaction should either complete successfully or be rolled back if something goes wrong.

Consider a banking application where Rahul transfers ₹1,000 to Amit.

Two operations are required:

1. Deduct ₹1,000 from Rahul's account.
2. Add ₹1,000 to Amit's account.

Suppose the first operation succeeds but the second fails.

Rahul would lose ₹1,000 without Amit receiving it.

This is exactly the type of problem database transactions are designed to prevent.

## 2. Understanding ACID Properties

ACID represents four important properties of reliable database transactions:

- Atomicity
- Consistency
- Isolation
- Durability

Together, these properties help maintain database integrity.

## 3. Atomicity

**Atomicity means all operations within a transaction succeed together or fail together.**

Consider a money transfer:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 1000
WHERE account_id = 102;

COMMIT;
```

If an error occurs before the transaction commits, it can be rolled back:

```sql
ROLLBACK;
```

This prevents a partially completed transfer from being permanently applied.

Think of atomicity as an all-or-nothing rule.

## 4. Consistency

**Consistency ensures that a transaction moves the database from one valid state to another valid state.**

Suppose a banking application has this rule:

```text
Account balance must never be negative.
```

A transaction attempting to withdraw more money than the available balance should fail.

A database can enforce this rule using a constraint:

```sql
CREATE TABLE accounts (
    account_id INT PRIMARY KEY,
    balance DECIMAL(12, 2) NOT NULL,
    CHECK (balance >= 0)
);
```

The constraint prevents invalid balance values from being stored.

Consistency depends on correctly defined database constraints and application rules.

## 5. Isolation

**Isolation controls how concurrent transactions interact with each other.**

Imagine two users attempting to withdraw money from the same account at nearly the same time.

If transactions are not properly isolated, one transaction might read outdated information or overwrite another transaction's update.

This can cause problems such as:

- Dirty reads
- Non-repeatable reads
- Phantom reads
- Lost updates

Database systems provide isolation levels to control these behaviors.

Common SQL isolation levels include:

| Isolation Level | General behavior |
|---|---|
| Read Uncommitted | Allows the weakest isolation |
| Read Committed | Prevents dirty reads |
| Repeatable Read | Prevents dirty reads and non-repeatable reads |
| Serializable | Provides the strongest standard isolation level |

The exact behavior can vary between database systems.

Higher isolation generally reduces certain concurrency anomalies but may also reduce performance or increase contention.

## 6. Durability

**Durability means that once a transaction is successfully committed, its changes are preserved even if the system subsequently crashes.**

For example:

1. Rahul transfers ₹1,000.
2. The database commits the transaction.
3. The server suddenly loses power.
4. After recovery, the committed transfer should still be reflected in the database.

Database systems use mechanisms such as transaction logs and recovery procedures to provide durability.

## 7. Understanding COMMIT and ROLLBACK

Two important SQL commands are used to control transactions.

### COMMIT

Permanently applies the changes made by the current transaction.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE account_id = 101;

COMMIT;
```

### ROLLBACK

Cancels uncommitted changes made within the current transaction.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE account_id = 101;

ROLLBACK;
```

After rollback, the database returns to the state it had before the transaction began, subject to the database's transaction behavior.

## 8. Practical Example Using PostgreSQL

Let's create a simple banking table.

```sql
CREATE TABLE accounts (
    account_id INT PRIMARY KEY,
    account_holder VARCHAR(100),
    balance DECIMAL(12, 2) CHECK (balance >= 0)
);

INSERT INTO accounts VALUES
(101, 'Rahul', 5000),
(102, 'Amit', 3000);
```

Now perform a transfer:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 101
AND balance >= 1000;

UPDATE accounts
SET balance = balance + 1000
WHERE account_id = 102;

COMMIT;
```

For a production-quality transfer, the application must also verify that both accounts exist and that the expected rows were updated. It should roll back if either operation fails.

The database constraint protects against negative balances, while the transaction ensures the two updates are treated as one unit.

## 9. Why Are Transactions Important?

Transactions are widely used in systems where data accuracy matters.

Examples include:

- Banking and payment systems
- E-commerce order processing
- Inventory management
- Railway and airline reservations
- Student registration systems
- Hospital management systems

Consider an e-commerce application.

When a customer purchases a product, the system may need to:

1. Create an order.
2. Reduce available inventory.
3. Record the payment status.

If these operations are not handled correctly, the system may create inconsistent records.

Transactions help coordinate related database operations.

However, external services such as payment gateways cannot automatically be rolled back by a local database transaction. Distributed workflows often require additional patterns such as the Saga pattern.

## 10. Common Mistakes

1. Forgetting to commit a transaction.
2. Using transactions for operations that do not need to be grouped.
3. Ignoring errors during database operations.
4. Assuming transactions automatically solve every concurrency problem.
5. Keeping transactions open for unnecessarily long periods.
6. Not checking whether expected rows were actually updated.
7. Assuming a database transaction can reverse an external payment.

## 11. Active Recall Questions

Try answering these without looking at the notes.

**Q1.** What is a database transaction?

**Q2.** Explain all four ACID properties with examples.

**Q3.** Differentiate between COMMIT and ROLLBACK.

**Q4.** Why is isolation important when multiple users access the same database?

**Q5.** What is a dirty read?

**Q6.** Why is consistency important in a banking application?

**Q7.** What happens if a transaction fails before COMMIT?

**Q8.** Why can't a normal database rollback automatically reverse an external payment?

## 12. Practical Challenge: Banking Transaction System

Design a simple banking transaction using PostgreSQL.

Your system should support:

- Creating bank accounts.
- Depositing money.
- Withdrawing money.
- Transferring money between accounts.
- Preventing negative balances.
- Rolling back failed transfers.

### Additional challenge

Imagine two users attempt to withdraw money from the same account simultaneously.

Investigate how PostgreSQL's row-level locking and transaction isolation can help prevent incorrect account balances.

Useful PostgreSQL concept to explore:

```sql
SELECT *
FROM accounts
WHERE account_id = 101
FOR UPDATE;
```

This locks the selected row against conflicting updates until the transaction ends.

## Final Takeaway

Database transactions help ensure that related operations are executed reliably.

ACID properties provide a foundation for maintaining data integrity, handling concurrent operations, and recovering from failures.

A reliable backend is not simply one that processes requests quickly. It must also protect the correctness of the data it manages.
