# PrincePress project plan

**First demo** — Upload a test comic from a local browser, restart Flask and reopen the private preview. [Detailed walkthrough](first-upload.md) · [System design](design.md)

## 1. Prove private storage works

- [x] Confirm project and billing, choose the region and create one private development bucket for all test publishers.
- [x] Add ignore rules, create the virtual environment and pin the Google Cloud Storage client in pyproject.toml.
- [ ] Run `uv sync` successfully and commit uv.lock with the project after Git initialization.
- [ ] Configure restricted development access outside Git and verify application permissions with the storage test.
- [ ] Write a standalone script to upload a synthetic image under a unique key, inspect metadata and retrieve it. Record the chosen client and setup instructions.

**Done when** the returned bytes match and an anonymous read fails. Defer production resources.

## 2. Build the first demo

- [ ] Add Flask, SQLite, SQLAlchemy and pytest. Use a test publisher on localhost only.
- [ ] Validate JPEG and PNG uploads, preserve originals, strip identifying metadata from derivatives and save draft records only after both writes succeed.
- [ ] Build /publish with a file picker, optional title, upload status, errors and a stored preview.

**Done when** the preview survives restart, invalid files are rejected and failed storage writes leave no usable draft.

## 3. Publish and read locally

- [ ] Add explicit approval, New York dates and one publication per publisher per day.
- [ ] Build the viewer with latest comics, archive and pen-name/date links.
- [ ] Test same-day replacement, stale confirmations and two publishers on one day.

**Done when** only approved images resolve publicly and replacing one comic preserves both publishers’ originals and the other entry.

## 4. Control access

- [ ] Integrate Google sign-in, configure the owner privately and verify supervised account compatibility.
- [ ] Build the single admin table and test enrollment with a trusted account. Confirm the proposed code handoff with the family before implementation.
- [ ] Test direct API access as a visitor, unapproved user, publisher and administrator. Test CSRF, code replay, draft ownership and disabling a signed-in publisher.

**Done when** only the configured owner can approve accounts, revocation takes effect on the next request and public output contains no private account data.

## 5. Launch and verify recovery

- [ ] Select one host, provision separate production storage and credentials, and configure HTTPS, persistent SQLite, Gunicorn and restart supervision.
- [ ] Verify production rejects test authentication. Publish from Android and check the archive after reboot.
- [ ] Schedule SQLite backups and independent media exports. Restore both into isolated development storage and document recovery and costs.

**Done when** the restored archive renders and the [MVP acceptance checklist](design.md#mvp-acceptance-checklist) passes. Consider direct uploads only after launch.
