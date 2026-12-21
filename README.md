# `nomad-docs`

This repository hosts all official documentation for the NOMAD platform — including user guides, developer docs, and API references. It supports both users and developers working with NOMAD and NOMAD Oasis.

See the releases for different versions of the documentation (from v1.4.0 onwards they are synced with NOMAD versions).

## Contributing

- Typos, corrections, and missing docs can be reported by [Creating an Issue](https://github.com/FAIRmat-NFDI/nomad-docs/issues/new)

- For internal contributions (write access to the repo required), please open a pull request (PR) with your changes. **At least one review from a FAIRmat co-worker is required before merging**. If you are not sure who to assign, please ask in the PR conversation by tagging @ahm531 or @JFRudzinski.

- For external contributions, please follow the [External Contribution Instructions](#external-contribution-instructions)

- Any contributions that should end up in the next documentation release should target the `develop` branch. The documentation is released together with each NOMAD version. A minor release ships the state of `develop`; a patch release (e.g. `v2.0.3`) starts from `main` and only includes the PRs labelled with its tag (`v2.0.3`), so label documentation fixes that should go into the next patch. **Note that you should not merge documentation for features that will not be included in the next release**: keep them in another branch.

### Releases

Releases are made by pushing a `vX.Y.Z` tag on `main`. This runs [release.yml](.github/workflows/release.yml), which:

1. checks that the tag is on `main`, that `pyproject.toml` has version `X.Y.Z` and pins
   `nomad-lab==X.Y.Z`, and that `uv.lock` is up to date;
2. builds the `nomad-docs` package and uploads it to [PyPI](https://pypi.org/project/nomad-docs/);
3. deploys the versioned docs to [docs.nomad-lab.eu](https://docs.nomad-lab.eu/) with
   [deploy-docs.yml](.github/workflows/deploy-docs.yml), built with that `nomad-lab` release;
4. creates the GitHub release `vX.Y.Z`.

It is safe to re-run: files already on PyPI and an existing release are skipped, and the
docs are deployed again.

### Writing Guide

When contributing, please check the <a href="https://github.com/FAIRmat-NFDI/nomad-docs/blob/main/docs/writing_guide.md" target="_blank" rel="noopener">writing guide</a> for best practices.

### AI usage guide

AI assistance is welcome when used with care and according to the best
practices in the [AI usage guide](docs/ai_usage_guide.md). The guide covers
providing context, checking generated content, and reviewing your own changes
before asking others for review.

---

## Running the Docs Server Locally

If you have a `nomad-dev-distro` setup, you can follow the [day to day development](https://github.com/FAIRmat-NFDI/nomad-distro-dev?tab=readme-ov-file#day-to-day-development) instructions to install `nomad-docs` as a submodule there.

If you *do not* have an up-to-date Python installation (3.11 or 3.12), see [Help to install Python](#help-to-install-python-311-or-312) below.

### 1. Install uv

#### (a) Standalone

##### On macOS and Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

##### On Windows

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

If installed via the standalone installer, `uv` can update itself to the latest version:

```bash
uv self update
```

Or, from PyPI:

#### (b) With pip

```bash
pip install uv
```

#### (c) With pipx

```bash
pipx install uv
```

### 2. Run the Local Docs Server

Once `uv` is installed, you can start the MkDocs server with:

```bash
uv run mkdocs serve
```

This will install all requirements in a virtual environment and start the local development server.

> 💡 **Tip:** To compare your local docs with the latest version once you start making significant changes, use the [DEV Deployment DOCS](https://docs.nomad-lab.eu/develop/).

### How to run the tests

```bash
uv run --extra dev pytest
```

---

## Automated Tests

This repository uses GitHub Actions to automatically run a series of tests on every push and pull request to the `main` branch. These tests ensure the quality and integrity of the documentation.

### 1. Link Check

This test checks for broken links in all markdown files (`.md`) within the `docs` and `examples` directories, as well as in the `README.md` file. This ensures that all internal and external links are valid and accessible.

### 2. Documentation Build

This test builds the MkDocs documentation using the `--strict` flag. This flag treats any warnings as errors, ensuring that the documentation is always in a buildable state.

### 3. Pytest

This test runs the `pytest` command to execute all the tests in the `tests` directory. This test runs the `pytest` command to execute all the tests in the `tests` directory. These tests include:

- `test_assets.py`: This test ensures there are no unused assets (e.g., images, data files) in the `docs/` directory by checking if they are referenced in any Markdown files.
- `test_docs.py`: This test verifies that the documentation pages are served correctly, checking for proper HTTP status codes and cache headers.
- `test_pydantic.py`: This test checks helper functions that extract information from Pydantic models, which are used to automatically generate documentation for these models.
- `test_metainfo.py`: This test checks helper functions that extract information from NOMAD's Metainfo models, which are used to automatically generate documentation for these models.

---

## Appendix

### External Contribution Instructions

#### 1. **Fork the Repository**

Click the **Fork** button at the top right of this page to create a copy of the repo under your GitHub account.

#### 2. **Clone Your Fork Locally**

```bash
git clone https://github.com/your-username/nomad-docs.git
cd nomad-docs
```

#### 3. **Create a New Branch for Your Changes**

```bash
git checkout -b my-feature-branch
```

#### 4. **Make and Commit Your Changes**

#### 5. **Push to Your Fork**

```bash
git push origin my-feature-branch
```

#### 6. **Open a Pull Request**

- Go to your fork on GitHub.
- Click **"Compare & pull request"**.
- Choose the base repo (`FAIRmat-NFDI/nomad-docs`) and target branch (e.g., `develop`).
- Describe your changes and submit the PR.

> ✅ Your PR will be reviewed by the maintainers. You don’t need write access to contribute this way.

---

### Help to install Python 3.11 or 3.12

> **Note:** Replace `3.11` with `3.12` below if you prefer to use Python 3.12.

If Python 3.11 is not installed on your system, use the instructions below based on your OS:

#### Debian Linux

```bash
sudo apt install python3.11
```

#### Red Hat Linux

```bash
sudo dnf install python3.11
```

#### macOS

```bash
brew install python@3.11
```

#### Windows PowerShell

1. Download the installer from the [official Python website](https://www.python.org/downloads/release/python-3110/).
2. Run the installer.
3. Make sure to check the box **"Add Python 3.11 to PATH"** during installation.
