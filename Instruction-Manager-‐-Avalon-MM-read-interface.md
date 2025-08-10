The Avalon MM interface is very versatile, allowing many different configurations of pipelining and burst transfers. The CPU here developed implements the following configuration:

- No burst
- Variable delay pipeline
- One request at a time

As such, the instruction manager interface can only request one word (32 bits) at a time, but will wait as long as needed for it to complete.

The module in chage of implementing this protocol can be summarised with the following state machine diagram

<img width="684" height="180" alt="image" src="https://github.com/user-attachments/assets/182c6470-3b4b-456b-bd48-423dbce489f5" />

When `IDLE` the module outputs the last value read from the bus

