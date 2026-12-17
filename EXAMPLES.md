# tikim-iss-diff-tool examples

Worked examples for tikim-iss-diff-tool: each one shows a small input with a iss diff problem and the exact report it produces.

## Example 1

```
$ tikim-iss-diff-tool sample1.txt
tikim-iss-diff-tool: token 1: ok (iss diff)
```

Exit status: 0.

## Example 2

```
$ tikim-iss-diff-tool sample2.txt
tikim-iss-diff-tool: token 2: fix (iss diff)
```

Exit status: 1.

## Example 3

```
$ tikim-iss-diff-tool sample3.txt
tikim-iss-diff-tool: token 3: warn (iss diff)
```

Exit status: 1.

