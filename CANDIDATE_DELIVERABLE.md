# Alain's write-up of the refactoring exercise

<!-- toc -->

- [General Approach](#general-approach)
- [Changes documentation](#changes-documentation)
  * [Minor fix to get a working project](#minor-fix-to-get-a-working-project)
  * [High-impact & low-complexity changes (Step 1)](#high-impact--low-complexity-changes-step-1)
  * [High-impact & medium-complexity changes (Step 2)](#high-impact--medium-complexity-changes-step-2)
  * [High-impact & high-complexity changes (Step 3)](#high-impact--high-complexity-changes-step-3)
- [Additional notes](#additional-notes)
- [Use of AI](#use-of-ai)

<!-- tocstop -->

## General Approach

For this exercise, I adopted the following approach to produce the deliverables:

1. Learn about Chainguard's technology, value proposition, and market positioning using:
   - ChatGPT/Codex
   - Chainguard's official documentation
   - Tech videos and tutorials on YouTube
2. Treat the project as a black box with complex code inside. I believe this assumption encourages recommendations that would be reasonable in a real-world scenario where it is difficult to measure the impact of structural changes.
3. Sort the recommendations by impact and complexity. Ideally, we want to make substantial, immediate security improvements through low-complexity changes and schedule higher-complexity changes for later. If this were a PoV, this approach should help the prospect or customer understand what migrating their entire estate would look like. It is important to show that migration is a progressive process and does not require doing everything in a single "big bang." In this exercise, I will focus on high-impact changes to meet the exercise's expectations.

## Changes documentation

![High-level summary of the changes and their dependencies](screenshots/changes-overview.svg)

### Minor fix to get a working project

The default database URL does not reference the right driver. The correct URL should start with `postgresql+psycopg2://` to match the driver specified in `requirements.txt`. This was a minimal fix to establish a working baseline before starting the changes.

### High-impact & low-complexity changes (Step 1)

| Change Description | Positive Outcome | Comments & Trade-off Explanations |
| --- | --- | --- |
| Switch the base image to Chainguard while keeping the Python 3.11 version series | Reduces exposure to known OS vulnerabilities through maintained, patched image builds. Provides signed images and SBOMs for provenance verification and dependency visibility. Keeping Python 3.11 limits compatibility changes during the migration. | Even though Python 3.11 will reach the end of support in 11 months, we do not yet know what impact a Python version upgrade could have on the internals of this project. To minimize business risk, I propose keeping the current Python version during the image migration and upgrading when more extensive functional testing is possible. Note that the `3.11-slim` variant still runs as root by default and retains shells and pip, which can constitute a significant attack surface. These aspects should be hardened in the next step. |
| Remove unnecessary packages from the final image: `curl`, `vim`, and `netcat-traditional` | Removes the vulnerabilities associated with these unused packages and reduces the runtime attack surface, image size, and maintenance burden. | These packages may have been added for practical testing by developers, but they present an unnecessary attack surface for production workloads. Therefore, I recommend removing the installation steps from the Dockerfile. |
| Disable Flask debug mode by default and make it configurable through `FLASK_DEBUG` | Prevents accidental exposure of the interactive debugger and detailed error pages while retaining an explicit option for local development. | Debug mode is off by default. The current main image runs Gunicorn; `FLASK_DEBUG` applies only when explicitly starting Flask's development server for local development. Earlier Python-only image steps retain the development server's behavior. |

To pin the Python image version to 3.11, I had to add the image stream to my Chainguard organization. Otherwise I would have had to use the latest version which is not a good practice for stability.

![Python 3.11 image stream in the Chainguard organization](screenshots/image.png)

### High-impact & medium-complexity changes (Step 2)

| Change Description | Positive Outcome | Comments & Trade-off Explanations |
| --- | --- | --- |
| Separate build and runtime stages in the Dockerfile: `3.11-dev` for the builder and minimal `3.11` for the runtime | Keeps installation tools in the builder and copies only the application's virtual environment, code, templates, and static files into the final image. Excludes pip and shells from the runtime, reducing its attack surface and maintenance burden. Copying requirements before application code also preserves the dependency installation cache when only code changes. | Both stages must use compatible Python versions and native libraries. The virtual environment lives in `/opt/venv`, so the Compose bind mount at `/app` does not hide it. In this project, `entrypoint.sh` simply starts Python, so it can be replaced with a direct `ENTRYPOINT`. More complex startup scripts require adaptation; retaining `3.11-slim` temporarily is an option during a progressive migration. Troubleshooting also requires external tools or a development image because the minimal runtime has no shell. |
| Run the application as the image's existing nonroot user (`65532:65532`) | Limits the permissions available to the application and reduces the impact of a compromise. Application files and dependencies remain root-owned and readable by the runtime user, preventing that user from modifying them under normal image permissions. | The app listens on port 8000 and stores its data in PostgreSQL, so it does not need root privileges. Any future writable directories or mounted volumes must have suitable permissions. Root is used only in the builder stage; the runtime explicitly selects the existing nonroot account. This limits privileges but does not replace dependency patching or application security controls. |

### High-impact & high-complexity changes (Step 3)

| Change Description | Positive Outcome | Comments & Trade-off Explanations |
| --- | --- | --- |
| Upgrade Flask to `3.1.3`, Gunicorn to `27.0.1`, and Requests to `2.34.2`, installing through Chainguard Libraries | Addresses the six known CVEs identified in the previously pinned versions while retaining authenticated dependency installation. | Framework and server upgrades require functional tests and a fresh advisory audit of the installed dependency tree. Credentials are supplied as a BuildKit secret. |
| Pin the complete Python dependency tree in `app/requirements.lock` | Pins all 18 direct and transitive dependency versions and records artifact hashes from the Chainguard index. The Docker build requires matching hashes and prebuilt wheels, preventing silent dependency upgrades or acceptance of unrecorded artifacts. | Keep direct dependencies in `app/requirements.txt` and regenerate the lock with `uv pip compile` after changing them. The lock targets Python 3.11 on Linux amd64 and requires validation for other platforms. |
| Start the application with Gunicorn rather than Flask's development server | Provides a production WSGI server with worker supervision, container output logging, and graceful shutdown handling. | The initial configuration uses one worker because `db.create_all()` executes during application import. Database initialization should be separated before increasing workers. The `app.run()` block remains available for explicit local development and is not executed by Gunicorn. |

## Additional notes

The following table summarizes the migration from `python:3.11-slim` to Chainguard's minimal `python:3.11` and the dependency upgrades:

| Scope | Distinct CVEs before | Distinct CVEs after |
| --- | ---: | ---: |
| Base image only | 132 | 14 |
| Complete application image | 226 | 117 |
| Direct Python dependencies | 6 | 0 |

The Grype 0.122.1 scans used the same database (2026-12-16); Python dependency counts are based on `pip-audit`.

I assume this Docker Compose file is intended for local development and that PostgreSQL would be deployed separately in production. As an additional infrastructure recommendation, outside the application refactoring itself, I recommend using Chainguard's PostgreSQL variant for that separate production deployment. This provides a minimal image with maintained, patched dependencies, signed artifacts, and an SBOM. The Docker Compose configuration also binds published ports to all network interfaces. For local development, I recommend binding them only to the loopback interface.

To reduce the remaining CVEs further, the following recommendations from the scans should be assessed and tested for their impact on application functionality:

- **PostgreSQL driver upgrade:** evaluate a newer Chainguard-built `psycopg2-binary` wheel with patched bundled OpenSSL and libpq libraries, then regenerate the lock and rescan. Verify compatibility with the PostgreSQL server version.
- **Refresh the Python runtime:** rebuild with updated Chainguard image digests and assess a newer supported Python minor version after functional testing. Preserve matching builder/runtime versions and verify the resulting image rather than assuming a version change removes every finding.
- **Remove unused dependencies:** review whether `requests` and `humanize` are needed. Removing unnecessary libraries also removes their transitive dependencies and reduces future patching work.

## Use of AI

ChatGPT Codex was used to help with the following tasks:

- Installing `chainctl`.
- Setting up Chainguard pull tokens for libraries and containers.
- Scanning the existing images, generating `VULNERABILITY_SUMMARY.md`, and understanding relevant Python CVEs.
- Generating the diagram summarizing the changes and their dependencies.
- Discussing code analysis specific to Python libraries and best practices.
- Correcting typos, grammar, and spelling in this document.
- Refactoring code and Dockerfiles based on my intent and prioritization.
