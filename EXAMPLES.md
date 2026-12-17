# govog examples

Worked examples for govog: each one shows a small input with a ipv6 guard problem and the exact report it produces.

## Example 1

```
$ govog sample1.txt
govog: record 1: ok (ipv6 guard)
```

Exit status: 0.

## Example 2

```
$ govog sample2.txt
govog: record 2: fix (ipv6 guard)
```

Exit status: 1.

## Example 3

```
$ govog sample3.txt
govog: record 3: warn (ipv6 guard)
```

Exit status: 1.

