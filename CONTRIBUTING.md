# Contributing

Contributions, bug reports, and improvements for newer n8n node versions are welcome.

Before opening a pull request with a new or modified workflow JSON:

1. Remove all credentials, personal IDs, API tokens, and `pinData` payloads containing private customer data.
2. Include a top-left overview Sticky Note (`100` to `300` words) with `### How it works` and `### Setup` headings.
3. Group workflows with 4 or more nodes using labeled section Sticky Notes.
4. Rename every node descriptively (avoid leaving default names like `HTTP Request1` or `Code2`).
5. Test importing the exported `.json` into a clean n8n editor canvas before committing.
