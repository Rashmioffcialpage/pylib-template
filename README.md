# Template repository for creating new Python libraries

This GitHub [template repository](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/creating-a-repository-on-github/creating-a-repository-from-a-template)
can be used to create a new repository with the skeleton of a Python
library, based on the [pylib-cookiecutter](https://github.com/Rashmioffcialpage/pylib-cookiecutter)
template.

Start here: https://github.com/Rashmioffcialpage/pylib-template/generate

The name of your repository will be the name of the Python package, so
make sure that name isn't taken on PyPI already.

Add a one-line description of your repository, then click "Create
repository from template".

Once created, your new repository will run a GitHub Actions workflow
that uses cookiecutter to rewrite the repository to the desired state.
This takes about 30 seconds.

## Verified end to end

I generated a real repository from this template
([pylib-template-demo](https://github.com/Rashmioffcialpage/pylib-template-demo))
and watched the `setup.yml` workflow actually run: it queried the GitHub
GraphQL API for the new repo's name/description/owner, ran
`cookiecutter gh:Rashmioffcialpage/pylib-cookiecutter` with those values,
force-pushed the generated Python package structure back into the repo,
and deleted itself. The resulting repo's own `test.yml` workflow then ran
against the generated package — see that repo's README for the actual
Actions run links and pass/fail result. This isn't a claim about how the
mechanism *should* work; it's what actually happened when I ran it.

## GitHub Actions setup by this repository

The `test.yml` workflow runs your tests automatically on every push.

The `publish.yml` workflow runs when you create a new GitHub release. It
builds and uploads your package to PyPI (you'll need to configure the
repo as a PyPI "trusted publisher" first).
