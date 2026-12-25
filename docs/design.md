# PrincePress — System Design

**Status:** Proposed MVP design  
**Initial deployment:** Princeton Comics (`princetoncomics.ink`, proposed domain; registration not assumed)  
**Repository:** `princepress` (proposed)

## 1. Objective

PrincePress is a small, reusable web application for publishing creative work. Its first use is a family website where children publish hand-drawn comics and share them with friends and family.

The application is a publishing platform, not a creation or AI-processing platform. Contributors may prepare work using any tools they choose. The site defines acceptable submissions, provides a preview, and publishes approved work.

### Design principles

- Deliver a working vertical slice before introducing additional infrastructure.
- Keep application code, deployment configuration, and irreplaceable media separate.
- Prefer standard protocols and portable data over provider-specific abstractions.
- Keep the public brand configurable and independent of the repository name.
- Protect children's identities by design.
- Be maintainable after six months away from the project.
- Understand and verify each milestone before proceeding; do not optimize solely for code-generation speed.

## 2. Requirements

### MVP

- Public, mobile-friendly homepage showing all comics from the latest publication date.
- Chronological archive, with links to individual comics. Visitors need no account.
- One configured administrator approves accounts, assigns pen names and enables or disables publishers.
- Approved publishers sign in with Google using their existing accounts.
- Publishers can select a file or capture a photograph using a mobile browser.
- Validate uploads, provide a publication preview, and require explicit approval.
- Assign the publication date automatically in the America/New_York time zone.
- Support intentional replacement of each publisher’s own comic for the current day without discarding older uploaded originals.
- Store all uploaded original media and sanitized web versions in private cloud object storage.
- Record publication metadata in a persistent, portable SQLite database.
- Allow entire media collections and database backups to be exported independently of the website.
- Never display an authenticated user's real name, email address, or Google account identifier to visitors.
- Support HTTPS and straightforward backup, restore, and repeatable deployment.

### Deferred

Multiple comic strips, video/stop-motion publishing, direct-to-storage browser uploads, automated AI refinement, sophisticated administrative UI, public registration, comments, visitor tracking, queues, microservices and multiple application instances.

Direct upload is a deliberate learning milestone once the basic publishing workflow is working; it can also enable larger media later. Do not build video-specific infrastructure now.

## 3. Architecture

```mermaid
flowchart LR
    B[Browser] -->|HTTPS| W[Flask application]
    W -->|OIDC sign-in| I[Google identity provider]
    W -->|Metadata| D[(SQLite)]
    W -->|Read and write objects| S[(Private object storage)]
```

| Concern | MVP choice |
| --- | --- |
| Application | Python, Flask, same-origin JSON endpoints |
| Browser | HTML, CSS, small amounts of vanilla JavaScript |
| Application server | Gunicorn in production |
| Metadata | SQLite via SQLAlchemy 2.x |
| Authentication | Google OpenID Connect using Authlib |
| Image validation | Pillow |
| Storage | Google Cloud Storage, subject to confirming the account and access |
| Storage interface | Narrow object-storage adapter; see below |
| Source control | GitHub |
| Production runtime | One Linux host with persistent disk, HTTPS and an unprivileged application user; hosting provider to be selected after local validation |

No Cloud Run, Cloudflare, Kubernetes, Node.js build system, separate database server, or message queue is required.

### Storage portability

The storage adapter should expose only the operations actually needed: write an object, read an object, inspect its metadata, and delete a staging object. Add signing only when direct uploads are implemented.

Use S3-compatible object operations through boto3 if the chosen provider supports the needed operations. For Google Cloud Storage, first verify its interoperability endpoint and the basic operations in the development bucket. Its S3 interoperability is not complete and uses HMAC credentials. If this creates unnecessary authentication or compatibility friction, use the native Google Cloud Storage client behind the same small adapter instead.

Keep provider details, bucket names, endpoints and credentials out of the publishing logic. Migration still requires moving objects and reconfiguring permissions, even with a portable interface.

## 4. Publishing workflow

1. The child prepares a comic externally, optionally using an AI tool, scanning app, or image editor.
2. The child signs in and selects or captures an image.
3. The browser submits the file to Flask. Flask authenticates the session and checks publishing permission.
4. Flask validates the upload. It preserves the submitted original privately, creates a sanitized web image and stores both under distinct object keys.
5. A draft is recorded in SQLite. Flask presents the actual sanitized image in a publication preview.
6. The publisher confirms publication. The application assigns today's date and exposes only the approved web version.
7. If that publisher already has a comic for that date, the UI requires explicit confirmation before replacing it. The archive points to the replacement; old versions and original files remain private.

