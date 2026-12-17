# Alain's write-up of the refactoring exercise

<!-- toc -->

- [General Approach](#general-approach)
- [Changes documentation](#changes-documentation)
  * [Minor fix to get a working project](#minor-fix-to-get-a-working-project)
  * [High impact & low complexity changes (Step 1)](#high-impact--low-complexity-changes-step-1)
  * [High impact & medium complexity changes (Step 2)](#high-impact--medium-complexity-changes-step-2)
- [Additional note: PostgreSQL deployment](#additional-note-postgresql-deployment)

<!-- tocstop -->

## General Approach

For this exercise, I adopted the following approach to produce the deliverables.

 1. Get knowledgeable about Chainguard's technology, value proposition, and positioning in the market using:
      - ChatGPT/Codex
      - Chainguard's official documentation
      - Binge-watching tech videos and tutorials on YouTube
 2. Try to treat the project as a black box with complex code inside. I believe this assumption forces me to give change recommendations that would be reasonable compared to a real scenario where it is difficult to measure the impact of structural changes.
 3. The change recommendations will be sorted by their impact and complexity. Ideally, we want to have an immediate, high positive impact on security with low-complexity changes. We want to plan higher-complexity changes for a later time. If this were a PoV, this should help the prospect or customer get an idea of what migrating their entire estate would look like. It is important to show that it is a progressive process and we do not force to do everything in a "Big Bang" fashion. In this exercise I will focus on the high impact changes as they will meet the expectation of the exercice.

## Changes documentation

### Minor fix to get a working project

The default database URL does not reference the right driver. The correct URL should start with `postgresql+psycopg2://` to match the driver specified in `requirements.txt`. This was a minimal fix to establish a working baseline before starting the changes.


### High impact & low complexity changes (Step 1)

| Change Description | Positive Outcome | Comments & Trade-off Explanations |
| --- | --- | --- |
| Switching the base image to Chainguard while keeping the Python 3.11 version series | Reduces exposure to known OS vulnerabilities through maintained, patched image builds. Provides signed images and SBOMs for provenance verification and dependency visibility. Keeping Python 3.11 limits compatibility changes during the migration. | Even though Python 3.11 will run out of support in 11 months, for the time being we don't know what impact a Python version upgrade could have on the internals of this project. To minimize risks to the business, I'm proposing to stick with a safer switch and upgrade when more extensive functional testing is possible. We must not that using the 3.11-slim variant still uses root user as default and retains shells and pip that can constitute a significant attack surface. This should be hardened as a next step. |
| Removing unnecessary packages from the final image: `curl`, `vim`, and `netcat-traditional` | Removes the vulnerabilities associated with these unused packages and reduces the runtime attack surface, image size, and maintenance burden. | These packages may have been added for practical testing by developers, but they present an unnecessary attack surface for production workloads. Therefore, I'm recommending removing the installation steps from the Dockerfile. |
| Disable Flask debug mode by default and make it configurable through `FLASK_DEBUG` | Prevents accidental exposure of the interactive debugger and detailed error pages while retaining an explicit option for local development. | Debug mode is off by default. Developers can enable it with `FLASK_DEBUG=true docker compose up --build` or through a local `.env` file. The general recommendation is to use gunicorn to run production grade python apps instead of the app.run instruction that is reserved for dev environements. However the currently pinned version has 2 critical CVEs. We recommend refactoring this in the next steps using hadneded Chainguard Libraries |

In order to pin the Python image version to 3.11, I had to add the image stream to my Chainguard Organisation

![](screenshots/image.png)

### High impact & medium complexity changes (Step 2)

| Change Description | Positive Outcome | Comments & Trade-off Explanations |
| --- | --- | --- |
| Separate build and runtime stages in the Dockerfile: `3.11-dev` for the builder and minimal `3.11` for runtime | Keeps installation tools in the builder and copies only the application's virtual environment, code, templates, and static files into the final image. Excludes pip and shells from the runtime, reducing its attack surface and maintenance burden. Copying requirements before application code also preserves the dependency installation cache when only code changes. | Both stages must use compatible Python versions and native libraries. The virtual environment lives in `/opt/venv` so the Compose bind mount at `/app` does not hide it. In this project, `entrypoint.sh` simply starts Python, so it can be replaced with a direct `ENTRYPOINT`. More complex startup scripts require adaptation; retaining `3.11-slim` temporarily is an option during a progressive migration. Troubleshooting also requires external tools or a development image because the minimal runtime has no shell. |
| Run the application as the image's existing nonroot user (`65532:65532`) | Limits the permissions available to the application and reduces the impact of a compromise. Application files and dependencies remain root-owned and readable by the runtime user, preventing that user from modifying them under normal image permissions. | The app listens on port 8000 and stores its data in PostgreSQL, so it does not need root privileges. Any future writable directories or mounted volumes must have suitable permissions. Root is used only in the builder stage; the runtime explicitly selects the existing nonroot account. This limits privileges but does not replace dependency patching or application security controls. |

### High impact & high complexity changes (Step 3)

TODO

## Additional note regarding PostgreSQL image deployment

I assume this Docker Compose file is intended for local development and that PostgreSQL would be deployed separately in production. As an additional infrastructure recommendation, outside the application refactoring itself, I recommend using Chainguard's PostgreSQL variant for that separate production deployment. This provides a minimal image with maintained, patched dependencies, signed artifacts, and an SBOM.
