# OWASP Juice Shop — Web Security Lab

A hands-on, guided lab working through the [OWASP Top 10 (2025)](https://top10.owasp.org/2025/) using
[OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), a deliberately vulnerable web application.
The application was run locally in Docker, in a safe environment reachable only from the test machine.

Each finding below was reproduced by hand and documented with the vulnerability, the steps to reproduce,
the impact, the root cause, and how it should be fixed.

---

## Lab setup

- **Target:** OWASP Juice Shop, run locally via Docker (`http://localhost:3000`), bound to `127.0.0.1` so
  only the test machine can reach it.
- **Start command:** `docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop`
- **Test account:** a standard customer account created for the exercise.

---

## Finding 1 — Broken Access Control (A01:2025)

**Risk category:** Broken Access Control — the number one risk in the OWASP Top 10.

### Summary
A logged-in customer could view another customer's shopping basket by changing a single identifier in the
browser. The application trusted a basket ID supplied by the client without checking that the basket
belonged to the logged-in user.

### Steps to reproduce
1. Register and log in as a normal customer, then add an item to the basket.
2. Open the browser developer tools (F12) → **Application** → **Session storage**.
3. Note the `bid` (basket ID) value — here it was `6`, the account's own basket.
4. Change `bid` to `1` and open **Your Basket**.
5. The basket of a different user is displayed — different items and a different total — confirming
   unauthorised access to another user's data.

### Evidence

Own basket (`bid` = 6), containing only the item that was added:

![Own basket with bid 6](screenshots/01-own-basket-bid-6.png)

After changing `bid` to 1, another user's basket is shown (Apple Juice, Orange Juice, Eggfruit Juice,
total 21.94¤):

![Another user's basket with bid 1](screenshots/02-other-user-basket-bid-1.png)

### Impact
A user can view baskets belonging to other users by changing the basket ID, exposing other customers'
data. In this case the flaw leaked basket contents only; it did not grant access to the other user's
account or login.

### Root cause
The server returned a basket based on the ID sent by the browser, without verifying ownership.
Values supplied by the client can always be altered by the user, so they must not be trusted for
access-control decisions.

### Remediation
The server must enforce access control on every request. Before returning a basket, it should confirm
that the basket belongs to the authenticated user and refuse the request otherwise. Access decisions
should rely on the server-side session identity, never on an identifier supplied by the client.

---

*More findings will be added as the lab continues.*
