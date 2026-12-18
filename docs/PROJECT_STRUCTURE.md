# Project Structure

This document describes the intended organization of the repository. It is a planning document; it does not imply that application source files have already been published.

## Top-level files

| Path | Purpose |
| --- | --- |
| `README.md` | Project overview, status, and entry points to documentation |
| `CHANGELOG.md` | Project and release history |
| `CONTRIBUTING.md` | Contribution workflow and expectations |
| `SECURITY.md` | Responsible vulnerability reporting and secret-handling rules |
| `.gitignore` | Excludes local runtime artifacts and sensitive files |

## Documentation

The `docs/` directory contains project design notes, installation guidance, and roadmap material. Installation instructions will be finalized only after the actual source package and supported environment are verified.

## Screenshots

The `screenshots/` directory is reserved for authentic captures of the application in operation. Images must come from the real program; mockups and generated UI images are not acceptable as product screenshots.

## Application source

The application source has intentionally not been added yet. When it is ready, the repository will clearly separate launch scripts, manager logic, and any supporting resources.
