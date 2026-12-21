# Opininated Coding

> There's more than one way to do it, but rather than spending time
> debating what color to paint the bike shed, let's just pick a color
> and get on with it. Opinions are my own and delivered without
> reservation. If you don't like it, feel free to ignore it.

**Status:** It's early days still. Don't expect complete thoughts or
even complete sentences. All opinions are bound to get revised as I
stub my toe on them in real life.

## Why?

In the time I have spent earning a living as a software engineer, I
have reviewed and contributed enough code to find myself
cantankerously insistent on not repeating the same mistakes over and
over again. The patterns captured here are both to remind myself of
the lessons learned and to arm myself when I find myself defending
said patterns to others.

## Contents

The first edition is in progress: eleven chapters and an appendix, in
sections that follow what the reader is doing, code first and then the
repository. None is published yet, and each chapter is linked here
once it lands.

- Principles
- Fundamentals: Comments
- Code quality: Guardrails
- Front end: Storybook
- Collaboration: Version control; Issues and pull requests; Writing
- Repository: The repository; Dependencies
- Delivery: Working with agents; Roadmaps and releases
- Appendix: A new repository, step by step

## Checks

CI (`.github/workflows/lint.yml`) runs two jobs on every pull request
and every push to `main`:

- `pre-commit`: the hooks in `.pre-commit-config.yaml` that run before
  each commit, against every file. Run them by hand with `task lint`.
- `workflows`: actionlint, and zizmor at its strictest persona,
  `auditor`, on the workflows and Dependabot's config. Run them by
  hand from the repository's root, with Docker running, uv installed,
  and the GitHub CLI signed in:

  ```sh
  docker run --rm -v "$PWD:/repo:ro" -w /repo rhysd/actionlint:1.7.12@sha256:b1934ee5f1c509618f2508e6eb47ee0d3520686341fec936f3b79331f9315667 -color
  GH_TOKEN="$(gh auth token)" uvx zizmor@1.33.1 --persona auditor --strict-collection .
  ```

  Without a signed-in GitHub CLI, leave out `GH_TOKEN=...`: zizmor
  then runs offline and skips its online audits. These versions are
  CI's: the actionlint image pinned in `lint.yml`, and the zizmor
  release that zizmor-action installs. Update them here when those
  change.

## License

The written content of this repository, the guide and its other
prose, is licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/):
see [`LICENSE`](LICENSE). Code, such as skills, an MCP server,
scripts, and configuration, is licensed under the MIT License: see
[`LICENSE-CODE`](LICENSE-CODE).
