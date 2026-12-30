# copib examples

Worked examples for copib: each one shows a small input with a toml guard problem and the exact report it produces.

## Example 1

```
$ copib sample1.txt
copib: variable 1: ok (toml guard)
```

Exit status: 0.

## Example 2

```
$ copib sample2.txt
copib: variable 2: ok (toml guard)
```

Exit status: 0.

## Example 3

```
$ copib sample3.txt
copib: variable 3: fix (toml guard)
```

Exit status: 1.

