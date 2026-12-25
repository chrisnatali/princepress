# First milestone — upload and preview a comic

Build one local publisher page where a test publisher can enter an optional title, upload a JPEG or PNG, and see the sanitized preview retrieved from private storage. The result is a draft. Nothing is public yet.

## Five steps

1. **Prepare the local project.** Create a Python virtual environment, record dependencies, and ignore local credentials, environment files and the SQLite instance directory. Document development settings using placeholders. Keep production settings separate.
2. **Set up private development storage.** Confirm the Google Cloud project and billing. Create one development bucket with public access blocked. Give the application restricted access to this bucket. Keep credentials outside the repository and browser. Create a separate private production bucket when preparing to deploy.
3. **Prove storage works independently.** Use a small Python script to write a synthetic test image under a unique key, inspect its metadata, read it back and compare bytes. Verify anonymous access fails. Try the planned S3-compatible client with Google Cloud Storage, using the native client if simpler. Proceed once this works.
4. **Save a draft through Flask.** Bind to loopback only and use a server-selected test publisher. Add SQLite tables and a POST /drafts endpoint accepting a file and optional title. Apply the [image rules](design.md#4-publishing-workflow), preserve the original, and generate a sanitized web copy. Store both before committing the draft. Return its ID and an owner-only preview URL. Test invalid files and simulated storage failures.
5. **Build and verify the publisher page.** Serve static HTML, CSS and vanilla JavaScript at /publish. Submit the form with FormData, show validation errors and display the stored web copy through Flask. Restart Flask and verify the draft and preview still resolve by ID. Confirm neither object is public. Require real sign-in and authorization before exposing the app beyond localhost.

## Where the data lives

A bucket is a container for many objects. Each object has a unique name within its bucket, called a key. All publishers share the bucket for their environment. The slashes in a key group related objects by name. Flask controls who can see them.

For example, a submission with the shortened ID `a42` could have two objects in the development bucket.

- `originals/a42/original.png` holds the submitted file.
- `web/a42/comic.jpg` holds the sanitized preview and eventual public image.

SQLite tracks the relationships. The example below shows the rows after a later publication step.

| Table | Example | Purpose |
| --- | --- | --- |
| Publisher | ID 7, pen name “Ink Fox” | Maps a public alias to a private account |
| Submission | ID a42, publisher ID 7, title “Moon Picnic”, both object keys | Records who submitted the artwork and where to find it |
| Publication | (7, 2026-12-25) → a42 | Selects the approved submission for that publisher and day |

Index Submission.publisher_id for a publisher's work. Use (publisher_id, publication_date) as the Publication primary key and index publication_date separately for archive lookups. Join on submission ID to find published comics by publisher and date. Titles can repeat.

Readers look up comics by pen name. For example, /archive/Ink%20Fox lists Ink Fox’s work and /comic/Ink%20Fox/2026-12-25 selects one day. Resolve the name through a unique, normalized, case-folded index to the private publisher ID, then query Publication. Only return published work. Never expose account details or use the pen name for authorization.

## Next milestone — approve and view

On explicit approval, assign the date in America/New_York. A draft uploaded just before midnight and approved just after midnight belongs to the new day. Each publisher can publish **one comic per day**. Derive the publisher from the session and verify ownership of the draft. Require confirmation only when replacing that publisher’s own entry. Keep prior versions private. Test that two publishers can publish on the same date and replacing one comic leaves the other unchanged. Show all comics from the latest publication date on the homepage.

Build the viewer as a second static page that requests published metadata from Flask and loads only currently published web images.

The third page, /admin, comes with Google sign-in in phase 4 of the [project plan](project-plan.md). See the [design](design.md) for access rules.