For the initial version, the browser can preview a selected local image before submission. The authoritative preview is the server-validated image. Add Cropper.js only if cropping in the publishing interface is genuinely useful.

### Submission specification (initial proposal)

The same specification may be shared with contributors as a human-readable document and an optional agent-compatible `SKILL.md`. Publishers use their own tools and accounts at their own expense. The application does not send artwork to an AI provider.

| Requirement | Initial proposed value |
| --- | --- |
| Accepted image formats | JPEG and PNG |
| Maximum original upload | 5 MiB |
| Maximum decoded image size | 20 megapixels |
| Web image maximum dimension | 2400 pixels, preserving aspect ratio |
| Minimum useful resolution | Warn if longest dimension is under 800 pixels |
| Aspect ratio | Warn about unusually tall or wide images; do not force a crop |
| Metadata | Strip EXIF, GPS and other unnecessary identifying metadata from public derivative |
| Content | Preserve words, characters, expression and artistic intent |

These are configurable policy defaults, not immutable design constraints. Adjust them after testing actual family comics; some small or detailed comics may need different dimensions.

Use responsive CSS to display the entire comic without distortion. Permit zoom or opening the full-size sanitized web image for legibility.

Validate decoded pixels rather than relying on filenames, extensions or browser-provided MIME types. Enforce request size and decode limits; reject corrupted, unsupported and unsafe inputs. Correct EXIF orientation before creating the derivative. Use the server-generated format and content type for rendering. Warn about poor resolution or framing, but require human review for text legibility, image quality, signatures, faces, school names and other identifying information. No AI quality classifier is required.

### Future: delegated direct upload

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as Flask
    participant S as Object storage
    B->>F: Request upload authorization
    F->>F: Check publisher and create draft
    F-->>B: Short-lived signed upload URL
    B->>S: Upload to private staging object
    B->>F: Notify upload completion
    F->>S: Verify object and inspect actual image
    F->>S: Save sanitized derivative
    F-->>B: Publication preview
    B->>F: Approve publication
