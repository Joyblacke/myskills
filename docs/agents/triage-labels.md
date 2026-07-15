# Triage label vocabulary

The five canonical roles, each label string equal to its name. `triage` will create them on first use if they are missing in the repository.

## Labels

| Role | Label | Used when |
|------|-------|-----------|
| Needs triage | `needs-triage` | New issue, not yet looked at by a human. |
| Needs info | `needs-info` | Waiting on the reporter for clarification or repro. |
| Ready for agent | `ready-for-agent` | Scoped enough for an engineering agent to start work. |
| Ready for human | `ready-for-human` | Needs human judgment, design, or stakeholder input. |
| Won't fix | `wontfix` | Decided not to address; closing or parked. |

## Authoritative commands

```bash
gh issue list --repo Joyblacke/myskills --label needs-triage
gh issue edit <number> --repo Joyblacke/myskills --add-label "ready-for-agent" --remove-label "needs-triage"
```

Do not invent additional triage labels without editing this file. If you need a new role, add a row above and document the intent.
