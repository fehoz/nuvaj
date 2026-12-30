# mudel examples

Worked examples for mudel: each one shows a small input with a digest guard problem and the exact report it produces.

## Example 1

```
$ mudel sample1.txt
mudel: digest 1: ok (digest guard)
```

Exit status: 0.

## Example 2

```
$ mudel sample2.txt
mudel: digest 2: fix (digest guard)
```

Exit status: 1.

## Example 3

```
$ mudel sample3.txt
mudel: digest 3: ok (digest guard)
```

Exit status: 0.

