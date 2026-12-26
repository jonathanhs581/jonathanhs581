[← Jonathan’s profile](https://github.com/jonathanhs581)　 / 　[QuickRole →](quickrole.md)

<img src="../assets/eventix.svg" width="260" alt="Eventix">

# Eventix

**Event discovery and ticketing · Purwadhika mini project · Team of three**

I worked on the path from finding an event to checking out. I built the event listing API, implemented sign-in and token refresh, and contributed to voucher validation, checkout, and cancellation.

## How should search and pagination work together?

Suppose a visitor searches for live music, filters the results, then sorts them by date. If the browser sorts only the events it has already received, the earliest show could still be on page two.

I put search, filtering, sorting, and pagination together in the listing API. Here’s a small example of the behavior I wanted.

| Step | Example result |
| --- | --- |
| Search and filter | Three matching events on 21, 7, and 14 June |
| Sort all matches by date | 7 June, 14 June, 21 June |
| Request the first two results | 7 June, 14 June |
| Request the next page | 21 June |

## How I’d test checkout

My work on authentication and vouchers led to three useful questions for reviewing the flow.

- What happens if the access token expires between choosing tickets and checking out?
- Does the checkout total still reflect the correct price if a voucher is rejected?
- If someone cancels, do the transaction details and the status shown in the interface agree?

---

These are my contributions to a team project. The source repository is private.
