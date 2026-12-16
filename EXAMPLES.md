# jemuz-type-drift examples

Worked examples for jemuz-type-drift: each one shows a small input with a type drift problem and the exact report it produces.

## Example 1

```
$ jemuz-type-drift sample1.txt
jemuz-type-drift: row 1: ok (type drift)
```

Exit status: 0.

## Example 2

```
$ jemuz-type-drift sample2.txt
jemuz-type-drift: row 2: fix (type drift)
```

Exit status: 1.

## Example 3

```
$ jemuz-type-drift sample3.txt
jemuz-type-drift: row 3: ok (type drift)
```

Exit status: 0.

