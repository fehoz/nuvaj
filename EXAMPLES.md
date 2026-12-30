# suwoc examples

Worked examples for suwoc: each one shows a small input with a unicode sort problem and the exact report it produces.

## Example 1

```
$ suwoc sample1.txt
suwoc: string 1: ok (unicode sort)
```

Exit status: 0.

## Example 2

```
$ suwoc sample2.txt
suwoc: string 2: fix (unicode sort)
```

Exit status: 1.

## Example 3

```
$ suwoc sample3.txt
suwoc: string 3: warn (unicode sort)
```

Exit status: 1.

