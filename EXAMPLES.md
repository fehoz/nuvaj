# rufev examples

Worked examples for rufev: each one shows a small input with a uuid audit problem and the exact report it produces.

## Example 1

```
$ rufev sample1.txt
rufev: digest 1: ok (uuid audit)
```

Exit status: 0.

## Example 2

```
$ rufev sample2.txt
rufev: digest 2: warn (uuid audit)
```

Exit status: 1.

## Example 3

```
$ rufev sample3.txt
rufev: digest 3: warn (uuid audit)
```

Exit status: 1.

