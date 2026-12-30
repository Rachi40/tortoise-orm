Title: feat(expressions): add OuterRef for correlated subqueries
Repository: tortoise/tortoise-orm, into develop
Branch: feat/outer-ref

---

## Description

`OuterRef("field")` refers to a field of the outer model in the queryset of a `Subquery`, so the subquery is evaluated for each row of the outer query:

```python
latest = Event.filter(tournament_id=OuterRef("id")).order_by("-modified").limit(1)
await Tournament.annotate(latest_event=Subquery(latest.values("name")))

best = Event.filter(tournament_id=OuterRef("tournament_id")).annotate(best=Max("rating"))
await Event.filter(rating=Subquery(best.values("best")))
```

- It works in `filter()`, `exclude()`, `Q`, `F()` arithmetic and annotations of the inner queryset, and the `Subquery` can be used in `annotate()`, `filter()`, functions and `Case`/`When`.
- If the inner query also uses the table of the outer model, as in the second example, that table gets an alias. Subqueries without `OuterRef` keep their SQL.
- In a nested `Subquery`, `OuterRef` refers to the query directly around it.
- Annotations and related fields of the outer query are not supported and raise a `FieldError`. So do an `OuterRef` outside of a `Subquery` and one in a union.

It also fixes a syntax error when ordering by an annotated `Subquery` that isn't selected with `values()` or `values_list()`, because the parentheses were missing.

## Motivation and Context

Related to #1000 and #337. Queries like "the latest event of every tournament" or "all rows with the highest value of their group" needed raw SQL so far. The name follows Django.

## How Has This Been Tested?

- New tests in `tests/test_outer_ref.py`. They pass on SQLite and on PostgreSQL 16 with asyncpg, together with the existing queryset, group by, update, F and Case tests.
- The full test suite passes on SQLite.
- I compared the results of about 30 queries on random data with the same calculation in Python on SQLite, PostgreSQL 16 and MariaDB 10.11. They include queries on one model only, nested subqueries, joins and updates. There were no differences. SQL Server and Oracle are not tested.

## Checklist:
- [x] My code follows the code style of this project.
- [x] My change requires a change to the documentation.
- [x] I have updated the documentation accordingly.
- [x] I have added the changelog accordingly.
- [ ] I have read the **CONTRIBUTING** document.
- [x] I have added tests to cover my changes.
- [x] All new and existing tests passed.

Assisted by Claude Code
