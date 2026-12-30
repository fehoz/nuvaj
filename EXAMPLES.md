# jirud examples

Worked examples for jirud: each one shows a small input with a secret audit problem and the exact report it produces.

## Example 1

```
$ jirud sample1.txt
jirud: variable 1: warn (secret audit)
```

Exit status: 1.

## Example 2

```
$ jirud sample2.txt
jirud: variable 2: ok (secret audit)
```

Exit status: 0.

## Example 3

```
$ jirud sample3.txt
jirud: variable 3: fix (secret audit)
```

Exit status: 1.

