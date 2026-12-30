# judik examples

Worked examples for judik: each one shows a small input with a port diff problem and the exact report it produces.

## Example 1

```
$ judik sample1.txt
judik: record 1: ok (port diff)
```

Exit status: 0.

## Example 2

```
$ judik sample2.txt
judik: record 2: fix (port diff)
```

Exit status: 1.

## Example 3

```
$ judik sample3.txt
judik: record 3: fix (port diff)
```

Exit status: 1.

