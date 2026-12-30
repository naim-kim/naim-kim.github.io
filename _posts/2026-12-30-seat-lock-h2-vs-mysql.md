---
title: "My seat lock passed on H2 and failed on MySQL"
categories: [notes]
tags: [spring-boot, mysql, concurrency, testing]
---

[tayo_BE](https://github.com/naim-kim/tayo_BE) is the backend of a campus carpool app. A ride has a fixed number of seats, and the rule is simple: never let more guests join than there are seats.

I had a row lock and a race test for this, and the test passed. It passed because it ran on H2.

## What the code did

Joining a ride looked like this:

1. Read the user.
2. Lock the ride row (`SELECT … FOR UPDATE`).
3. Check that the user hasn't joined yet, count the guests, and add the new one.

The lock was there, so I assumed joins were checked one at a time.

## What happened on MySQL

I pointed the same race test at MySQL 8.4. It failed in all 13 runs. In the runs where the count was recorded, 6 guests had joined a ride with 2 seats.

The cause was the first step. MySQL's default isolation level, REPEATABLE READ, fixes a transaction's snapshot at its first plain read. That was the user lookup, before the lock. So a request that waited for the lock still counted guests from its old snapshot, and missed everyone who had joined while it waited. The same gap let one user join twice.

H2 defaults to READ COMMITTED, where each read sees what was committed before it. The count after the lock was fresh, so the test passed.

Updating a ride had a related gap: it counted guests without taking the lock, so shrinking a ride and a join could both succeed.

## The fix

```java
@Transactional
public GuestDTO addGuestToRide(CreateGuestRequest request) {
    // Must be the first read: on MySQL (REPEATABLE READ) an earlier plain SELECT would fix the
    // snapshot, and the checks below would miss guests who joined while this call waited for the lock.
    Ride ride = rideRepository.findByIdForUpdate(request.getRideId())
            .orElseThrow(...);

    User user = userRepository.findById(request.getUserId())
            .orElseThrow(...);
    ...
}
```

Updating a ride now takes the same lock before counting.

I chose "lock first" over switching the transaction to READ COMMITTED because it's a smaller change and keeps the rule in one place.

## Tests that don't depend on timing

Race tests that just start threads and hope they overlap are flaky. The four new tests hold one transaction open until the others are provably waiting on the lock, then let it go:

- 6 waiting joins stop at the seat count
- the same user joining twice at once is added once
- a shrink waiting for a join counts the new guest
- a join waiting for a shrink sees the new seat count

On the old code they fail; on the new code they passed 10 of 10 runs.

They run in CI against a MySQL service container, in a separate `mysqlTest` task, so `./gradlew test` stays fast and needs no database. Without MySQL, `mysqlTest` fails instead of skipping quietly.

## What I took from it

- A concurrency test proves something only on the database you run in production.
- With a pessimistic lock, *where* the lock sits matters as much as having one. Any read before it can quietly undo it.
- There's still no unique constraint on (user, ride); the duplicate rule relies on the lock. A constraint would be a second line of defence.

Code: [GuestService](https://github.com/naim-kim/tayo_BE/blob/main/src/main/java/hgu/tayo_be/guest/GuestService.java) · [SeatLimitMySqlTest](https://github.com/naim-kim/tayo_BE/blob/main/src/test/java/hgu/tayo_be/guest/SeatLimitMySqlTest.java)
