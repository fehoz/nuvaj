# gajuc examples

Worked examples for gajuc: each one shows a small input with a ptr fix problem and the exact report it produces.

## Example 1

```
$ gajuc sample1.txt
gajuc: record 1: fix (ptr fix)
```

Exit status: 1.

## Example 2

```
$ gajuc sample2.txt
gajuc: record 2: warn (ptr fix)
```

Exit status: 1.

## Example 3

```
$ gajuc sample3.txt
gajuc: record 3: ok (ptr fix)
```

Exit status: 0.

