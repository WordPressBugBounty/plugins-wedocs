## Changelog

**v2.6.4 (8 Dec, 2026)**
- **Security:** Visitors could read the title and content of draft, pending and private docs, and the sections and articles under them, through the docs REST route when its address was typed in different letter case. Those docs are now hidden there too.
- **Security:** Vendor docs showed up in the site-wide search, its RSS feed and doc tag archives, where visitors could read their full text. They are now left out of those.
- **Security:** A Contributor could add markup to a post that made the Need More Help modal run script when an admin previewed it. The modal now reads its settings only from the block's own data.