```

A signed URL grants a temporary capability to write a specific object; it is not proof of the uploader's Google identity. The application records who requested it. Generate server-selected, unique staging keys; use a short expiration (e.g., five minutes); restrict method, object and upload limits where supported. Configure narrowly scoped bucket CORS for the production and development origins.

Never grant the browser permanent storage credentials. Treat completion notifications as untrusted and verify the actual stored object, ownership and size. Copy or write the verified result to a different immutable key before publication, so reuse of a signed URL cannot change published content. Keep staging objects private and clean abandoned uploads. For video, evaluate resumable uploads separately.

## 5. Data and persistence

The database describes publication state; object storage holds the media bytes. Neither alone is sufficient to reconstruct the entire website, so back up both.

### Minimal relational model

**Publisher**
- `id`: internal primary key
- `oidc_issuer`, `oidc_subject`: unique pair identifying an approved account
- `pen_name`: required public alias, unique by a normalized, case-folded lookup key with a unique index
- `enabled`: revocation switch

**Submission**
- `id`: generated UUID
- `publisher_id`: foreign key
- `original_key`, `web_key`: storage object references
- `title`: optional public title
- `created_at`: UTC timestamp
- `state`: draft, published, or superseded
- `width`, `height`, `content_type`: sanitized image properties

**Publication**
- `publisher_id`: foreign key to Publisher, taken from the authenticated session
- `publication_date`: local publication date, unique per publisher
- `submission_id`: foreign key to currently approved submission

Public queries follow Publication to the associated Submission, never arbitrary uploaded object keys. Use (publisher_id, publication_date) as the Publication primary key and index publication_date separately for the archive. Enforce ownership with a composite foreign key from Publication(publisher_id, submission_id) to a unique pair on Submission(publisher_id, id).

Object keys use random submission IDs rather than personal information or user-supplied filenames:

```text
originals/<submission-id>/original.jpg
web/<submission-id>/comic.jpg
```

Use the actual validated format extension for each original. Keep originals private, including copies later superseded. Do not publish or expose a storage listing.

### Consistency and failure handling

Object storage and SQLite do not share a transaction. Write and validate the new objects before committing a draft. Do not publish any record unless both required objects exist. A failed database write can leave orphan objects; log the submission ID and reconcile later. A failed storage write must not change an existing publication.

In a single SQLite transaction, update the authenticated publisher’s publication pointer for that date and mark the previous submission superseded, with explicit replacement authorization. If another session changes the same publisher’s entry for that date between preview and confirmation, require a fresh confirmation rather than silently overwriting it. Enable foreign keys and set a reasonable busy timeout. Do not run multiple independent instances against separate copies of the database.

Schema changes should be tracked in version control; use an explicit migration procedure (Alembic when schema evolution begins).

## 6. Authentication, privacy and security

- Use standard OIDC authorization-code flow through Authlib. Validate issuer, audience, signature, expiration, nonce and OAuth state using the library.
- Request minimal scopes. Do not store real names, email addresses, passwords or Google tokens. Use the verified issuer and subject as the private account key.
- Keep authenticated identity server-side in an expiring session with an opaque cookie. Use Secure in production, HttpOnly, SameSite, logout and CSRF protection on all state changes. Recheck privileges on each request.
- Test supervised Google accounts before relying on them. Family Link or OAuth restrictions may affect sign-in.
- Separate application-user identity from the workload identity used for cloud storage. Prefer short-lived credentials or workload identity where supported; otherwise use restricted credentials stored outside Git and rotate them. Grant access only to the intended bucket, not provider-wide administration.
- Keep both development and production buckets private. Serve published derivatives via a Flask route initially, with safe response headers and caching. Draft previews require an enabled publisher who owns the draft. Never serve raw uploads through a public path.
- Enable HTTPS, limit request sizes, avoid verbose production errors, and do not log credentials, tokens, signed URLs, or children's personal information.
- Use only separately chosen public pen names for attribution. Keep internal publisher IDs private. Do not expose private identities in filenames, HTML, APIs or metadata. Keep domain registration privacy enabled where available.
- Add a noindex directive to public pages to discourage search indexing. It does not restrict access: anyone with the URL can view public content. Review images for identifying content before publishing.

### Single administrator and publisher enrollment

1. During private setup, the owner signs in through the verified Google flow and reads their own issuer and subject from a protected local setup view. This grants no privileges. Set the verified Google subject as `ADMIN_GOOGLE_SUB` in private server configuration for each environment. Only accept the configured Google issuer. Never promote the first visitor. Missing configuration disables admin access and blocks production startup.
2. Flask checks the verified session against that configuration on every admin page and API request. Only the server operator can change the administrator. Admin access alone does not grant publishing rights.
3. For enrollment, an unapproved user can sign in to obtain a short-lived, single-use code linked to their verified identity. They show it to the administrator in person. This proposed handoff avoids typing Google IDs or collecting email addresses. No publisher record or publishing rights exist yet.
4. The administrator selects **Add publisher**, enters the code and assigns a unique pen name. Consume the code and create the publisher atomically. Reject expired or reused codes and duplicate identities or names. Rate-limit attempts and keep codes out of logs.
5. The administrator can edit a pen name or disable and re-enable access. Check the enabled publisher record on every publisher request, including existing sessions. Disabling keeps published work intact. No self-registration or role editing.

## 7. Application interface

Use three plain HTML pages with vanilla JavaScript and shared CSS. Flask serves the pages and same-origin endpoints. No frontend build, Jinja templates or Flask-Admin required.

| Page | Behavior |
| --- | --- |
| Viewer at / | Latest day, archive, pen-name filter and individual comics share one page. Support deep links at /archive, /archive/<pen-name> and /comic/<pen-name>/<date>. |
| Publisher at /publish | Enabled publishers upload, preview, approve and confirm replacement in place. |
| Administrator at /admin | One protected table with Add publisher, inline pen-name editing and an enabled switch. |

| Method and route | Purpose |
| --- | --- |
| GET /api/comics | Latest day by default. Support archive, pen-name and date filters. Return public fields only. |
| GET /media/<submission-id> | Only a currently published derivative |
| GET /login, GET /auth/callback, POST /logout | Google sign-in and logout |
| POST /enrollment-code | Issue a code to a signed-in account without granting access |
| POST /drafts | Validate multipart upload and return draft metadata |
| GET /drafts/<id>, GET /drafts/<id>/preview | Owner-only draft metadata and sanitized image |
| POST /drafts/<id>/publish | Approve or explicitly confirm replacement |
| GET /api/admin/publishers, POST /api/admin/publishers | Administrator lists publishers or approves one with a code |
| PATCH /api/admin/publishers/<id> | Administrator changes only pen name or enabled status |

## 8. Development, deployment and configuration

Use identical application code in both environments. Isolate data and credentials, not code.

| Setting | Development | Production |
| --- | --- | --- |
| SQLite | Local file under ignored instance directory | Persistent application data directory |
| Object storage | Dedicated private dev bucket | Dedicated private prod bucket |
| Google OIDC | Dev client or dedicated localhost redirect URI | Production HTTPS client/redirect URI |
| Runtime | Flask development server, localhost | Gunicorn on one host behind HTTPS |
| Secrets | Local ignored environment file or credential store | Host secret/configuration mechanisms |

Configuration includes site title, timezone, public base URL, database URL, storage provider/endpoint/bucket, upload limits, OAuth client ID and secret, session key, and credential references. Commit a documented example configuration with placeholders only. Production should fail startup when essential settings are missing. Never connect development to production resources by default.

Suggested repository layout:

```text
princepress/
  app/
    __init__.py
    models.py
    storage.py
    images.py
    auth.py
    routes.py
    pages/  # Flask protects publisher and admin HTML outside static/
    static/
  tests/
  deploy/
  docs/
    design.md
  pyproject.toml
  .env.example
  .gitignore
  README.md
