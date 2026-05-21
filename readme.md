Mini Banking System - Transaction Flow and Distribution Planning
# Part 1 - Transaction Management
## 1. Concurrency Issue

In this banking system, two users may try to transfer money from the same account at the same time.

The main concurrency problem that can happen is:

Lost Update

Example:

Transaction T1 reads balance = 1000
Transaction T2 also reads balance = 1000
T1 subtracts 200 → new balance = 800
T2 subtracts 300 → new balance = 700

The final balance becomes incorrect because one update overwrites the other.

## 2. Locking Mechanism

To avoid this problem, I would use:

Exclusive Lock (Write Lock)

When one transaction updates an account:

Other transactions cannot modify the same account until the first transaction finishes.
This prevents simultaneous writes on the same data.

Example:

T1 locks Account A
T1 updates balance
T1 commits transaction
T1 unlocks Account A
## 3. Locking Strategy

I would use:

Pessimistic Locking

Reason:

In banking systems, data accuracy is very important.

Pessimistic locking prevents conflicts before they happen by locking data immediately.

This is safer for money transfers because:

Transactions are sensitive
Data inconsistency cannot be accepted
Multiple users may access the same account simultaneously
## 4. Transaction Schedule Table
Unsafe Schedule Example
Step	Transaction T1	Transaction T2
1	Read Balance = 1000	
2		Read Balance = 1000
3	Write Balance = 800	
4		Write Balance = 700
Result

Final balance becomes incorrect.

Unsafe Schedule

Safe Schedule Example Using Locking
Step	Transaction T1	Transaction T2
1	Lock Account	
2	Read Balance = 1000	
3	Write Balance = 800	
4	Unlock Account	
5		Lock Account
6		Read Balance = 800
7		Write Balance = 500
8		Unlock Account
Result

Final balance is correct.

✔ Safe Schedule
---
# Part 2 - Distributed Database Planning
## 1. Horizontal Fragmentation Strategy

The Customers table can be fragmented based on branch location.

Example
Tunis Fragment
Customers_Tunis
WHERE branch = 'Tunis'
Sousse Fragment
Customers_Sousse
WHERE branch = 'Sousse'
Sfax Fragment
Customers_Sfax
WHERE branch = 'Sfax'

This allows each branch to manage its own customers locally.

## 2. Vertical Fragmentation

One column that can be separated is:

Login Information

Example columns:

email
password
username

These can be stored in a separate table:

Customer_Login

Reason:

Better security
Easier authentication management
Sensitive data separated from customer profile data
## 3. Data Replication

The following data should be replicated across all branches:

Data	Reason
Customer Info	Access customer details from any branch
Account Balances	Ensure updated balances everywhere
Transaction History	Track operations globally
Why Replication is Important
Improves availability
Faster access to data
Better fault tolerance
Branches continue working even if one server fails
## 4. Allocation Strategy

I would use:

Dynamic Allocation

Reason:

Transaction history grows continuously and access patterns may change over time.

Dynamic allocation allows:

Better scalability
Load balancing
Efficient storage management
Flexible resource usage

This is more suitable for banking systems with many daily transactions.
---
# Conclusion

In this checkpoint, I studied how banking systems manage concurrent transactions and distributed databases.

