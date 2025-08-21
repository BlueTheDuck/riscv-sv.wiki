The Avalon MM interface is very versatile, allowing many different configurations of pipelining and burst transfers. The memory modules implement the following configuration:

- No burst
- Variable delay pipeline
- One request at a time

As such, the instruction manager interface can only request one word (32 bits) at a time, but will wait as long as needed for it to complete;
The data manager can read and write from one byte to a full word at a time, and will wait until the request is completed.

The modules in chage of implementing this protocol can be summarised with the following state machine diagrams

<img width="657" height="630" alt="image" src="https://github.com/user-attachments/assets/e0fb7189-75d3-4ce6-9d5c-d31391778b70" />

When `IDLE` the module outputs the last value read from the bus