```

Use a Python virtual environment, pinned dependencies and pytest. Use a mocked or temporary storage adapter in automated tests; separately run a small integration test against the real dev bucket. Keep tests free of actual children's artwork and secrets.

Production hosting remains open until the local version works. A single Linux server with persistent disk is the simplest fit for SQLite. If using a new DigitalOcean droplet, deploy as an unprivileged service with systemd and Nginx/Let's Encrypt. After a repeatable manual deployment works, a small GitHub Actions workflow may automate the same steps, without embedding secrets or requiring routine SSH sessions. Do not implement multiple deployment targets.

### Backup and recovery

- Schedule consistent SQLite backups using SQLite's backup mechanism, not an arbitrary copy of a live database file.
- Independently export cloud objects (both originals and public derivatives) to a separate family-controlled storage location; enable object versioning or soft-delete where suitable.
- Maintain the database backup and media export as a coordinated recovery set, referenced by date and object keys. Preserve the database's private identity data securely.
- Retain the deployment/configuration instructions in Git and securely back up necessary secrets outside Git.
- Test recovery into a fresh dev instance: restore database, restore or reconnect media, compare object references and confirm archive rendering. Never assume cloud durability equals backup.
- Document operating costs and billing alerts once the provider is selected. At this scale storage alone should be inexpensive, but actual costs depend on volume, operations and traffic.

## 9. Implementation sequence and verification

Follow the [project plan](project-plan.md) for tasks and completion checks.

| Milestone | Build | Demonstrate understanding and correctness |
| --- | --- | --- |
| 1. Storage | Private dev bucket, restricted credentials, small Python read/write script | Upload and retrieve a test image; explain who has permission and how object keys identify bytes |
| 2. Local upload | Flask, SQLite, image validation and publisher page | Upload, restart and reopen a private preview |
| 3. Publication and viewer | Approval, replacement and public browsing | Two publishers share a date safely and drafts stay private |
| 4. Identity and admin | Google sign-in, configured administrator and publisher management | Test approval, denial and revocation across active sessions |
| 5. Deployment | Persistent production resources, HTTPS, process supervision and backups | Publish from Android, reboot safely, restore a backup in development |
| 6. Optional learning extension | Signed direct upload into staging | Verify permissions, expiry, validation, and that changing a staged object cannot alter published content |

During local development before milestone 4, exercise upload routes with a test publisher only on loopback. Do not deploy or expose an authentication bypass. Production must require real OIDC authentication before accepting publishing requests.

**First action:** confirm the Google Cloud account, create a private development bucket and write the smallest read/write script. Do not configure Flask, SQLite, OAuth, DNS or production hosting until that storage test works.

### MVP acceptance checklist

- [ ] Only the configured administrator can access /admin and its APIs. Signing in alone cannot create a publisher.
- [ ] A visitor can read the latest comic and archive without logging in.
- [ ] An approved child or parent can sign in; unauthorized requests cannot create drafts or publish.
- [ ] A valid original and sanitized derivative are durable in object storage; invalid files are rejected.
- [ ] The actual publication preview is readable and responsive, with no identifying metadata.
- [ ] Two publishers can publish on the same date. Confirmed replacement changes only the acting publisher’s comic and preserves prior originals.
- [ ] Public views and media requests cannot reveal pending drafts or private identities.
- [ ] Production uses HTTPS and survives application/server restarts.
- [ ] The database and object archive are independently recoverable and have been test-restored.
- [ ] README explains setup, configuration, testing, deployment, update, troubleshooting and restoration.

## 10. Decisions still to verify

- Google Cloud account availability, billing, permissions and storage adapter compatibility.
- Sign-in behavior for the children's supervised accounts.
- Name and domain availability at registration; no domain purchase is assumed.
- Suitable image resolution and file limits after testing real artwork.
- Production hosting choice and independent backup destination.

These do not block the first development milestone.
