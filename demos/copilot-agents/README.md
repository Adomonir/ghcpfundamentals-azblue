# Copilot Agents Demo

Use the following 3 files to setup your Copilot Agents demo. 
Paste the ISSUE.md file into a new issue in that repository. 

## What this demo shows
- Assign an issue to Copilot to start an agent task
- Monitor progress in AgentHQ
- Re-steer mid-session with a new requirement
- Review the resulting PR like a teammate’s work

## Demo files
- `ISSUE.md` contains the exact issue text to copy/paste into GitHub
- `STEER.md` contains the mid-session requirement change to paste while the agent is working

## Quick demo steps
1. Create a new GitHub Issue by copying the Title and Body from `ISSUE.md`
2. Assign the issue to Copilot to start the agent task
3. Open AgentHQ to monitor progress
4. Paste `STEER.md` into the agent session to re-steer the work
5. Review the PR diff for clarity, completeness, and constraints.
6. Verify the PR edited the README.md file by adding priority levels plus the steered examples. 

---

## Ticket Triage Policy (Current)

Use Severity to describe impact and Priority to decide how urgently to act.

### Severity levels
- Low means minor annoyance with an easy workaround
- Medium means a meaningful user impact but workarounds exist
- High means blocks key workflows or causes data loss

### Priority levels
| Priority | Meaning | When to act |
| --- | --- | --- |
| P0 — Critical | Emergency: widespread outage or ongoing data loss with no safe workaround | Respond immediately; escalate to the on-call engineer |
| P1 — High | Key workflow blocked or data loss reported, without a P0 emergency | Address next, ahead of planned work |
| P2 — Normal | Meaningful user impact with a workaround | Schedule in the normal planning cycle |
| P3 — Low | Minor annoyance with an easy workaround | Backlog; address as capacity allows |

### Severity to default Priority
| Severity | Default Priority |
| --- | --- |
| High | P1 |
| Medium | P2 |
| Low | P3 |

Escalate to P0 when the emergency criteria above apply. Record the reason for any priority override.

### How to triage in 60 seconds
- [ ] Confirm the impact, affected users, and any workaround.
- [ ] Set Severity using the definitions above.
- [ ] Set the default Priority from the mapping; check for P0 and explain any override.
- [ ] Assign an owner and record the next action; escalate P0 immediately.

### Current rules
- Review incoming tickets daily; do not wait for daily triage for P0 emergencies.
- Work in priority order: P0 first, then P1, P2, and P3.
