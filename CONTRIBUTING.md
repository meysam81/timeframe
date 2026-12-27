# Contributing

Thanks for looking. timeframe is a small library with one maintainer.

- **Bugs:** open an issue with the frames you used, what you expected and what you got. A fix is
  welcome as a pull request.
- **Features:** open an issue first, so we can agree on the behaviour before you write code.
- **Security:** never in a public issue. See [SECURITY.md](SECURITY.md).

## Run the tests

```sh
python -m venv .venv && . .venv/bin/activate
pip install -r requirements-test.txt
pytest
```

To run the matrix the project supports, use tox, which reads `tox.ini`:

```sh
pip install tox
tox -e py3.13
```

## How the code is laid out

All of the library is `timeframe/timeframe.py`: `TimeFrame` (one span), `BatchTimeFrame` (several
disjoint spans, the result of a union or difference that leaves a gap) and a private empty frame.
`timeframe/__init__.py` exports the first two. The tests are in `test/`, one file per class.

## Pull requests

- Keep a pull request to one change, with tests for what it changes.
- Write commit messages as [Conventional Commits](https://www.conventionalcommits.org)
  (`fix: ...`, `feat: ...`): releases and the changelog are generated from them.
- Code is formatted by ruff through [pre-commit](https://pre-commit.com). Run `pre-commit install`
  once and it checks each commit.

## What runs on your pull request

Every pull request has to pass before it can merge:

- the tests on Python 3.8 to 3.14, with coverage that may not drop under 98 %;
- the pre-commit hooks (ruff and the file checks);
- a build of the package, installed and imported from the wheel;
- scans for leaked secrets, known-vulnerable dependencies and unsafe workflow changes.

A pull request from a fork runs with a read-only token and no secrets. Its checks start once the
maintainer has approved the run, so they can stay pending for a while after you push.

## License

By contributing you agree that your contribution is licensed under the [MIT license](LICENSE),
the license of this project.
