Title: feat(queryset): choose where NULL values go in order_by()
Repository: tortoise/tortoise-orm, into develop
Branch: feat/order-by-nulls

---

## Description

`order_by()` accepts `F("field").asc()` and `F("field").desc()`, with `nulls_first=True` or `nulls_last=True` to choose where NULL values go:

```python
await Task.all().order_by(F("deadline").asc(nulls_last=True), "id")
await Task.all().order_by(F("project__priority").desc(nulls_last=True))
```

It works with fields, fields of related models and annotations, in `order_by()` of querysets and reverse relations, `latest()`, `earliest()` and `Meta.ordering`. `last()` reverses the place of NULL values too. Orderings given as strings produce the same SQL as before.

SQLite, PostgreSQL and Oracle get `NULLS FIRST` or `NULLS LAST`. MySQL and SQL Server don't have these, so an additional `CASE` ordering is used where their default differs. This isn't possible for a union, which raises `UnSupportedError` on these two databases.

## Motivation and Context

Closes #788. The place of NULL values depends on the database: PostgreSQL and Oracle treat NULL as the largest value, so `order_by("-price")` starts with the rows that have no price. The other databases treat it as the smallest.

The names follow Django's `F().asc()` and `F().desc()`.

## How Has This Been Tested?

- New tests in `tests/test_order_by.py`. They pass on SQLite and on PostgreSQL 16 with asyncpg.
- The full test suite passes on SQLite.
- I compared 32 combinations of direction, NULL position, related fields, aggregates, `distinct()` and `values_list()` with a sorted Python list on SQLite, PostgreSQL 16 and MariaDB 10.11, with no differences. SQL Server and Oracle are not tested.

## Checklist:
- [x] My code follows the code style of this project.
- [x] My change requires a change to the documentation.
- [x] I have updated the documentation accordingly.
- [x] I have added the changelog accordingly.
- [ ] I have read the **CONTRIBUTING** document.
- [x] I have added tests to cover my changes.
- [x] All new and existing tests passed.

Assisted by Claude Code
