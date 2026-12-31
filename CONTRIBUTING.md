# Contributing to GenomeZ

A useful first contribution can be a clearer setup step, a small interface fix,
or a test that reproduces a bug. For a larger change, start a discussion in
[GitHub Issues](https://github.com/adityatiwari-git/GenomeZ/issues) so the
maintainers can weigh in before you write code.

## Report a bug

Search the existing issues first. Include the page or command you used, the
shortest steps that reproduce the problem, what you expected, and what happened.
For local installations, include your OS and the output of `python --version`
and `python -m django --version`.

Use the repository's sample files or a small synthetic example. Keep credentials,
private sequences, personal data, and unpublished research out of public reports,
screenshots, logs, and test fixtures. For a sensitive security report, contact a
maintainer privately using the contact details on the GenomeZ homepage.

## Set up your fork

1. [Fork GenomeZ](https://github.com/adityatiwari-git/GenomeZ/fork), then clone
   your fork. Replace `YOUR-USERNAME` with your GitHub username.
2. Create a branch from the current `master` branch.

```bash
git clone https://github.com/YOUR-USERNAME/GenomeZ.git
cd GenomeZ
git remote add upstream https://github.com/adityatiwari-git/GenomeZ.git
git fetch upstream
git switch -c fix/example upstream/master
```

Use a case-sensitive filesystem if possible. The two files
`docs/DOCUMENTATION.md` and `docs/documentation.md` have different content.
If Git reports a collision on Windows, clone inside the Linux filesystem in WSL.

[Create a virtual environment](README.md#create-and-activate-a-virtual-environment)
and follow the setup steps in the README. Leave `DATABASE_URL` unset to use
local SQLite. Stop the development server with `Ctrl+C` before running tests
in the same terminal.

## Check your changes

Run these commands from the project root with the virtual environment active.

```bash
python manage.py check
python manage.py collectstatic --noinput
python manage.py test
git diff --check
```

The test client renders pages using WhiteNoise's static-file manifest. If a
test reports a missing manifest entry, rerun `collectstatic` after checking
that the referenced file exists under `static/`.

For a faster feedback loop while editing, run one app's tests, such as
`python manage.py test accounts`. Run the full suite before opening your
pull request. Mock responses from external services in automated tests.

## Open a pull request

- Keep the change focused. Add a regression test for a bug fix and update the
  relevant documentation if behavior changes.
- Review the staged diff. Leave out local databases, collected assets, and secrets.
- Push your branch to your fork and [open a pull request](https://github.com/adityatiwari-git/GenomeZ/compare)
  against `adityatiwari-git/GenomeZ:master`.
- Explain the problem, summarize your change, and list the checks you ran.
  Link the issue if there is one. For visual changes, include a screenshot
  with sample data.

Submit only work you have the right to share under the [MIT License](LICENSE).
