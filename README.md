# How Temperature Affects Otters

**Author:** Christa Ingabire

## Summary

This project studies how temperature affects otters.
We download a public dataset, clean it, explore the relationship between
temperature and otter observations, and fit a model to estimate that relationship.
The analysis runs from start to finish with one command, inside a Docker container,
so anyone can reproduce the results.

*(The research question and dataset will be described in more detail as the project develops.)*

## Report

The rendered report is published at:
<https://christaingabire.github.io/AI_demo/>

## How to run the analysis

You need [Docker](https://www.docker.com/) and [Git](https://git-scm.com/).

1. Clone this repository and move into it:

   ```bash
   git clone git@github.com:christaingabire/AI_demo.git
   cd AI_demo
   ```

2. Download the computational environment (the Docker image):

   ```bash
   docker compose pull
   ```

3. Run the whole analysis, from raw data to the rendered report:

   ```bash
   docker compose run --rm analysis-env make all
   ```

4. Run the tests:

   ```bash
   docker compose run --rm analysis-env uv run python -m pytest
   ```

5. To delete everything the analysis made and start again:

   ```bash
   docker compose run --rm analysis-env make clean
   ```

### Working interactively (Positron)

1. Start the container: `docker compose up -d`
2. In Positron, connect with Remote SSH to `root@localhost:2222` and open `/workspace`.
3. Choose the Python interpreter at `/opt/venv/bin/python`.
4. When you are done: `docker compose down`

## Dependencies

- Docker (the image is `christaingabire/ai_demo` on Docker Hub)
- Inside the image:
  - Python 3.14, with the packages pinned in [`pyproject.toml`](pyproject.toml) and [`uv.lock`](uv.lock):
    pandas, altair, vl-convert-python, scikit-learn, pandera, click, pytest,
    ipykernel, nbclient, pyyaml
  - Quarto 1.11.9
  - GNU Make

## Licenses

- The code is licensed under the MIT License.
- The report is licensed under the Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License (CC BY-NC-ND 4.0).

See [`LICENSE.md`](LICENSE.md) for details.

## AI use statement

Claude Code (Anthropic) helped set up the project structure, the uv environment,
the Dockerfile, the GitHub Actions workflow, the Makefile and the project documents.
The author reviewed, tested and is responsible for all of the work in this repository.
See the AI policy in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) and our [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).
