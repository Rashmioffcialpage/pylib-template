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

## Verified end to end (and a real bug this caught)

I generated a real repository from this template
([pylib-template-demo-v2](https://github.com/Rashmioffcialpage/pylib-template-demo-v2))
and watched the `setup.yml` workflow actually run: it queried the GitHub
GraphQL API for the new repo's name/description/owner, ran
`cookiecutter gh:Rashmioffcialpage/pylib-cookiecutter` with those values,
force-pushed the generated Python package structure back into the repo,
and deleted itself. I then confirmed the generated package
(`pylib_template_demo_v2`) actually installs and its test passes, both
locally and via a real GitHub Actions CI run (4 Python versions, all
green — [see the run](https://github.com/Rashmioffcialpage/pylib-template-demo-v2/actions)).
This isn't a claim about how the mechanism *should* work; it's what
actually happened when I ran it.

**Real bug this caught**: my first attempt pushed this repo's initial
commit *before* marking it as a GitHub template repository
(`is_template: true`). Since `setup.yml` only skips when
`github.event.repository.is_template` is true, that first push — while
the repo was still an ordinary (non-template) repo — triggered the
self-mutating workflow *on the template itself*: it cookiecutter'd
`pylib-template` into a real generated package named after itself,
force-pushed that over the placeholder content, and deleted `setup.yml`.
The template repo was now permanently self-mutated, and any repo
generated from it afterward just inherited that mutated state instead of
being freshly templated for its own name. **The `is_template` flag has to
be set before the very first push, not after** — if you're setting this
up via API/CLI rather than checking the "Template repository" box at
creation time in the GitHub web UI, get the ordering right or this
happens to you too. Fixed here by force-pushing the correct placeholder
content back once `is_template` was actually `true`, then re-verifying
with a fresh demo generation.

**Also worth knowing**: the force-push `setup.yml` makes at the end uses
the workflow's own `GITHUB_TOKEN`, and GitHub deliberately doesn't let
`GITHUB_TOKEN`-authored pushes trigger further workflow runs (loop
prevention). So the generated repo's real `test.yml` doesn't actually run
against the newly-generated code automatically — only against the
placeholder content that existed before templating. If you generate a
repo from this template, make one commit yourself afterward (even an
empty one) to get real CI validation of the initial generated structure.

## GitHub Actions setup by this repository

The `test.yml` workflow runs your tests automatically on every push.

The `publish.yml` workflow runs when you create a new GitHub release. It
builds and uploads your package to PyPI (you'll need to configure the
repo as a PyPI "trusted publisher" first).
