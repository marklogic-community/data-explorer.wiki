# Frequently Asked Questions

- [I can't see pages logged in as admin](#I-cant-see-pages-logged-in-as-admin)
- [A database not appear in the wizard dropdown](#A-database-not-appear-in-the-wizard-dropdown)
- [Does this work with JSON and RDF? See Formats Supported.](#formats-supported)
- [Contributing](#contributing)
- [Troubleshooting](#troubleshooting)
- [Submitting Bugs or Issues](#bugs-and-issues)

## I can't see pages logged in as admin
You need a user with the role data-explorer-search-role to search, or data-explorer-wizard-role to create queries and views. An admin user typically does not have those roles. Note that these are enforced by explicit checks for sub-roles which are required, which is why admin does not work.

## A database not appear in the wizard dropdown
Only databases with Application Servers appear in the dropdown. This avoids having modules, triggers and other infrastructure databases clutter the wizard dropdown.

## Formats Supported
Currently, only XML is supported. JSON is in the works, and RDF is planned for at least link specification in future features.

## Contributing
Contact the system owner(s) via github to contribute (or email if you work with or know them)

##troubleshooting
Other troubleshooting information is on the main page in README.md

##bugs-and-issues
Enter tickets here on github!