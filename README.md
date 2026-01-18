# Order State Machine & Recovery System

> A deliberately incomplete order system that focuses on **recoverability under partial failure**, not happy-path completion.

This project explores how an order system should behave **when things inevitably go wrong**: timeouts, expired reservations, duplicated events, and situations where automated decisions are riskier than stopping.

---

## Why This Project Exists

Most sample e-commerce systems assume:

* requests succeed,
* events arrive in order,
* retries eventually work.

Real systems do not.

This project is built around a single question:

> **When an order becomes inconsistent, how do we bring it back to a state where it can move forward safely?**

Not faster.
Not automatically.
**Safely.**

---

