---
id: decision-1
title: License Blank under GPL-3.0-or-later
date: '2026-12-15T16:22:06Z'
status: accepted
---
## Context

<!-- SECTION:CONTEXT:BEGIN -->
Blank exists because open-source apps with an infinite canvas are scarce. Once the repository is public, anyone can copy the code, so the licence decides whether published copies of Blank have to stay open. It has to be in place before that happens, because code without a licence gives other people no right to use it.
<!-- SECTION:CONTEXT:END -->

## Decision

<!-- SECTION:DECISION:BEGIN -->
Blank is licensed under the GNU General Public License, version 3 or any later version (SPDX: GPL-3.0-or-later). The full text is in `LICENSE`.
<!-- SECTION:DECISION:END -->

## Consequences

<!-- SECTION:CONSEQUENCES:BEGIN -->
- Anyone who distributes a changed version has to give its users the source under the same licence.
- Code under Apache-2.0, MIT or GPL-3.0 can be added to Blank. GPL-2.0-only code and closed-source SDKs can't.
- `LICENSE` only contains version 3. The "or any later version" wording and the copyright line have to appear in the README or the source files.
- The owner can change the licence while they are the only author. After that, every contributor has to agree.
- US copyright needs a human author, so code written entirely by AI may not be protected under this or any other licence. See https://www.copyright.gov/newsnet/2025/1060.html
<!-- SECTION:CONSEQUENCES:END -->

## Alternatives

<!-- SECTION:ALTERNATIVES:BEGIN -->
- Apache-2.0 is the licence of the main libraries Blank uses and the easiest to reuse, but it allows closed copies.
- AGPL-3.0, which Linwood Butterfly uses, adds duties for software that runs on a server. Blank has no server.
<!-- SECTION:ALTERNATIVES:END -->

