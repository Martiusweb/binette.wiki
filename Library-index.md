# Requirements

* Index music files across multiple directories, support multiple file formats (starting with at least mp3).
* Detect new and deleted files.
* Expect duplicates (same content found in multiple files).

Database:

* All operations should be logged (eg: date added or removed from index).
* We support schema migrations between versions of the software.

# Design

## Index

The library index is stored in a SQLite database, on disk (see https://sqlite.org/appfileformat.html).

### Tables/objects:

* Root directory: path
* Track: fingerprint
* File: path, track id, missing (boolean)
* History:  operation (enum), timestamp -- more fields may be required as the parameters of the operation should be included (eg: file path).

### Schema versions

Backwards compatibility (ability to read an older version of the schema) is supported when the new schema is a superset of the old one (the new schema contains new tables or columns). Between versions, we allow addition or removal of columns, but their name must never be reused. Columns updates are not possible (they must be deleted and replaced by a new version).

We will use a dedicated table for all metadata related to the file/database itself:

* `app_metadata`
  * `version`: current version of the schema used by this database
  * `upgraded_from`: previous version of the schema used by this database

We support migrations to newer versions but not rollbacks.

## Fingerprint

Currently the fingerprint will be a hash of the file itself, including metadata. Eventually, we would like the fingerprint to be based on the audio content of the file, and allow to detect inconsistent metadata.

### Identifying vs non identifying metadata

Identifying (should be identical for two tracks with same audio fingerprint):
* Main artist, track name, album, release date

Never identifying (can differ between to files with same audio fingerprint):
* comments
* missing values (empty/null tags)