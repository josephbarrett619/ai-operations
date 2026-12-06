# ai-operations

How Joe Barrett runs a multi-agent AI team: the roles, the written skills the agents follow, and case studies of real projects. This repository is a static GitHub Pages site (plain HTML and CSS, no build step).

Joe is an infrastructure and systems engineer in San Diego, CA (Linux, VMware, OpenShift, production support) and is open to remote U.S. roles.

## What is here

| Path | Contents |
| --- | --- |
| `index.html` | The site: featured MicroVote project (early alpha), about, how the team works, roles, skills, case studies, projects with status badges, retired projects, a note on Claude, and links to the repositories |
| `css/style.css` | Styling |
| `skills/` | Sanitized copies of the team's skills, as Markdown and as rendered HTML |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Skills included

- `team-work-routing`: how a job moves through the team with at most two handoffs
- `calendar-intake-handoff`: the daily one-line-per-item format for requests on the owner's time
- `campaign-playbook`: a nonpartisan guide to running a small campaign with an AI staff
- `go-live-stream-producer` and `start-the-stream-up`: running an OBS and Restream live show
- `stream-to-shorts`: turning a finished stream into ranked vertical clips
- `casting-board`: maintaining one shared character roster with approval rules

The skills are sanitized. Names, local paths, accounts, identifiers and any private details were removed or replaced with generic wording before publishing. They are examples of the format, not a complete operating manual.

## Related repositories

Infrastructure lab projects, built as demonstrations and not tied to any employer:
`dc-env-monitor`, `incident-response-kit`, `vmware-openshift-migration`, `infra-troubleshoot-toolkit`, `microvote` (early alpha, in progress), and the profile README repository.

The links in `index.html` use the GitHub username `josephbarrett619`. If the account name differs, search and replace it in `index.html`.

## Preview locally

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Notes

- Personal projects, not affiliated with any employer.
- No credentials, personal data or production data appear in this repository.
- The site text was drafted with AI assistance and reviewed by Joe Barrett.
