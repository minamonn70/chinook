# Chinook Music Store SQL Analysis

This project contains SQL analysis of the Chinook sample music-store database. The Chinook database models a digital music store, including artists, albums, tracks, customers, invoices, sales lines, playlists, genres, and media types.

The project does not require application dependencies or a server. It can be explored with SQLite directly.

## Project Files

- `chinook.db` - SQLite database containing the Chinook dataset.
- `exploratory-queries.sql` - Draft and exploratory SQL, including additional candidate analyses.
- `Final/final-queries.sql` - The four finalized SQL queries submitted for the project.
- `Final/report.pdf` - Written report describing the analysis and results.
- `sql-project-submission-template-1.pptx` - Project presentation template.
- `screen-shot-2017-06-29-at-10.51.15-pm.png` - Supporting project screenshot.

## Database Overview

The database contains 11 tables. The main tables used by the final queries are:

| Table | Purpose |
| --- | --- |
| `Album` | Albums and their associated artists |
| `Track` | Individual tracks and their metadata |
| `MediaType` | Audio format for a track |
| `Playlist` | Named playlists |
| `PlaylistTrack` | Tracks included in each playlist |
| `Genre` | Music genre classifications |
| `InvoiceLine` | Tracks sold on each invoice |

## Prerequisites

Install one SQLite client:

- **Recommended:** [DB Browser for SQLite](https://sqlitebrowser.org/)
- **Command line:** [SQLite command-line shell](https://sqlite.org/download.html)
- **VS Code:** the SQLite or SQLTools extension, if you prefer to run SQL inside the editor

No database setup or migration is required because `chinook.db` is already included.

## Run with SQLite CLI

From the project directory in PowerShell:

```powershell
sqlite3.exe chinook.db
```

Then enable readable column output and execute the final query file:

```sql
.headers on
.mode column
.read Final/final-queries.sql
.quit
```

To run an individual query file, open `exploratory-queries.sql` or `Final/final-queries.sql`, copy a query, and execute it in your SQLite client.

## Run with DB Browser for SQLite

1. Open **DB Browser for SQLite**.
2. Choose **Open Database**.
3. Select `chinook.db`.
4. Open the **Execute SQL** tab.
5. Load `Final/final-queries.sql` or paste a query.
6. Select **Execute** to view the result.

## Final Queries

The finalized analysis answers four questions:

1. Which 10 albums contain the greatest number of tracks?
2. Which media types generate the most unit sales?
3. Which playlists have the greatest total duration in minutes?
4. How many tracks belong to each genre?

## Recommended Workflow

Use `exploratory-queries.sql` for draft analysis and experiment with joins or aggregates there. Keep the finished, presentation-ready questions in `Final/final-queries.sql`.
