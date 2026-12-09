# Awesome Open Library [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of the book ecosystem around [Open Library](https://openlibrary.org) — the providers that supply its ebooks, the apps people use to track and read books, the universal catalogs it reconciles against, the library systems that lend, and the services that assess and recommend.

[Open Library](https://openlibrary.org) is an open, editable catalog of books, one web page for every book ever published, built by the [Internet Archive](https://archive.org). This list maps the wider world it connects to. Contributions welcome — see [Contributing](#contributing).

**Legend:** ☑️ integrated into Open Library · 🏃 integration in progress · ❌ not yet integrated · *(deprecated / acquired where noted)*

## Contents

- [Trusted Book Providers](#trusted-book-providers) — sources of ebooks integrated into Open Library
- [Social Book Logging](#social-book-logging) — track and share your own library
- [AT Protocol & Bluesky Book Projects](#at-protocol--bluesky-book-projects) — decentralized, interoperable book apps
- [Universal Book Catalogs](#universal-book-catalogs) — large-scale bibliographic databases
- [Library Systems (Lending)](#library-systems-lending) — borrow ebooks and audiobooks
- [Booksellers](#booksellers) — buy books and audiobooks
- [Book Assessment & Recommendations](#book-assessment--recommendations) — ratings, reading levels, and curation
- [Standards & Identifiers](#standards--identifiers) — the schemes that tie book data together
- [Sunset & Acquired Services](#sunset--acquired-services) — notable projects no longer running
- [Contributing](#contributing)

## Trusted Book Providers

Sources whose freely readable books are (or are being) surfaced directly in Open Library.

- ☑️ [Project Gutenberg](https://www.gutenberg.org) — 70,000+ free public-domain ebooks.
- ☑️ [OpenStax](https://openstax.org) — free, peer-reviewed, openly licensed textbooks.
- ☑️ [Standard Ebooks](https://standardebooks.org) — carefully produced, free public-domain ebooks.
- ☑️ [LibriVox](https://librivox.org) — free public-domain audiobooks read by volunteers.
- ☑️ [Pressbooks](https://pressbooks.com) — open-book publishing platform (open educational resources).
- 🏃 [Book Dash](https://bookdash.org) — openly licensed African storybooks for early-childhood literacy.
- 🏃 [Cita Press](https://citapress.org) — free, openly licensed library of books by women.
- ❌ [The Free Library](https://www.thefreelibrary.com) — large online collection of classic texts.
- ❌ [Global Digital Library](https://digitallibrary.io) — openly licensed early-grade reading resources in many languages.

### Proposed / Requested

Community-requested providers tracked on the Open Library issue tracker ([full backlog](https://github.com/internetarchive/openlibrary/issues?q=is%3Aissue+is%3Aopen+label%3A%22Theme%3A+Trusted+Book+Providers%22)):

- [OpenEdition Books](https://books.openedition.org/) — open-access books in the humanities and social sciences ([#8842](https://github.com/internetarchive/openlibrary/issues/8842)).
- [Wikisource](https://wikisource.org) — the free library of source texts ([#9671](https://github.com/internetarchive/openlibrary/issues/9671)).
- [Wikibooks](https://www.wikibooks.org) — open-content textbooks ([#10843](https://github.com/internetarchive/openlibrary/issues/10843)).
- [Europeana](https://www.europeana.eu) — Europe's digital cultural-heritage library ([#7385](https://github.com/internetarchive/openlibrary/issues/7385)).
- [MIT Press](https://mitpress.mit.edu) — open-access scholarly books ([#7324](https://github.com/internetarchive/openlibrary/issues/7324)).
- [Aozora Bunko](https://www.aozora.gr.jp) — free Japanese public-domain texts ([#7842](https://github.com/internetarchive/openlibrary/issues/7842)).
- [Polona](https://polona.pl) — the National Library of Poland's digital library ([#8784](https://github.com/internetarchive/openlibrary/issues/8784)).
- [Audiocité](https://www.audiocite.net) — free French-language public-domain audiobooks ([#8193](https://github.com/internetarchive/openlibrary/issues/8193)).
- [Diasporiana](https://diasporiana.org.ua) — Ukrainian diaspora digital archive ([#7554](https://github.com/internetarchive/openlibrary/issues/7554)).
- National & language libraries also requested: [Digital Staatsbibliothek zu Berlin](https://github.com/internetarchive/openlibrary/issues/7851), [Digital Archive Ontario](https://github.com/internetarchive/openlibrary/issues/7802), [National Library of Ukraine](https://github.com/internetarchive/openlibrary/issues/7045), [knihi.com](https://github.com/internetarchive/openlibrary/issues/7527) (Belarusian), [chtyvo.org.ua](https://github.com/internetarchive/openlibrary/issues/7528), and more in the backlog above.

## Social Book Logging

Apps and services for tracking what you read, building shelves, and sharing with other readers.

- [Goodreads](https://www.goodreads.com) — the largest book-cataloging social network (Amazon-owned).
- [The StoryGraph](https://www.thestorygraph.com) — reading tracker with mood- and pace-based recommendations.
- [LibraryThing](https://www.librarything.com) — long-running personal cataloging and book community.
- [Hardcover](https://hardcover.app) — modern, community-funded social reading tracker.
- [Fable](https://fable.co) — social reading app built around book clubs and curated lists.
- [Maratona](https://maratona.app) — bookshelf and reading-notes organizer (alternative to Skoob).
- [Gleeph](https://www.gleeph.net) — social reading network for discovery and tracking (uses Open Library data).
- [Margins](https://margins.app) — book tracker with a built-in reading timer; imports from Goodreads/StoryGraph.
- [Booqsi](https://www.producthunt.com/products/booqsi) — social platform for book lovers, positioned as an Amazon-free Goodreads alternative.
- [Bookmory](https://apps.apple.com/us/app/id1515533482) — reading tracker with progress, timer, stats, and Markdown/Excel export.
- [TBR](https://apps.apple.com/us/app/tbr-bookshelf/id1614891654) — iOS reading tracker for to-be-read, reading, and finished shelves, with ratings, reviews, and reading goals; imports from Goodreads.
- [Micro.blog](https://micro.blog) + [Epilogue](https://epilogue.pub) — indie blogging platform with a companion books/reading app.
- [Openshelf](https://github.com/Swappppy/Openshelf) — FOSS Android reading app that integrates with Open Library.

## AT Protocol & Bluesky Book Projects

An emerging ecosystem of decentralized, interoperable book apps built on the [AT Protocol](https://atproto.com) (the protocol behind Bluesky), coordinating around a shared book lexicon. See the [Books Working Group](https://tangled.org/books-wg.tngl.sh/lexicons) and [Lexicon Community](https://lexicon.community), and the originating discussion, *[In which a book lexicon is born](https://discourse.atmosphere.community/t/in-which-a-book-lexicon-is-born/1042)*.

- [BookHive](https://bookhive.buzz) — reading tracker and shelves on ATProto, with daily public data exports ([repo](https://github.com/nperez0111/bookhive)).
- [BookWyrm](https://joinbookwyrm.com) — decentralized, federated (ActivityPub) social reading; created by Mouse (former Internet Archive).
- [Bibliograph](https://github.com/olamaelcu/bibliograph) — AppView prototype for book records on ATProto.
- [Livtet](https://github.com/olamaelcu/livtet) — reader-side companion app using DID-prefix AppView routing.
- [PassingReads](https://passingreads.org) — tracks the sharing and passing-on of physical books.
- [Audiobookshelf](https://www.audiobookshelf.org) — self-hosted audiobook/ebook server; ATProto reading-progress sync in progress.
- *Nascent:* **Dracome** (edition-first app merging Open Library + DNB records), **Byline.pub** (author/book records), **CAVU Reader**, **Semble** — early ATProto book builders with lexicons under active discussion.

## Universal Book Catalogs

Large bibliographic databases used for reconciliation, metadata, and identifiers.

- [WorldCat](https://www.worldcat.org) — global union catalog of library collections (OCLC).
- [Google Books](https://books.google.com) — massive scanned-book index and metadata source.
- [BookBrainz](https://bookbrainz.org) — open database of book metadata (MetaBrainz / MusicBrainz family).
- [Inventaire](https://inventaire.io) — open, Wikidata-backed catalog for sharing and tracking physical books.
- [Wikidata](https://www.wikidata.org) — open, structured knowledge base with rich book, edition, and author data.
- [ISBNdb](https://isbndb.com) — commercial database of ISBN-indexed book metadata and pricing.
- [Deutsche Nationalbibliothek (DNB)](https://www.dnb.de) — the German National Library's authoritative catalog.

## Library Systems (Lending)

Platforms that lend ebooks and audiobooks, typically through libraries.

- [Libby / OverDrive](https://libbyapp.com) — borrow ebooks and audiobooks from your public library ([OverDrive](https://www.overdrive.com)).
- [Hoopla](https://www.hoopladigital.com) — instant library borrowing of ebooks, audiobooks, and more.
- [The Palace Project](https://thepalaceproject.org) — open, library-owned reading platform and book marketplace (bookserver / OPDS).
- [WorldCat](https://www.worldcat.org) — "find in a library near you" discovery-to-lending (OCLC).
- [HathiTrust](https://www.hathitrust.org) — large shared digital library from research institutions.
- [World Public Library](https://worldlibrary.org) — large subscription collection of digital books.

## Booksellers

Retailers often used as "buy this book" links, including options that support independent bookstores.

- [Bookshop.org](https://bookshop.org) — online bookstore that financially supports local independent bookshops.
- [Libro.fm](https://libro.fm) — audiobook retailer that supports independent bookstores.

## Book Assessment & Recommendations

Potential integration partners for ratings, reading levels, and curated recommendations.

- [Common Sense Media](https://www.commonsensemedia.org) — age ratings and content reviews for books and media.
- [Five Books](https://fivebooks.com) — expert-curated book recommendations through interviews.
- [Lexile](https://lexile.com) — reading-level measures for matching readers to texts.

## Standards & Identifiers

The schemes and shared vocabularies that let book data move between systems.

- [Books Working Group lexicons](https://tangled.org/books-wg.tngl.sh/lexicons) — shared AT Protocol lexicons for books (`community.lexicon.media.book.*`).
- [Shelvd Identifiers Wiki](https://www.shelvd.org/wiki/identifiers) — a catalog of book and author identifier schemes.
- Common identifiers: **ISBN**, **ASIN**, **OCLC**, **LCCN**, **OLID** (Open Library), plus author identifiers **ORCID**, **ISNI**, and **VIAF**.

## Sunset & Acquired Services

Notable book apps and services that were acquired, merged, or shut down — kept here for the historical record, since their fates shape today's ecosystem.

- **BookLamp** — "Pandora for books," a book-recommendation engine; *acquired by Apple (2014)*.
- **Readmill** — social ebook reader with shared highlights; *acquired by Dropbox, shut down (2014)*.
- **Oyster** — ebook subscription service ("Netflix for books"); *wound down (2015), team largely to Google*.
- **Shelfari** — early book-cataloging social network; *acquired by Amazon, merged into Goodreads, shut down (2016)*.
- **Bookish** — publisher-backed recommendation site; *sold to Zola Books*.
- **Shelfjoy** — social book-recommendation app; *discontinued*.
- **Bibliogs** — bibliographic catalog; *discontinued*.

## Contributing

This list is maintained by [ArchiveLabs](https://github.com/ArchiveLabs). Found a broken link, a missing project, or a status that's out of date? Open a pull request or an issue. Please keep entries to one concise line, link to the project's own site where possible, and add a short, factual description.
