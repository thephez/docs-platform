# Dash Platform docs style guide

This guide supplements the [Google developer documentation style guide](https://developers.google.com/style). It covers only the decisions specific to the Dash Platform docs. When a question comes up:

1. Follow this guide.
2. If this guide doesn't cover it, follow the Google guide.
3. If neither covers it, match the existing conventions of the section you're editing.

Existing pages don't all follow this guide yet. Apply it to the text you add or change, and leave the rest of the page as it is.

The guide applies to the Markdown content under `docs/`. Build steps, page registration, and the release process are in [CLAUDE.md](CLAUDE.md) and [RELEASE.md](RELEASE.md).

## Dash terms and voice

This section is written so other Dash documentation repositories can adopt it, keeping the word-list rows that apply to them.

### Voice

Follow Google's guidance on [voice and tone](https://developers.google.com/style/tone). Rules for the voice of each section are under [Section roles](#section-roles).

### Word list

The word list governs ordinary prose. Capitalize a term normally when it starts a sentence or heading. Lowercase terms stay lowercase elsewhere in sentence-case headings. Code identifiers and official names keep their exact form. A first mention means the first one after the page title; the title doesn't count.

| Use | Don't use | Notes |
| --- | --- | --- |
| Dash Platform, then Platform | Dash platform, the platform (for the product) | Write "Dash Platform" at the first mention in a page and "Platform" after that. Lowercase "platform" only for the generic word. |
| Platform address, Platform addresses | platform address, Platform Address | The address type defined in DIP-17 and DIP-18. The full form is "Dash Platform address". |
| Dash Platform Name Service (DPNS) | Dash Platform Naming Service | Spell it out at the first mention in a page. |
| Evo SDK | Dash SDK, JS SDK | The name of the JavaScript SDK. At the first mention in a page, write "Evo SDK for JavaScript" unless the context already shows the language, such as Node.js steps or JavaScript code. Format the package name, `@dashevo/evo-sdk`, as code where the package itself is meant, such as install steps. |
| Dash Core | Dash core | |
| DashPay | Dashpay | |
| DAPI, GroveDB, Tenderdash, gRPC, JSON-RPC | | |
| top up (verb), top-up (noun or adjective) | topup | Code identifiers such as `topUpAmount` stay as they are. |
| on-chain, off-chain | onchain, on chain | |
| ID | id | Use `id` only where it's a field or code identifier. |
| identity, data contract, document, masternode, credits | Identity, Data Contract (mid-sentence) | Common nouns, lowercase in prose. Code identifiers such as `DataContract` keep their form. |
| testnet, mainnet, devnet, regtest | Testnet, Mainnet (mid-sentence) | |
| dashmate | Dashmate (mid-sentence) | The node setup tool. |

## Platform docs conventions

### Section roles

- **Tutorials** address the reader as "you" and write steps as commands. Don't narrate with "we". Code walkthroughs commonly use `## Prerequisites`, `## Code`, and `## What's happening`.
- **Explanations** stay conceptual and describe how Platform works now. Don't use release or protocol version labels. Put edge cases, exact rules, and tie-breaks in reference or protocol-ref. When a feature is removed, stop mentioning it rather than noting its absence.
- **Reference and protocol-ref** carry exact behavior, version history, and error details. They describe the system in the present tense rather than addressing the reader. The exception is a numbered procedure, such as the steps for signing a state transition, which may use imperative steps. For DAPI endpoint pages, see [DAPI endpoint reference](#dapi-endpoint-reference).

### Version annotations

- Use `:::{versionadded}` and `:::{versionchanged}` only in reference and protocol-ref. The argument is a bare version number, such as `5.1.0`.
- When notes are stacked together, put them in chronological order, oldest first. A note placed next to the content it describes stays there, even if a newer note appears above it elsewhere in the section.
- Inline labels in tables and lists use `**Added in X.Y.Z.**` or `**Updated in X.Y.Z.**`. The exception is the DAPI endpoint overview page; see [DAPI endpoint reference](#dapi-endpoint-reference). Place the label where it doesn't get in the way of the content. Usually that's at the end of the table cell, list item, or `<br>`-separated value, after the content; if the content ends in text, end it with a period first. Put the label first when it describes the field the way a qualifier such as "(Optional)" does, and keep it next to that qualifier. Don't start several consecutive items with the same label.
- Don't put version labels, such as "Since Platform v5.0", in explanations.

### DAPI endpoint reference

- When documenting a new endpoint, follow the structure of a comparable entry on the same page, and apply this guide's formatting rules.
- On the overview page (`docs/reference/dapi-endpoints.md`), start the description in an endpoint's row with `**Added in Dash Platform vX.Y.Z**` for a new endpoint or `**Updated in Dash Platform vX.Y.Z**` for a changed one, followed by `<br>` and the description. Use bold for the current major release and italics, such as `*Added in Dash Platform v1.0.0*`, for older major releases. [RELEASE.md](RELEASE.md) covers updating these at each release.
- For a whole new endpoint group, put a `:::{versionadded} X.Y.Z` admonition above the group's table on the overview page, as the Security Groups, Tokens, Address System, and Shielded Transactions sections do.
- Each endpoint detail page has a `## Deprecated endpoints` section just before `## Code reference`. It lists the endpoints deprecated or removed in the current release, each with an `attention` admonition that names the release and any replacement. When there are none, write: "There are no recently deprecated endpoints. For older endpoints, see the [previous version of this documentation](<previous-version link>)."

### Headings

Use sentence case for headings at every level. A heading that is a code identifier, such as an endpoint name like `getVotePollsByEndDate`, keeps its exact form.

Each page has exactly one H1, its title. Don't use bold text as a heading, such as `**Example request and response**` on a line of its own. Use a heading at the right level.

Heading anchors are generated from the heading text, for example `## What's happening` becomes `#whats-happening`. Changing only the case of a heading keeps its anchor. Any other edit can change it, so check for links to the old anchor.

### Markdown and MyST

- Put each paragraph on one line. Don't hard-wrap.
- Use colon-fenced directives, such as `:::{note}`, for callouts. Don't fake a callout with bold text such as `**Note:**`. Choose the type by purpose:
  - `note`: supplementary information
  - `tip`: optional advice
  - `seealso`: related documentation
  - `attention`: requirements, limitations, and steps the reader must not miss, including deprecations
  - `warning`: actions or conditions with harmful consequences
- Give every literal code block the language of its content, such as `json`, `ini`, or `rust`, or `text` for output, formulas, and plain-text diagrams. Where two names mean the same language, use `shell` (not `bash`) and `javascript` (not `js`). To show a title on a code block, use `{code-block}` with `:caption:`. Words after the language, such as ` ```ini dash-testnet.conf `, are allowed as a note to editors, but they don't render.
- For gRPCurl examples in the DAPI reference, label the tabs `gRPCurl` and `Response (gRPCurl)`.
- Tutorial code blocks synced from the platform-tutorials repository are matched by their `:caption:`, `:sync:` option, or tab title. Don't change those without also updating [scripts/tutorial-sync/tutorial-code-map.yml](scripts/tutorial-sync/tutorial-code-map.yml).
- Format field, property, method, and enum names, file names, and commands as code.
- Write emphasis with asterisks (`**bold**`, `*italic*`), not underscores.
- Format lead-in labels as `**Term**: text`, with the colon outside the bold.
- End a list item with a period only when the item is a complete sentence. Where you can, make all items in a list complete sentences or all fragments.
- Write tables with single spaces around the pipes and no column padding (`| --- | --- |`). An edit to a padded table forces every row to be re-padded, which makes noisy diffs and extra work for every editor, human or AI. Without padding, an edit touches only the rows that changed. Separate multiple values in one cell with `<br>`.
- A table body row whose cells contain only dashes, such as `| ---- | ---- |`, is an intentional divider between groups of rows in one table. Keep it.
- Give every image alt text.
- Use straight quotes and apostrophes (`'` and `"`), not curly ones (`’`, `“`, `”`). Don't use invisible characters, such as non-breaking or zero-width spaces.

### Links and labels

- Link to other pages in these docs with relative `.md` links, and to headings with `#anchor` links. Use `{ref}` with a label only when the target is a label rather than a heading, or when the link is inside reStructuredText, such as an `eval-rst` block or a grid card.
- Don't link to other pages in these docs with absolute `docs.dash.org` URLs. They send readers of every docs version to one version, and Sphinx can't check them. The exceptions are links to a previous version of these docs and links to other Dash documentation, such as the User and Core docs.
- Point GitHub links to specific code or behavior, such as a file or line in the platform repository, at a release tag, not `master`, and keep the `[value](url#Lnn)` markup. To check line anchors, follow the "Editing Guidelines" in [CLAUDE.md](CLAUDE.md). Links to a DIP, or to a repository, directory, or README as a whole, may point at `master`. Link to an older tag only when the text deliberately describes past behavior.
- Define page labels in an `eval-rst` block at the top of the page as `.. _section-slug:`, for example `.. _explanations-identity:`. The leading underscore is required. Without it, the line is an RST comment and defines no label.

### Details that go stale

- Avoid incidental counts, such as "six endpoints are described below", unless the number matters. They become wrong when the list changes.
- [errors.md](docs/protocol-ref/errors.md) is the catalog of consensus errors. Numeric error codes may appear in protocol-ref prose, but not in explanations or tutorials.

## Changing this guide

Propose changes to this guide by pull request.
