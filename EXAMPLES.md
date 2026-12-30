# zikam examples

Worked examples for zikam: each one shows a small input with a host count problem and the exact report it produces.

## Example 1

```
$ zikam sample1.txt
zikam: record 1: ok (host count)
```

Exit status: 0.

## Example 2

```
$ zikam sample2.txt
zikam: record 2: warn (host count)
```

Exit status: 1.

## Example 3

```
$ zikam sample3.txt
zikam: record 3: fix (host count)
```

Exit status: 1.

