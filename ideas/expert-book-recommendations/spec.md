# Spec: Book recommendations from experts

| | |
|---|---|
| Status | Draft for review |
| Date | 2026-11-30 |
| Intent | [intent.md](intent.md) |

This spec describes the first deliverable slice: a read side for the expert recommendations that the library already stores. It follows the repository's API-first flow (static spec first) and hexagonal rules (see `CLAUDE.md`).

## 1. Current state

| Area | What exists |
|---|---|
| Schema | `expert(id, name, contact)` and `recommendations(expert_id, book_id)` with FKs to `book` (`V1.01__expert_and_recommendations.sql`) |
| Persistence | `ExpertEntity` (adaptor entity) with `@OneToMany` to `Book` via `recommendations`; `ExpertDao extends JpaRepository` |
| Service | `ExpertService.addExpert(CreateExpertDto)`; recommendations are sentences `"<book name>"` or `"<book name> by <author>"` resolved against the catalogue; unknown or ambiguous books raise `InvalidRecommendationException` |
| API | `POST /experts` → `{ "id": … }`; 400 on bad recommendations. **Not present in the static spec** `library-api.yaml` (drift) |
| UI | `/library.html` lists all books; nothing about experts |

Gap: there is no way to read experts or their recommendations.

## 2. Scope

**In:** list experts, view one expert's recommendations, top recommended books, experts recommending a given book, a UI page, documenting `POST /experts` in the static spec.

**Out:** see Non-goals in the intent, plus pagination beyond a simple `limit` (catalogue is small).

## 3. User stories

| ID | As a… | I want to… | So that… |
|---|---|---|---|
| US-1 | reader | see the list of experts | I know whose advice is available |
| US-2 | reader | open an expert and see the books they recommend | I can pick a book they trust |
| US-3 | reader | see the books most recommended by experts | I get a short, trusted shortlist without choosing an expert |
| US-4 | reader | see which experts recommend a particular book | I can judge a book by who vouches for it |
| US-5 | reader | browse all of the above in the web UI | I do not need to use the API |
| US-6 | API consumer | find `POST /experts` in the published spec | I can integrate with it without reading the code |

## 4. API (to add to `src/main/resources/api/spec/v1/library-api.yaml` first)

All endpoints are `GET`, public, `application/json`, tagged `experts` unless noted. Tag `experts` is already registered in `ApiConfig`.

### 4.1 `GET /experts` (US-1)

Returns all experts that have at least one recommendation, sorted by name.

```json
[
  { "id": 1, "name": "Martin Fowler", "recommendationCount": 3 },
  { "id": 2, "name": "Kent Beck",     "recommendationCount": 1 }
]
```

- `contact` is **never** returned.
- Empty array when there are no experts.

### 4.2 `GET /experts/{id}` (US-2)

```json
{
  "id": 1,
  "name": "Martin Fowler",
  "recommendations": [
    { "id": 101, "name": "Effective Java", "author": "Josh Bloch" }
  ]
}
```

- `recommendations` uses the existing `BookDto` schema, sorted by book name.
- `404` with body `expert not found: <id>` when the id does not exist.
- `400` when `id` is not a positive number.

### 4.3 `GET /recommendations/top?limit=10` (US-3)

Tag: `recommendations` (new tag, register in `ApiConfig`).

```json
[
  { "book": { "id": 101, "name": "Effective Java", "author": "Josh Bloch" }, "expertCount": 3 },
  { "book": { "id": 102, "name": "Refactoring",    "author": "Martin Fowler" }, "expertCount": 2 }
]
```

- Sorted by `expertCount` desc, then book name asc.
- `limit`: optional, default 10, min 1, max 50; outside the range → `400` (`ConstraintViolationException`, handled by `CommonErrorHandler`).
- Books with zero recommendations are excluded.

### 4.4 `GET /books/{id}/experts` (US-4)

Tag: `books`.

```json
[ { "id": 1, "name": "Martin Fowler" } ]
```

- Sorted by expert name. Empty array when the book exists but nobody recommends it.
- `404` with body `book not found: <id>` when the book does not exist.

### 4.5 Document existing `POST /experts` (US-6)

Add to the static spec as implemented today: request `{ name, contact, recommendations: [{ sentence }] }` (all required, non-blank / non-empty), response `200 { id }`, `400` "Bad recommendations". No behaviour change.

### 4.6 New schemas

`ExpertSummary { id, name, recommendationCount }`, `ExpertDetails { id, name, recommendations: Books }`, `ExpertRef { id, name }`, `TopRecommendation { book: BookDto, expertCount }`, `CreateExpert`, `Recommendation`, `NewExpert`.

## 5. UI (US-5)

New Freemarker pages served by a new `ExpertController` in `adaptors.ui`:

| Path | Content |
|---|---|
| `/experts.html` | "Experts' top picks" (top 10 from 4.3) followed by the expert list (4.1); each expert name links to the detail page |
| `/experts/{id}.html` | Expert name and their recommended books in the same style as `library.ftl`; unknown id → existing 404 page |

`/library.html` gets a link to `/experts.html`. No JavaScript; plain server-rendered HTML like the existing page.

## 6. Design

Fits the enforced hexagonal rules (`HexagonalDesignRules`, `CodingConventionRules`).

