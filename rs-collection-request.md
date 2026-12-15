# Remote Settings collection request: `ads-config`

Docs: [Remote Settings, Getting started](https://remote-settings.readthedocs.io/en/latest/getting-started.html).
File the request with the pre-filled form from the "Create a new collection" section of that page (Bugzilla, product **Cloud Services**, component **Server: Remote Settings**).

Checked on 2026-12-15: no collection with the name `ads-config` exists in the `main` bucket.

The pull request entry for `kinto.prod.yaml` is ready on the branch `add-ads-config-collection` in `~/src/remote-settings-permissions`. The schemas below are copied from it. If you change one, change both.

## Fields of the request form

- **Collection name:** `ads-config`
- **Bucket:** `main` (default)
- **Description:** Configuration for Firefox ads code that more than one ads surface can use (sponsored Suggest now, New Tab and mobile later). The collection holds more than one kind of record. Each record has a `type`. Clients use only the record types that they know. First use: the list of add-ons that block ad redirects, so that Firefox can tell Merino not to serve these ads (`supports_redirect_ads`).
- **Cost center:** TODO (number)
- **Estimated size:** fewer than 20 records, less than 5 kB.
- **Editors (LDAP emails):** abed@mozilla.com, darichards@mozilla.com, eayling@mozilla.com, kleftin@mozilla.com, llisi@mozilla.com, lrogers@mozilla.com, mlifshin@mozilla.com, ngilbertbaffoe@mozilla.com
- **Reviewers (LDAP emails):** the same people as the editors. Remote Settings does not let a person approve their own change, so each change still gets a second person.
- **Attachments:** no.
- **Target filters (JEXL):** yes. Editors can limit a record to some Firefox versions, channels, or locales with `filter_expression`.
- **Record IDs:** set by the editor (the schema has a required `id` property with the pattern `^[a-z0-9-]+$`), so that IDs are easy to read in reviews. Use `<type>-<name>`, for example `redirect-blocker-ublock-origin`. Firefox does not look up records by ID.
- **Admin UI collection settings:**
  - Record list columns: `id`, `type`, `redirect-blocker.addon_id`, `filter_expression`. Dotted names work: kinto-admin 6.8.0 reads nested fields (`handleNestedDisplayField()`).
  - Sort: `-last_modified` (the default). The newest change shows first.
  - Cache expires: `0` (the default). Firefox gets the data from the `changeset` endpoint, so this value does not change how fast Firefox gets updates. Change it only if the Remote Settings team asks.
- **JSON schema and UI schema:** see below.
- **Bundled dump in Firefox:** TODO, decision in SPONS-557. This is a Firefox change, not part of the request.

Consumers (for the description or a comment): Firefox Desktop from Firefox 164, module `browser/components/ads/RedirectAdSupport.sys.mjs`. Later: New Tab, mobile, and the ads-client Rust component. The record format is designed so that this later work needs no data migration.

## Record format

Each record has a `type`, and keeps its data in the property with the same name as the type:

```json
{ "id": "<type>-<name>", "type": "<type>", "<type>": { ... } }
```

The `quicksuggest-*` collections also put different kinds of records in one collection and tell them apart by `type`. But they keep the data in attachments (checked on production on 2026-12-15). Here the data is small, so it is inline, under the property with the same name as the type. The reasons:

- The top level is the same for all types. A new type adds one new property, so field names cannot collide between types.
- Generic client code can read the data of any record with `record[record.type]`.
- When a type is a list (for example, add-ons), each item is one record. Editors add or remove one item in one change, and each item can have its own `filter_expression`.

To add a new type later, add its name to the `type` enum, add its property to the schema, and add one `if`/`then` rule. Firefox versions that do not know the type ignore the record.

## Record types

### `redirect-blocker`

An add-on that blocks the redirects on the path to an ad's landing page. If one of these add-ons is active, Firefox sends `supports_redirect_ads=false` to Merino. One record for each add-on.

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | string | yes | `"redirect-blocker"` |
| `redirect-blocker.addon_id` | string | yes | The add-on ID, for example `uBlock0@raymondhill.net`. |

Client behavior:
- Records with other `type` values are ignored with no warning.
- `redirect-blocker` records with a missing `redirect-blocker` object, or a missing, empty, or non-string `addon_id`, are ignored with a warning.
- A collection with no `redirect-blocker` records means that no add-on blocks redirects. Firefox sends `true`.
- If Firefox cannot get the records (no local data, no dump, and the sync fails), it sends `false` and tries again later.

## JSON schema (YAML, as the form asks)

The Admin UI form library and the server validator both support `if`/`then` (see "JSON copies" below). Confirm it on the DEV Admin UI before you file the request. If the form shows a problem, remove the `allOf` block. Firefox checks the required fields in any case.

```yaml
type: object
required:
- id
- type
properties:
  id:
    type: string
    title: Record ID
    description: <type>-<name>, for example redirect-blocker-ublock-origin.
    pattern: ^[a-z0-9-]+$
  type:
    type: string
    title: Record type
    enum:
    - redirect-blocker
  redirect-blocker:
    type: object
    title: Redirect blocker
    description: An add-on that blocks the redirects on the path to an ad's landing page.
    required:
    - addon_id
    additionalProperties: false
    properties:
      addon_id:
        type: string
        title: Add-on ID
        description: For example uBlock0@raymondhill.net
        pattern: ^\{[0-9a-fA-F-]{36}\}$|^[a-zA-Z0-9._-]*@[a-zA-Z0-9._-]+$
  filter_expression:
    type: string
    title: Filter Expression
    description: "A JEXL to filter records. See\nhttps://remote-settings.readthedocs.io/en/latest/target-filters.html#how"
    pattern: ^[a-zA-Z0-9-_=!"'{} .<>|&()+*/[\]:,\\^%]*$
allOf:
- if:
    properties:
      type:
        const: redirect-blocker
  then:
    required:
    - redirect-blocker
```

## UI schema (YAML)

```yaml
ui:order:
- id
- type
- redirect-blocker
- filter_expression
```

## JSON copies, for the Admin UI

The Admin UI collection editor takes JSON. These are the same schemas as the YAML above.

Checked on 2026-12-15: the DEV Admin UI is kinto-admin 6.8.0, which uses react-jsonschema-form 6 (it resolves `if`/`then`). The server validates with `jsonschema` at Draft 7, which supports `if`/`then`. Sample records validated as expected with `jsonschema` 4.17 (Draft 7).

JSON schema:

```json
{
  "type": "object",
  "required": [
    "id",
    "type"
  ],
  "properties": {
    "id": {
      "type": "string",
      "title": "Record ID",
      "description": "<type>-<name>, for example redirect-blocker-ublock-origin.",
      "pattern": "^[a-z0-9-]+$"
    },
    "type": {
      "type": "string",
      "title": "Record type",
      "enum": [
        "redirect-blocker"
      ]
    },
    "redirect-blocker": {
      "type": "object",
      "title": "Redirect blocker",
      "description": "An add-on that blocks the redirects on the path to an ad's landing page.",
      "required": [
        "addon_id"
      ],
      "additionalProperties": false,
      "properties": {
        "addon_id": {
          "type": "string",
          "title": "Add-on ID",
          "description": "For example uBlock0@raymondhill.net",
          "pattern": "^\\{[0-9a-fA-F-]{36}\\}$|^[a-zA-Z0-9._-]*@[a-zA-Z0-9._-]+$"
        }
      }
    },
    "filter_expression": {
      "type": "string",
      "title": "Filter Expression",
      "description": "A JEXL to filter records. See\nhttps://remote-settings.readthedocs.io/en/latest/target-filters.html#how",
      "pattern": "^[a-zA-Z0-9-_=!\"'{} .<>|&()+*/[\\]:,\\\\^%]*$"
    }
  },
  "allOf": [
    {
      "if": {
        "properties": {
          "type": {
            "const": "redirect-blocker"
          }
        }
      },
      "then": {
        "required": [
          "redirect-blocker"
        ]
      }
    }
  ]
}
```

UI schema:

```json
{
  "ui:order": [
    "id",
    "type",
    "redirect-blocker",
    "filter_expression"
  ]
}
```

## First record (SPONS-556)

```json
{
  "id": "redirect-blocker-ublock-origin",
  "type": "redirect-blocker",
  "redirect-blocker": { "addon_id": "uBlock0@raymondhill.net" }
}
```
