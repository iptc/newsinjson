# ninjs Examples

This folder has one folder of examples for the latest version of each ninjs
branch, and one folder of source XML:

- `3.3` holds examples that follow the ninjs 3.3 schema. These include news
  items and events. The `collection` subfolder holds an event timeline
  sample.
- `2.4` holds examples that follow the ninjs 2.4 schema. The
  `schema-extension` subfolder shows how a provider can extend the schema.
- `1.8` holds examples that follow the ninjs 1.8 schema.
- `NewsML` holds four NewsML 1.2 files from Business Wire. The
  `businesswire-newsml-*.json` examples in the other folders are conversions
  of these files. `1.8` has all four. `2.4` and `3.3` have two.

The examples come from various providers. Most providers do not use these
exact versions of ninjs, so we converted their samples by hand to show each
version.

The unit tests in `validation/python/runtests.py` validate every example
directly inside the `1.8`, `2.4` and `3.3` folders against the working draft
of its branch. They do not validate the files in subfolders.

The latest ninjs schemas are available at:

    https://www.iptc.org/std/ninjs/ninjs-schema_3.3.json
    https://www.iptc.org/std/ninjs/ninjs-schema_2.4.json
    https://www.iptc.org/std/ninjs/ninjs-schema_1.8.json

When a new version is released, the folders are renamed to the new version
number.
