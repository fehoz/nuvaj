# vejex examples

Worked examples for vejex: each one shows a small input with a nonce guard problem and the exact report it produces.

## Example 1

```
$ vejex sample1.txt
vejex: digest 1: ok (nonce guard)
```

Exit status: 0.

## Example 2

```
$ vejex sample2.txt
vejex: digest 2: ok (nonce guard)
```

Exit status: 0.

## Example 3

```
$ vejex sample3.txt
vejex: digest 3: fix (nonce guard)
```

Exit status: 1.

