# Requirements

* Index music files across multiple directories, support multiple file formats (starting with at least mp3).
* Detect new and deleted files.
* All operations should be logged (eg: date added or removed from index).
* Expect duplicates (same content found in multiple files).

# Design

## Index
The library index is stored in a SQLite database.

Tables/objects:

* Root directory: path
* Track: fingerprint
* File: path, track id, missing (boolean)
* History:  operation (enum), timestamp

## Fingerprint

Currently the fingerprint will be a hash of the file itself, including metadata. Eventually, we would like the fingerprint to be based on the audio content of the file, and allow to detect inconsistent metadata.

### Identifying vs non identifying metadata

Identifying (should be identical for two tracks with same audio fingerprint):
* Main artist, track name, album, release date

Never identifying (can differ between to files with same audio fingerprint):
* comments
* missing values