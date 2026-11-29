# Nexus title catalogue

[Download the title catalogue](catalogue.json) for game names and the identities of individual base games, updates and DLC. The list currently covers part of the library. A title can have multiple update versions.

The current snapshot contains 26,082 distinct records across 24,779 title IDs. This includes 10,112 base-game versions, 7,980 update versions and 7,990 DLC versions.

Each entry contains the 16-digit hexadecimal `titleId`, the numeric content `version`, the `kind` (`base`, `update` or `dlc`), the display name of the game (`gameName`) and the display name of the entry (`name`). Keep title IDs as strings to preserve leading zeroes. Versions use the content metadata number, which can differ from the version shown in the HOME menu.

The identity comes from the package's content metadata. Names are display labels and can vary by region. Install and repair tools can use the exact combination of title ID, version and kind to identify an entry. The user's local package metadata determines the base-game relationship, required files and permissions. An absent catalogue entry means the title or version is unknown to this list.
