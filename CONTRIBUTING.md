# Contributing

<!-- ppt-begin: reporting -->
## Reporting bugs

Search the [existing issues](https://github.com/wolph/django-utils/issues) first, then open
a [new issue](https://github.com/wolph/django-utils/issues/new/choose) with the bug report
form. It asks for a reproduction, the real output and your versions, because
those are needed to find the cause.

Report a vulnerability privately instead, as described in
[SECURITY.md](https://github.com/wolph/django-utils/blob/develop/SECURITY.md).
<!-- ppt-end: reporting -->

## Setting up

Fork [django-utils](https://github.com/wolph/django-utils) on GitHub and
install [uv](https://docs.astral.sh/uv/). Then clone your fork and create a
branch for your changes:

```bash
git clone git@github.com:<YOU>/django-utils.git
cd django-utils
git checkout -b <YOUR-BRANCH>
uv sync --all-extras
```

## Running the tests

Run the tests on the Python version of your environment with:

```bash
uv run pytest
```

pytest doesn't run the linter or the type checkers. Run those with:

```bash
uv run tox -e lint,mypy,basedpyright,pyrefly,ty
```

Before you open a pull request, run the tests on every supported Python and
Django version, build the documentation and check the combined coverage, which
has to be 100%:

```bash
uv run tox
```

<!-- ppt-begin: formatting -->
## Automatic formatting

You don't have to spend time on formatting. On a pull request the autofix.ci
app applies the fixes Ruff can make and commits them to your branch, also when
you work from a fork. What Ruff can't fix still fails the lint check and needs
your attention.

Apply the same fixes locally with:

```console
uvx --with tox-uv tox -e ruff-fix
```
<!-- ppt-end: formatting -->

<!-- ppt-begin: ai-use -->
## AI use

You can use AI tools, as long as you have read and understood every change you
submit and answer review questions yourself. Say in one sentence which tool you
used, what it did and what you checked. Pull requests and issues that an agent
submits on its own aren't accepted.

The full text is in
[AI_POLICY.md](https://github.com/wolph/django-utils/blob/develop/AI_POLICY.md).
<!-- ppt-end: ai-use -->

<!-- ppt-begin: pull-requests -->
## Pull requests

1. Create your branch from `develop` and open the pull request against
   `develop`.
2. Keep it to one change. For a new feature or a change in behaviour, open an
   issue first so the design can be discussed before you write the code.
3. Add tests, and update the documentation if the behaviour changes. A bug fix
   comes with a test that fails without the fix.
4. Run the tests locally and list the commands in the pull request.

If a question about your pull request stays open for 14 days, it closes
automatically. Leave a comment when you have time to continue, and it can be
reopened.
<!-- ppt-end: pull-requests -->
