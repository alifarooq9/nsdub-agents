# Profiles and delegation

## Profiles

The person picked one when connecting; an agent that started a trial for them runs as Trial. `agent_settings_describe` says exactly what yours allows; this is the short version.

| Profile | What you may do |
| --- | --- |
| Read only | Look only. No changes and no requests for changes. |
| Default agent | Read freely. Every change asks the person first. It has no question form, buttons or custom views: ask the person in your own words. |
| Link manager | Creates and edits links, tags, folders and UTM templates without asking. Deletes, transfers and domain changes ask. Billing, partners and the partner program are refused. Asks the person questions, offers buttons and builds custom views without an approval step. Of the workspace it reads only which one it is in; workspace, member and API key changes are not its job: they are refused. |
| Analyst | Reads links, tags, folders, analytics, events and customers; asks the person questions and builds custom views of any panel without an approval step. It changes no data: do not try a change and never file a request for one. |
| Partner program manager | Reads the partner program freely; creates partner links, partner groups and campaign drafts; asks the person questions, offers buttons and builds custom views without an approval step. Partner decisions, money and sending emails ask. Of the workspace it reads only which one it is in; workspace, plan and workspace member changes are not its job: they are refused. |
| App assistant | Dub's own assistant's profile. Everyday changes run; sensitive ones still wait. |
| Trial | A short trial before the person has an account. Reads, and creating short links; nothing else. |

Whatever the profile, the changes listed under Approvals never run without the person: they wait for approval, or the profile refuses them.

A refusal is final. Tell the person what the profile allows and that they can connect again with another profile. To ask for a setting yourself, follow `references/agent-settings.md`: one request with everything you need. Never work around a refusal with another tool.

## Handing a task to Dub's own assistant

`delegateTask` appears only when the person allowed it for this connection.

- Use it for a whole job inside Dub that would take you many calls, such as setting up several links with tags in a folder.
- Do not use it for one read or one change, or for billing, members or settings.
- Its questions come back to you: ask the person, then pass their answers on. Its changes that need approval wait for the person like yours.
- Each task uses the person's daily allowance of Dub's assistant. Tell them what it did from its result only.
