# boxor

Lint-style long path checks for file paths, implemented in Python with zero dependencies.

Long path checks for file paths (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/boxor/releases)
- [Wiki](https://github.com/tahuq/boxor/wiki)

## The problem

What goes wrong in practice: Windows accepts both slashes but some APIs only one; and separately, Unicode file names may be stored in NFC or NFD depending on the OS.

## Quick start

```sh
python -m boxor sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Reserved names like CON and NUL cannot be files on Windows.
- Symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/tahuq/boxor
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Windows accepts both slashes but some APIs only one. Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide. Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file. Path length limits differ between systems and APIs.

## Example run

```
[OK] boxor path=1 Windows accepts both slashes but some APIs only one
[WARN] boxor path=2 Unicode file names may be stored in NFC or NFD depending on 
[OK] boxor path=3 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] boxor path=4 reserved names like CON and NUL cannot be files on Windows
[WARN] boxor path=5 symlinks can make two different paths point to one file
[OK] boxor path=6 path length limits differ between systems and APIs
[OK] boxor path=7 Windows accepts both slashes but some APIs only one
[WARN] boxor path=8 Unicode file names may be stored in NFC or NFD depending on 
[OK] boxor path=9 case-insensitive file systems make Readme.md and README.md c
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
