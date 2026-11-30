# 50 · Directory listings and badges

Goal: proactively submit to every maintained directory with an eligible, supported intake route, and keep the plugin's public listings accurate. Use [directories.md](reference/directories.md) for routes and [badges.md](reference/badges.md) for README badges.

## 1. Start with the published plugin

For a first listing, confirm the public repository has the topics from [10-github](10-github.md), the GitHub Release and (for npm distribution) the npm package are live, and the README install command works in a clean DSH profile ([30-release](30-release.md)). For a correction, start with the currently published version and the fields that changed.

Reuse the plugin's existing local tracker under `.research/` (default: `.research/listings.md`). Record the repository and package, the published version, one factual sentence in Chinese and English, the exact install command and profile, license, declared vs. tested compatibility, category, and relevant permissions and data flow. Keep outbound text to public project information.

## 2. Pick the intake route before submitting

Search by GitHub repo, package name, and monorepo package path in the live catalog and upstream Issue/PR history. Check the destination's eligibility and current rules. If it already has the entry, go to correction; if a request is open, use that thread. Submit once per underlying index, even if several sites or in-app markets display it.

Use the [directory reference](reference/directories.md) to prepare one launch submission batch. **Send eligible nominations after approval without waiting for automatic discovery.** Keep the topics in place so scanning can pick up the plugin as a fallback.

| Situation | Default action |
| --- | --- |
| **There is a fast path** | Include dsh.pub's form for an eligible unlisted root bundle and 1024Store's new-entry PR in the launch batch. |
| **There is a registration or nomination route** | Include all other eligible PRs, Issues and forms, even where the directory also scans. Plan lead time for reviewed catalogs. Some submissions join the same scan or publish in the same batch; do not promise faster publication. |
| **The site has no immediate intake path** | Rely on discovery. If the site only accepts reports after a specified number of missed scans, wait for that many successful published snapshots before filing one. |

For a manual route, look for comparable new entries or corrections that actually landed. For an automatic route, look for newly published data. A working homepage, bot acknowledgement, README rebuild, or author-closed Issue is not evidence of manual review. Record the evidence date, selected route, and follow-up decision separately:

- **Active:** a current route can resolve a specific missing listing or incorrect field.
- **Passive:** discovery is the only supported route, or a submitted request has no actionable next step. Recheck after the next relevant refresh, a maintainer reply, or a material plugin change; skip routine reminders.
- **Stopped:** the user opted out, the route is unusable, or sustained inactivity makes follow-up unproductive. Keep the history and resume only on new evidence and, for a user opt-out, their decision.

Awesome DSH Plugin and the market on `dshmarket.com` share an index. The hyphenated `dsh-market.com` is dsh-web Creative Workshop, with its own registry.

## 3. Submit once or correct the existing entry

1. **Choose the right operation.** A new entry, a correction, and a featured placement are distinct. For stale descriptions or commands, compare the live fields (both languages where available) with published npm metadata, GitHub About and READMEs. Refresh the source the directory actually reads; for curated fields, update the existing entry or pending PR, or use the official correction route. Include expected vs. actual values and public evidence. Leave ratings and test verdicts alone.
2. **Get approval for public actions.** Batch the site, link, route and proposed text or diff, including any follow-up comment or withdrawal. For a form, give the user the link and prepared copy; the user submits. For a PR, target the upstream repository and change only the plugin's own entry under the current contribution rules. Do not grant directories third-party GitHub OAuth.
3. Record the submission or correction URL/reference, submission date, status, and next check or trigger. Record merge/acceptance and first observed live publication separately. Use an existing thread for the same outstanding problem; where a directory requires a new correction ticket, link the earlier one rather than repeating the listing request.

## 4. Verify the live result and close out

- A merged PR, accepted Issue, or passing check is progress. Confirm the deployed entry or public feed contains the right repository, description, and install command before marking the corresponding item complete. If a site has more than one feed, verify the one its intended users see. For a bilingual correction, check each field separately.
- On an active route, if the documented review window or refresh passes without a result, propose one targeted follow-up in the existing thread. If there is no documented timing, record a proportionate next check. If there is no actionable signal after follow-up, switch to passive or stopped instead of repeatedly chasing.
- Move completed or stopped work out of the active queue. Keep its links and reason in the project's tracker; remove retired destinations from the template reference. Stopping follow-up leaves remote work as-is unless the user approves closing their own obsolete issue or withdrawing their submission. Before asking to delete a submission fork, confirm the PR is terminal and no other open PR or needed branch uses that fork. Retain forks supporting open PRs.
- Add badges only for confirmed live listings using [badges.md](reference/badges.md). Review a broken badge separately from a stopped follow-up; a still-valid listing does not need removal. Batch badge additions, fixes or removals for approval before changing both READMEs.

## Done when

- [ ] Every eligible unlisted destination with a supported intake route was included in the approval batch or has a recorded reason for omission. Each destination has a verified result or an explicit pending, passive, or stopped disposition.
- [ ] Approved submissions or corrections were made once through the current route; pending and stopped items are out of any duplicate submission plan.
- [ ] Any approved badge changes reflect confirmed live listings, and changes to directory rules are reflected in [directories.md](reference/directories.md).
