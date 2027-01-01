# Examples — Faceless Channel Cadence Planner

## Example 1: shipped scores

```sh
nadi run main.nadi
```

```text
batch=75
quality=88
rest=69
ideas=94
total=326 average=81 grade=strong
strong metrics=[88, 94]
```

## Example 2: tests

```sh
nadi test main.nadi
```

```text
test "total is exact" ... ok
test "grade matches average" ... ok
2 passed, 0 failed
```

## Example 3: your own scores

Edit `let scores = [...]` in `main.nadi`, update the two `test` blocks with
your expected total/grade, then run `nadi test main.nadi` before trusting
the report. A metric under 50 prints `watch: <score>`.
