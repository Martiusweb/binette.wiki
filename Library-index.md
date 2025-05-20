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

* _Root directory_: the root directory is a base path for one or more tracks stored under this root directory. The root directory can change, and that should be acceptable: the track location should always be relative to a root row.
* _File_: root id, path, track id, missing (boolean)
* _Track_: fingerprint - we might eventually store track metadata in this table, which would be considered SoT metadata.
  a track represents an unique audio track. The same track can be found in multiple files. The track exists in the database even if it's no longer associated with any file.
* _History_:  operation (enum), timestamp -- more fields may be required as the parameters of the operation should be included (eg: file path).

### Schema versions

Backwards compatibility (ability to read an older version of the schema) is supported when the new schema is a superset of the old one (the new schema contains new tables or columns). Between versions, we allow addition or removal of columns, but their name must never be reused. Columns updates are not possible (they must be deleted and replaced by a new version).

We will use a dedicated table for all metadata related to the file/database itself:

* `app_metadata`
  * `version`: current version of the schema used by this database
  * `upgraded_from`: previous version of the schema used by this database

We support migrations to newer versions but not rollbacks.

## Fingerprint

Currently the fingerprint will be a hash of the file itself, including metadata. Eventually, we would like the fingerprint to be based on the audio content of the file, and allow to match files even if the metadata is inconsistent.

A fingerprint should always be paired with an identifier of the fingerprint algorithm used, so that we maintain backward compatibility (eg: fingerprint of a deleted file can't be recomputed, but the item may still be in the database, constructed from an older version). 

### Identifying vs non identifying metadata

Identifying (should be identical for two tracks with same audio fingerprint):
* Main artist, track name, album, release date

Never identifying (can differ between to files with same audio fingerprint):
* comments
* missing values (empty/null tags)

## Implementation hints

In rust, tables match objects implementing a `Persist` trait (name can change), providing minimal CRUD methods. functions or methods to retrieve a collection of objects are not part of a common trait (or at least, not the `Persist` one).

Questions:

* How do objects implementing the trait access the connection to the file? Can we provide access to SQL methods only to objects implementing the trait? Alternatively, we make access to the connection mod or crate public only.