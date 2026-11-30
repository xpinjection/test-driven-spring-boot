# Intent: Book recommendations from experts

| | |
|---|---|
| Status | Draft for review |
| Author | Mikalai (idea), drafted with Claude |
| Date | 2026-11-30 |
| Companion | [spec.md](spec.md) |

## The idea in one sentence

Let library users discover what to read next by browsing books that named experts recommend.

## Problem

The library today answers only one reader question: "which books by this author do you have?" (`GET /books?author=...`) plus a flat list of every book on `/library.html`. A reader who does not already know an author has no way to find a good book. Catalogues grow, choice gets harder, and generic lists do not carry trust.

Experts (practitioners, authors, teachers) already have opinions about which books matter. The library can already **store** those opinions: `POST /experts` registers an expert together with the books they recommend, and the `expert` / `recommendations` tables exist since migration `V1.01`. But nothing **reads** them back. The data goes in and never reaches a reader.

## Who it is for

- **Reader (primary).** Someone browsing the library who wants a trusted shortlist instead of the whole catalogue. Anonymous; no account needed.
- **Expert (secondary).** Gets visibility for their recommendations. In this iteration experts do not log in; they are registered by the library team through the existing API.
- **Library team (operator).** Curates experts and wants to see which books are recommended most, to inform what to stock.

## Desired outcome

A reader can, in a couple of clicks or one API call:

1. See the list of experts the library trusts.
2. Open an expert and see the books they recommend.
3. See the most recommended books across all experts ("experts' top picks").
4. When looking at a book, see which experts recommend it.

## Why now

- Half of the feature (write side, schema) is already built and tested, so the remaining cost is mostly read-side plumbing.
- It turns an existing dead-end dataset into user-facing value.
- It is a natural, well-contained slice for practising the project's API-first and test-driven workflow (static spec first, then tests at each level).

## Success signals

These are proxies, since the app has no analytics yet:

- Every registered expert with at least one recommendation is reachable from the API and the UI.
- `GET /experts` and the top-picks endpoint stay under the same latency budget as `GET /books` (p95 < 100 ms on the k6 search scenario's hardware).
- No drift between the static OpenAPI spec and the generated one for the new endpoints (`target/api-diff.md` is clean for them).
- If analytics are added later: share of UI sessions that open an expert page, and click-through from an expert page to a book.

## Non-goals (this iteration)

- Personalised or algorithmic recommendations ("readers like you also liked").
- Reader accounts, ratings, reviews or comments.
- Experts logging in to manage their own lists (self-service).
- Free-text reasons per recommendation (good next step, see spec "Later").
- Changing how experts are created, beyond documenting the existing `POST /experts` in the static spec.

## Assumptions to confirm

Drafted with these assumptions; each is easy to flip.

1. **Readers are anonymous.** All new read endpoints and the UI page are public, like `GET /books` today.
2. **Expert contact stays private.** `expert.contact` (e.g. an email) is collected at registration but never shown to readers. Only the expert's name is public.
3. **Experts are curated by the library team**, via the existing `POST /experts`. No moderation workflow is needed now.
4. **Ranking of top picks is by number of distinct experts** recommending the book, ties broken by book name. No weighting of experts.
5. **Only existing catalogue books can be recommended**, which is how `POST /experts` already behaves.

## Risks

- **Thin data.** With few experts, "top picks" is a tie between many books. Mitigation: show the count, keep the list short, seed demo data via `DefaultLibraryInitializer`/datasets.
- **Privacy leak** of `contact` if the persistence entity is serialised directly. Mitigation: dedicated DTOs; an API test asserts `contact` is absent.
- **Query cost** of the many-to-many join as data grows. Mitigation: aggregate in SQL, add an index on `recommendations(book_id)`.
