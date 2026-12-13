# AFL3-CIS-MF: Ciputra Information System Navigation Redesign

Team **MF** | Client system: Ciputra Education Digital Experience (CEdX) student portal, https://student.ciputra.ac.id/

A design prototype that fixes two navigation problems in the student portal: Credit Point is reachable from two different menus, and the **My Activity** menu holds 29 ungrouped items, 7 of which a regular student cannot open.

> **Scope note:** We are not part of the portal's development team and have no access to its API or source code. This repository holds the prototype views (design concept), not changes to the live system.

## Links

| Item | Link |
|---|---|
| PRD | [docs/PRD.md](docs/PRD.md) |
| Jira project (key `KP`) | [Jira board](ADD-JIRA-URL-HERE) |
| Figma design | [Figma](ADD-FIGMA-URL-HERE) |
| Evidence memo | [docs/EvidenceMemo.pdf](docs/EvidenceMemo.pdf) |

## Product context

**Problem.** Per the evidence memo (observed 6 Dec 2026):
- **E01:** My Activity has 29 options, some inaccessible.
- **E04:** The Credit Point page appears in both My Information and My Activity.
- **E05:** Inaccessible pages (for example My Final Project) show a long "Invalid Access" error.

**Who it is for.** Students, especially new students, who need to find things such as the KP (Credit Point) request form.

## What was built (v0.1 and v0.2)

| Version | What changed |
|---|---|
| v0.1 | Prototype of the Credit Point page. The Request Credit Point form is now a tab beside Mandatory Credit Point, and Credit Point exists only under My Information. |
| v0.2 | My Activity menu grouped into categories. The 7 inaccessible items sit at the bottom, color-coded with a lock icon. A pop-up appears when a student opens an inaccessible page. |

**Inaccessible items (for the sample student):** Student Organization, Oweek, My Final Project, My Internship, Graduate Profile, Judicium Registration, Student Assistant.

## Requirements and Jira traceability

| PRD requirement | Jira key | MoSCoW |
|---|---|---|
| Grouped Credit Point submenu | KP-3 | Must |
| Single Credit Point entry point | KP-5 | Must |
| Fast access to the KP request form (3 clicks or fewer) | KP-7 | Must |
| Grouped My Activity menu | KP-9 | Must |
| Hide or disable inaccessible items | KP-11 | Should |
| Menu follows the user's role | KP-13 | Should |
| Helpful message when access is denied (pop-up) | KP-15 | Could |

The updated user guide is a Won't have for this release.

## Getting started

> **Fill this section from the real project files.** The commands below are placeholders for a typical web prototype. Replace them with what actually works in this repository.

```bash
# 1. Clone
git clone https://github.com/Mifey05/AFL3-CIS-MF.git
cd AFL3-CIS-MF

# 2. Install (if the project uses Node)
npm install

# 3. Run
npm run dev
```

Open the URL printed in the terminal (usually http://localhost:5173 or http://localhost:3000).

If the prototype is static HTML, open `index.html` in a browser instead.

## Tests

```bash
npm run lint     # code style
npm test         # tests, if present
```

Manual check for the main acceptance criteria:
1. Open My Information, then Credit Point. The Request Credit Point tab is next to Mandatory Credit Point.
2. Open My Activity. There is no Credit Point item.
3. The menu shows grouped categories, and the 7 locked items are at the bottom with a lock icon.
4. Click a locked item. The pop-up appears.
5. The KP request form opens in 3 clicks or fewer from the main menu.

## Architecture note

- **Presentation only.** The prototype uses static or sample data. It does not call the real CEdX API.
- **Menu data.** My Activity items are defined as groups, each with a list of items and an `accessible` flag. A locked item is rendered in the "Not available for your account" section.
- **Components.** Menu group header, menu item, locked menu item, tab, and the inaccessible-page pop-up.

## Risks and limitations

- **Sample data only.** Which items are locked depends on the student's status. Real rules live in the portal's backend, so the prototype cannot confirm them.
- **Desktop only.** The design targets desktop users. A mobile version is out of scope.
- **Group names are proposals.** The units that own each feature have not yet approved them.
- **Old links.** Bookmarks and Favorites that point to My Activity > Credit Point may break if the route is removed. A redirect is not in this release.

## Out of scope

- Booking page item type showing null (E02)
- Google login option (E03)
- Dashboard search visibility (E06)
- Favorite menu onboarding (E07)
- Rewriting the user guide for every menu (E08)

## Contributing workflow

- `main` is protected. No direct pushes.
- Branch names start with the Jira key, for example `KP-9-group-my-activity`.
- Commit messages and PR titles start with the Jira key, for example `KP-9: group My Activity items`.
- Every PR links to one issue, uses the PR template, and needs one review and a passing CI run before merge.

## Team

| Name | Student ID | GitHub | Focus |
|---|---|---|---|
| Michael Vergo | 0806022410007 | [@Mifey05](https://github.com/Mifey05) | Credit Point page view |
| Fernandes Howard | 0806022410014 | [@Nandes012](https://github.com/Nandes012) | My Activity menu grouping |

## Release

| Tag | Jira version | Contents |
|---|---|---|
| v0.2 | v0.2 | Credit Point page, grouped My Activity menu, inaccessible-page pop-up |
