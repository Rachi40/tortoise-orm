Title: fix(queryset): apply the limit of a Prefetch queryset to each object
Repository: tortoise/tortoise-orm, into develop
Branch: fix/prefetch-limit-per-object

---

## Description

`limit()`, `offset()` and slices of a `Prefetch` queryset now apply to the related objects of each instance, for reverse foreign keys and many-to-many relations.

```python
tournaments = await Tournament.all().prefetch_related(
    Prefetch("events", queryset=Event.all().order_by("-modified").limit(2))
)
```

- Before: two events in total, so most tournaments had an empty `events` list.
- After: the two latest events of every tournament.

The related rows are numbered per instance with `ROW_NUMBER()`, and only the rows within the limit and offset are fetched. Filters, `distinct()`, `annotate()`, `only()`, `select_related()`, nested prefetches and ordering by annotations or related fields keep working. A prefetch without limit and offset, or for a single instance, runs the same queries as before.

## Motivation and Context

Fixes #671. The limit counted for the related objects of all instances together. Nothing raised, so the missing objects were easy to overlook.

Window functions need SQLite 3.25, MySQL 8.0 or MariaDB 10.2. On older versions such a prefetch now raises an error instead of returning incomplete lists. The documentation mentions this.

## How Has This Been Tested?

- New tests in `tests/test_prefetching.py` cover limit, offset, slices, `to_attr`, ordering by an annotation, duplicate rows and many-to-many relations. Seven of them fail without the change.
- The full test suite passes on SQLite. The prefetch, relation, queryset and field tests also pass on PostgreSQL 16 with asyncpg.
- I compared about 900 combinations of filters, orderings, limits and offsets with a plain Python slice of the full prefetch result on SQLite, PostgreSQL 16 and MariaDB 10.11, with no differences. SQL Server and Oracle are not tested.

## Checklist:
- [x] My code follows the code style of this project.
- [x] My change requires a change to the documentation.
- [x] I have updated the documentation accordingly.
- [x] I have added the changelog accordingly.
- [ ] I have read the **CONTRIBUTING** document.
- [x] I have added tests to cover my changes.
- [x] All new and existing tests passed.

Assisted by Claude Code
