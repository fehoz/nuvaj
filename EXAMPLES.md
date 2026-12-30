# wixuc examples

Worked examples for wixuc: each one shows a small input with a secret count problem and the exact report it produces.

## Example 1

```
$ wixuc sample1.txt
wixuc: variable 1: ok (secret count)
```

Exit status: 0.

## Example 2

```
$ wixuc sample2.txt
wixuc: variable 2: ok (secret count)
```

Exit status: 0.

## Example 3

```
$ wixuc sample3.txt
wixuc: variable 3: warn (secret count)
```

Exit status: 1.

