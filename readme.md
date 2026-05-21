# Mini Banking System - Transaction Flow and Distribution Planning

## Part 1 - Transaction Management

### 1. Concurrency Issue

In this banking system, two users may try to transfer money from the same account at the same time.

This can cause a **Lost Update** problem.

Example:
- Transaction 1 reads balance = 1000
- Transaction 2 reads balance = 1000
- Transaction 1 transfers 200
- Transaction 2 transfers 300
- One transaction may overwrite the other update, causing an incorrect balance.

Another possible issue is a **Dirty Read**, where one transaction reads uncommitted data from another transaction.

---

## 2. Locking Mechanism

To prevent concurrency problems, the system can use:

- Shared Lock (S-Lock) for reading balances
- Exclusive Lock (X-Lock) for updating balances

Example:
- When a transfer operation starts, the account receives an Exclusive Lock.
- Other transactions must wait until the operation finishes.

This prevents simultaneous updates on the same account.

---

## 3. Locking Strategy

I would use **Pessimistic Locking**.

### Reason

Banking systems manage sensitive financial data where consistency is very important.

Pessimistic locking assumes conflicts can happen frequently and blocks access immediately to avoid data corruption.

This approach is safer for money transfer operations.

---

## 4. Concurrent Transactions Schedule

### Example Transactions

- T1 transfers 200 DT
- T2 transfers 300 DT

Initial Balance = 1000 DT

| Step | Transaction 1 | Transaction 2 |
|------|----------------|----------------|
| 1 | Read balance = 1000 | |
| 2 | Lock account | |
| 3 | Update balance = 800 | |
| 4 | Commit | |
| 5 | Unlock account | |
| 6 | | Read balance = 800 |
| 7 | | Lock account |
| 8 | | Update balance = 500 |
| 9 | | Commit |
| 10 | | Unlock account |

### Is the Schedule Safe?

Yes, the schedule is safe because:
- only one transaction updates the account at a time
- locks prevent simultaneous modifications
- the final balance remains correct

Final Balance = 500 DT

---

# Part 2 - Distributed Database Planning

## 1. Horizontal Fragmentation Strategy

The Customers table can be divided based on branch location.

### Tunis Fragment

| customer_id | name | branch |
|-------------|------|---------|
| 1 | Ahmed | Tunis |
| 2 | Sara | Tunis |

### Sousse Fragment

| customer_id | name | branch |
|-------------|------|---------|
| 3 | Ali | Sousse |

### Sfax Fragment

| customer_id | name | branch |
|-------------|------|---------|
| 4 | Mariem | Sfax |

### Reason

This reduces network traffic and improves performance because each branch mainly accesses its own customer data.

---

## 2. Vertical Fragmentation

Sensitive columns such as:
- email
- password
- login credentials

can be separated into another table.

### Example

#### Customers Table

| customer_id | name | phone |
|-------------|------|--------|

#### LoginInfo Table

| customer_id | email | password |
|-------------|-------|-----------|

### Reason

This improves:
- security
- organization
- access control

---

## 3. Data Replication

The following data should be replicated across all branches:

### Customer Information
Customers may access services from any branch.

### Account Balances
Balances must remain synchronized to avoid incorrect transactions.

### Reason

Replication improves:
- availability
- reliability
- faster access

---

## 4. Allocation Strategy for Transaction History

I would use **Dynamic Allocation**.

### Reason

Transaction history grows continuously and workload changes between branches.

Dynamic allocation allows:
- better scalability
- flexible storage management
- improved performance

---

# Conclusion

In this checkpoint, we analyzed:
- concurrency problems
- locking mechanisms
- safe transaction scheduling
- fragmentation strategies
- replication techniques
- distributed database planning

Using pessimistic locking and distributed database strategies helps maintain consistency, security, and performance in banking systems.
