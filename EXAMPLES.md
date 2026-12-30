# nahoj examples

Worked examples for nahoj: each one shows a small input with a latency audit problem and the exact report it produces.

## Example 1

```
$ nahoj sample1.txt
nahoj: line 1: ok (latency audit)
```

Exit status: 0.

## Example 2

```
$ nahoj sample2.txt
nahoj: line 2: fix (latency audit)
```

Exit status: 1.

## Example 3

```
$ nahoj sample3.txt
nahoj: line 3: warn (latency audit)
```

Exit status: 1.

