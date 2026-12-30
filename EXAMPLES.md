# tuwuc examples

Worked examples for tuwuc: each one shows a small input with a rotate audit problem and the exact report it produces.

## Example 1

```
$ tuwuc sample1.txt
tuwuc: line 1: ok (rotate audit)
```

Exit status: 0.

## Example 2

```
$ tuwuc sample2.txt
tuwuc: line 2: warn (rotate audit)
```

Exit status: 1.

## Example 3

```
$ tuwuc sample3.txt
tuwuc: line 3: warn (rotate audit)
```

Exit status: 1.

