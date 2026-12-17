# tikim-iss-diff-tool

A tiny Python checker: iss diff for JSON Web Tokens, readable in one sitting.

Iss diff checks for JSON Web Tokens (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about iss diff
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/tikim-iss-diff-tool/releases) and [wiki](https://github.com/tahuq/tikim-iss-diff-tool/wiki)

## The problem

Edge cases drive this project. Example one: the payload is only encoded, not encrypted, unless it is a JWE. Example two: alg none must be rejected, or anyone can forge a token.

## Quick start

```sh
python -m tikim-iss-diff-tool sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Clock skew between issuer and verifier needs a small leeway.
- Base64url drops padding, so standard base64 decoders may fail.

## Setup

```sh
pip install git+https://github.com/tahuq/tikim-iss-diff-tool
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tokens |

## Not supported

No automatic repair of broken tokens; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The payload is only encoded, not encrypted, unless it is a JWE. Alg none must be rejected, or anyone can forge a token. Exp, nbf and iat are seconds since the epoch, not milliseconds. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Clock skew between issuer and verifier needs a small leeway. Base64url drops padding, so standard base64 decoders may fail.

## Example run

```
[OK] tikim-iss-diff-tool token=1 the payload is only encoded, not encrypted, unless it is a J
[WARN] tikim-iss-diff-tool token=2 alg none must be rejected, or anyone can forge a token
[FIXABLE] tikim-iss-diff-tool token=3 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] tikim-iss-diff-tool token=4 HS256 and RS256 confusion lets a public key be used as an HM
[OK] tikim-iss-diff-tool token=5 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
