# PrincePress

From the project root, run `uv sync` to create or update the local Python environment and install the Google Cloud Storage client. Commit the generated `uv.lock` for repeatable installs. Keep cloud credentials outside the repository.

Verify the install with `uv run python -c "from google.cloud import storage; print(storage.__version__)"`. This checks the client installation only.

Follow the [project plan](docs/project-plan.md) for the private bucket test and later Flask setup.
