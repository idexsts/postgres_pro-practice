# Review: v1-0001 / v1-0002 — Keep real column names of relations not printed in FROM

## Summary

Applied both patches (v1-0001, v1-0002) to current `master`.
Built with `--enable-debug --enable-cassert --enable-tap-tests`.
`make check-world` passed (some TAP tests skipped: injection points not enabled).

## Tested

- Patch applies cleanly to current master.
- Build succeeds with `--enable-debug --enable-cassert --enable-tap-tests`.
- `make check-world` passed (TAP tests skipped where injection points are not enabled).
- Reproduced the example from the patch description:

```sql
create table a (x int);
create table b (x int);
create table t (x int, y int);

create rule r as on update to a
  do also update t set y = 1
  from a ca full join b cb using (x)
  where t.x = new.x and ca.x = old.x;

select pg_get_ruledef(oid) from pg_rewrite where rulename = 'r';
```

### Result on master with the patch

```sql
CREATE RULE r AS
  ON UPDATE TO public.a DO
  UPDATE t SET y = 1
  FROM (a ca FULL JOIN b cb USING (x))
  WHERE ((t.x = new.x) AND (ca.x = old.x));
```

No `_1` suffix — `t.x`, `new.x`, `old.x` are real column names.

### Comparison on PostgreSQL 18.4 without the patch

```sql
WHERE ((t.x_1 = new.x_1) AND (ca.x = old.x_1));
```
This confirms the bug: on 18.4 the rule prints with `_1`, which does not exist
on `t` / `new` / `old`, so the text does not read back.

## Verdict

- **make installcheck-world**: Tested — Yes, Passed — Yes
- **Implements feature**: Tested — Yes, Passed — Yes
- **Documentation**: Tested — No, Passed — No (patch does not change docs)

No issues found. The patch fixes the reported problem.
