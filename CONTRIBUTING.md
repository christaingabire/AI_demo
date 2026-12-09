# Contributing

Thank you for helping with this project! Please read this guide and our
[Code of Conduct](CODE_OF_CONDUCT.md) before you contribute.

## How to contribute

1. **Open an issue** to describe the bug, idea or change before you start work.
2. **Make a branch** from `main` with a short, descriptive name, for example
   `git switch -c add-cleaning-script`.
3. **Work inside the Docker container** (see the [README](README.md)), so your
   results match everyone else's.
4. **Make small commits** with clear messages that say what changed and why.
5. **Run the tests and the analysis** before you push:

   ```bash
   docker compose run --rm analysis-env uv run python -m pytest
   docker compose run --rm analysis-env make all
   ```

6. **Push your branch and open a pull request** into `main`.
   A teammate must review and approve it before it is merged.
   Never push straight to `main`.

## Adding or updating a package

Use uv, so the exact version is written to `pyproject.toml` and `uv.lock`:

```bash
uv add <package>
```

Commit both `pyproject.toml` and `uv.lock`. GitHub Actions then rebuilds the
Docker image and updates the tag in `docker-compose.yml` on your branch;
run `git pull` to get that commit.

## Code style

- Put reusable functions in `src/`, with a docstring for each.
- Put one script per analysis step in `scripts/`, with command line arguments (`click`).
- Write tests in `tests/` for every function: two normal cases, one edge case and one error case.

## AI policy

We allow AI tools (for example Claude, ChatGPT or GitHub Copilot) in this project, under these rules:

- **You are responsible** for everything you commit, whether you or an AI wrote it.
  Read, understand and test AI-generated code before you commit it.
- **Say when you used AI.** Mention it in your pull request description
  (which tool, and what it helped with). Major uses are listed in the AI use
  statement in the README.
- **Never share secrets** (passwords, tokens, private data) with an AI tool.
- **Check facts and references.** AI tools can make up citations, functions and
  data. Verify them against the original source.
- **AI does not replace review.** Every pull request still needs a human teammate's review.
- Follow the academic integrity rules of the course.
