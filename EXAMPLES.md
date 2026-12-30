# vajub examples

Worked examples for vajub: each one shows a small input with a sha1 audit problem and the exact report it produces.

## Example 1

```
$ vajub sample1.txt
vajub: digest 1: ok (sha1 audit)
```

Exit status: 0.

## Example 2

```
$ vajub sample2.txt
vajub: digest 2: warn (sha1 audit)
```

Exit status: 1.

## Example 3

```
$ vajub sample3.txt
vajub: digest 3: ok (sha1 audit)
```

Exit status: 0.

