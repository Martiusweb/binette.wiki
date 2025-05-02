Welcome to the binette wiki!

This Wiki will be used to track a potential roadmap and the design of the main features of Binette.

I have lots of ideas and very little time, so I'd like to make sure this project doesn't become side quests first.

# Roadmap

* Library management
  * detection of duplicates files (hash based)
  * detection of duplicate tracks (metadata or content based)
  * Shared storage/NAS management (one location as main, other locations are copies allowed to be incomplete)

* ID3 tags management
  * Clean ID3 tags
  * Clean Artwork

* Download management
  * Bandcamp downloads

# Designs

* [[Library-Index]]

Architecture Fundamentals:

* Support multiple folders to index.
* Index is stored in a sqlite database.
* We keep an history of all operations, especially writes.
* Files can change, especially metadata. The hash must support this (we can use multiple hashes for different parts of the file?).

# Principles

* Main programming language is Rust.
* If a UI is needed, we would probably use Flutter/Dart.