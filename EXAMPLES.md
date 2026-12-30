# kajuk examples

Worked examples for kajuk: each one shows a small input with a retry diff problem and the exact report it produces.

## Example 1

```
$ kajuk sample1.txt
kajuk: request 1: ok (retry diff)
```

Exit status: 0.

## Example 2

```
$ kajuk sample2.txt
kajuk: request 2: ok (retry diff)
```

Exit status: 0.

## Example 3

```
$ kajuk sample3.txt
kajuk: request 3: warn (retry diff)
```

Exit status: 1.

