# Parallel Movie Ticket Booking System (Java)

![Java](https://img.shields.io/badge/Java-Swing%20GUI-orange)
![Concurrency](https://img.shields.io/badge/Concurrency-Multithreading-blue)

A desktop application in which **several users book seats for the same movie at the same time**. You choose how many users to simulate; each one gets its own window running on its own thread, shared seat state is protected with a lock so a seat cannot be booked twice, and every window's seat map updates live.

> Forked from [Judyzox/parallel-processing-movie-booking-system](https://github.com/Judyzox/parallel-processing-movie-booking-system) as part of a parallel-processing course project.

## Concurrency design

- **Thread per user**: `mainPage` asks for a number of users and starts one `gui` thread (a `Thread` subclass) per user, so bookings happen concurrently
- **Mutual exclusion**: seat state lives in `Ticket.java` behind a `ReentrantLock`, using `tryLock` with a 1-second timeout so a thread never blocks forever
- **No double booking**: the "is this seat free?" check and the update happen in a single critical section
- **Live GUI updates**: `PropertyChangeSupport` (observer pattern) notifies every open window when a seat changes
- **Seat map**: a 5 x 5 grid that also records who reserved each seat

## Project structure

| File | Role |
|---|---|
| `PP.java` | Entry point |
| `mainPage.java` | Main window and navigation |
| `gui.java` | Seat-selection GUI |
| `Ticket.java` | Thread-safe booking logic and seat state |

## Run

Requires JDK 11 or newer.

```bash
javac -d out *.java
java -cp out com.mycompany.pp.PP
```

(Or open the project in NetBeans, where `PP` is the main class.)

## Ideas for next steps

- [ ] Unit tests that fire many threads at the same seat and assert exactly one succeeds
- [ ] Per-showtime seat maps and persistent storage
- [ ] Replace the global lock with per-seat locks to increase parallelism
