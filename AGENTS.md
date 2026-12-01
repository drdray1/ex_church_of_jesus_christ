# ExChurchOfJesusChrist

The scriptures of The Church of Jesus Christ of Latter-day Saints, compiled
into Elixir and modeled on churchofjesuschrist.org/study/scriptures.

It contains all five standard works (87 books, 1,582 chapters, 41,995 verses)
**in the library**, so it needs no network access, database, or runtime setup.
Volumes are modules with books/chapters/verses. README has the volume table
and query helpers.

Do not add a network client or a database. Tests can run fully offline.

- Run `mix test` and `mix format --check-formatted` before committing.
- Do not add dependencies unless asked. Keep the public API stable.