| Layer | Change |
|---|---|
| `service` | Extend `ExpertService` with `findExperts()`, `findExpert(long id)`, `findTopRecommendations(int limit)`, `findExpertsRecommending(long bookId)`. Keeping all four on `ExpertService` avoids a `BookServiceImpl` → `ExpertService` dependency, which the conventions forbid |
| `service.dto` | `ExpertSummaryDto`, `ExpertDetailsDto`, `ExpertRefDto`, `TopRecommendationDto` (reuse `BookDto`) |
| `service.exception` | `ExpertNotFoundException`, `BookNotFoundException` |
| `service.impl` | Implement in `ExpertServiceImpl`; read-only methods with `@Transactional(readOnly = true)`; map entities to DTOs so `contact` cannot leak |
| `adaptors.persistence` | `ExpertDao`: query for experts with count of recommendations; query for top books by distinct expert count (`GROUP BY book_id ORDER BY count DESC, name ASC LIMIT :limit`); query for experts by book id. `BookDao.existsById` for the 404 check |
| `adaptors.api` | `ExpertRestController`: 4.1, 4.2. New `RecommendationRestController`: 4.3. `BookRestController`: 4.4 (it calls `ExpertService`, which is allowed for controllers). Map the not-found exceptions to 404 in `CommonErrorHandler` |
| `adaptors.ui` | New `ExpertController` + `experts.ftl`, `expert.ftl` |
| `config` | Register `recommendations` tag in `ApiConfig` |
| DB | New migration `V1.02__recommendations_book_index.sql`: `CREATE INDEX idx_recommendations_book_id ON recommendations (book_id);` Then regenerate `datasets/database.dtd` via `AbstractDaoTest.exportDatabaseStructure()` |

Caching: not in this iteration. The data changes only on `POST /experts`; revisit if k6 shows the aggregate query is hot.

Observability: annotate `findTopRecommendations` with `@Observed(name = "recommendations.top")` to mirror `books.search`.

## 7. Acceptance criteria

**AC-1 (list).** Given experts A (2 books) and B (1 book), when `GET /experts`, then 200 with `[A(2), B(1)]` sorted by name and no `contact` field.

**AC-2 (detail).** Given expert A recommending "Effective Java" and "Refactoring", when `GET /experts/{A}`, then 200 with both books sorted by name.

**AC-3 (unknown expert).** When `GET /experts/999999`, then 404 `expert not found: 999999`.

**AC-4 (top).** Given "Effective Java" recommended by 3 experts and "Refactoring" by 2, when `GET /recommendations/top?limit=1`, then 200 with only "Effective Java", `expertCount: 3`.

**AC-5 (limit validation).** When `GET /recommendations/top?limit=0` or `limit=51`, then 400.

**AC-6 (book's experts).** Given "Refactoring" recommended by A and B, when `GET /books/{id}/experts`, then 200 with `[A, B]`. For an existing book with no recommendations, 200 `[]`. For an unknown book, 404.

**AC-7 (UI).** Given seeded experts, when opening `/experts.html`, then the top picks and expert list are shown and each expert links to a page listing their books.

**AC-8 (spec parity).** After the API test run, `target/api-diff.md` reports no differences for `/experts`, `/experts/{id}`, `/recommendations/top`, `/books/{id}/experts`.

**AC-9 (architecture).** `./mvnw -Dtest='*Rules' test --offline` passes.

## 8. Test plan

| Level | Class | Covers |
|---|---|---|
| Service unit | `ExpertServiceTest` (extend) | mapping, sorting, not-found exceptions, limit pass-through; Mockito only |
| Persistence | `ExpertDaoTest` (extend) with datasets `experts-with-recommendations.xml` | count query, top-books aggregation and tie-break, experts-by-book |
| Controller slice | `ExpertRestControllerIntegrationTest`, new `RecommendationRestControllerIntegrationTest`, `BookRestControllerIntegrationTest` | status codes, JSON shape, validation, 404 mapping, `contact` absent |
| Full API | `ExpertApiTest` (extend), new `RecommendationApiTest` on `AbstractApiTest` using `given()` | AC-1…AC-6 end to end on PostgreSQL; swagger coverage for new paths |
| UI | new `ExpertUITest` (HtmlUnit), `ExpertControllerTest` | AC-7 |
| Architecture | existing `*Rules` | AC-9 |
| Contract | none now; add Pact interactions if a consumer appears | |

Write the tests first per the repository's TDD style, starting from the API test for AC-1.

## 9. Delivery plan

1. Static spec: add 4.1–4.5 and schemas to `library-api.yaml`.
2. Service interface + DTOs + exceptions; unit tests; implementation.
3. DAO queries + migration + DTD regeneration; DAO tests.
4. REST controllers + error mapping; slice tests; API tests; check `api-diff.md`.
5. UI pages + HtmlUnit test; link from `/library.html`.
6. Seed demo experts for the `dev` profile so the page is not empty locally.

Each step is a separately reviewable commit; the whole slice fits one PR.

## 10. Open questions

1. Should expert pages be public, or behind login? (Assumed public.)
2. May we show anything about the expert beyond the name, e.g. a short bio or link? That would need a new column and consent; `contact` stays private either way.
3. Should experts be able to add a one-line reason per recommendation? Strongly improves value; needs `recommendations.reason` and a change to `POST /experts`.
4. Should experts with zero recommendations ever be listed? (Assumed no; `POST /experts` already rejects them.)

## 11. Later

- Reason per recommendation (question 3).
- Expert self-service with authentication.
- Filters on top picks (by author, by expert).
- Cache top picks with eviction on `POST /experts`.
- Reader-facing "experts recommend" badge on `/library.html`.
