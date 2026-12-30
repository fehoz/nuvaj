# gavef examples

Worked examples for gavef: each one shows a small input with a field score problem and the exact report it produces.

## Example 1

```
$ gavef sample1.txt
gavef: line 1: fix (field score)
```

Exit status: 1.

## Example 2

```
$ gavef sample2.txt
gavef: line 2: ok (field score)
```

Exit status: 0.

## Example 3

```
$ gavef sample3.txt
gavef: line 3: warn (field score)
```

Exit status: 1.

