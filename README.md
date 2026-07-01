# Enhanced Text Generation MLOps

A planned text generation system intended to demonstrate MLOps practices (LSTM-based model, FastAPI serving, Docker, CI/CD).

## Current Status

This repository is in an early, pre-implementation state. At the moment it contains only project
metadata (license, `.gitignore`, this README) and **no source code yet** — no model training
code, no API, no Dockerfile, and no automated tests or CI pipeline.

The sections below describe the intended direction of the project so contributors know what to
build next, not what already exists.

## Planned Tech Stack

- **Python** (implied by the project's `.gitignore`)
- **LSTM** for text generation
- **FastAPI** for serving the trained model over a REST API
- **Docker** for containerized deployment
- **GitHub Actions** for CI/CD once there is code to test/build

## Roadmap

- [ ] Add the initial model training code (data loading, LSTM model, training script)
- [ ] Add `requirements.txt` / `pyproject.toml` with pinned dependencies
- [ ] Add a FastAPI app exposing a text-generation endpoint
- [ ] Add a Dockerfile for containerized deployment
- [ ] Add unit tests
- [ ] Add a GitHub Actions workflow (lint + test) once the above exists

## Contributing

Since there is no code yet, the most useful contribution right now is a first working version of
the training script and/or the API skeleton described above. Please keep the README in sync with
whatever is actually implemented in each change.

## License

MIT — see [LICENSE](LICENSE).
