# Proofs of Concept

I keep my Python proofs of concept from Hack The Box here, along with a short explanation of each bug.

## Hack The Box

| Machine | What went wrong | CVE | File |
| --- | --- | --- | --- |
| Era | The file download feature handled user input unsafely, allowing remote code execution through PHP. | None verified | [`era_rce.py`](HTB/era_rce.py) |
| Gavel | The application mixed user input into a SQL query. A separate flaw let it interpret user input as PHP code. | None verified | [`gavel.py`](HTB/gavel.py) |

Neither script cites a CVE. The bug descriptions refer to the lab applications.

Use these scripts only in labs you own or have explicit permission to test.
