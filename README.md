# Question
1 .Why My Design Avoids Overselling 
My design avoids overselling by never trusting application logic alone.
Instead, I let MongoDB enforce correctness.
 Inventory Update Is Atomic
When a user clicks Claim Discount, the inventory update happens like this:
•	I use a single database transaction
•	Inside the transaction, I update inventory with a condition:
Only increase claimedInventory if it is still less than totalInventory
So even if 10,000 users click at the same time, MongoDB guarantees:
•	Only one request can claim the last available inventory
•	Others automatically fail

2. Why it is  Idempotent:

Each request has a unique requestId. The backend checks if it’s already processed—if yes, it returns the same result and never deducts inventory again. This ensures retries, refreshes, or multiple clicks always produce the same outcome.

3 .Tradeoffs you Made ?
I prioritized data consistency and correctness over raw speed or advanced architecture. With Redis or Kafka, I could improve performance and scalability, but the core correctness guarantees would remain the same.

4 .What you would change with Redis / Kafka ?
   •	Redis: Use it to store inventory counters and request IDs in memory. This makes claims faster and can handle many users at the same time.
•	Kafka: Use it to process claims asynchronously. This lets the system handle spikes, do logging, and analytics without slowing down the main API.


   Example of Using Redis & Kafka
Current System (without Redis/Kafka)
•	10,000 users click “Claim Discount” at the same time.
•	Every request goes to MongoDB.
•	MongoDB handles all inventory updates and checks.
•	Works, but can be slower under heavy traffic.
