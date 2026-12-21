# Zoye for Claude

Work with your Zoye business data from Claude: contacts, leads, deals, tasks, meetings, notes and invoices. This plugin connects Claude to Zoye's own MCP server and adds skills that teach Claude the everyday Zoye flows.

It works in Claude (web, desktop and mobile), Cowork and Claude Code.

## What you get

- **Zoye connector** (`zoye-data`): Zoye's remote MCP server at `https://api.zoye.io/mcp`. You sign in on Zoye's consent screen and choose which workspaces Claude may use.
- **Skills:**
  - `working-with-zoye`: read the schema first, stay in the approved workspaces, and never make a change without your approval.
  - `daily-briefing`: today's meetings, due tasks, deals that need a move, and new leads.
  - `pipeline-review`: totals per stage, stuck deals, and proposed next steps.
  - `meeting-to-records`: meeting notes or a transcript into contacts, a deal, tasks and a linked note.
  - `follow-up`: a follow-up message drafted from the real history, sent from Zoye after you approve it.

## Setup

1. Install the plugin.
2. When Claude first uses a Zoye tool, sign in to Zoye and approve the workspaces to share.
3. Ask, for example: "What is on my plate today in Zoye?" or "Log this call in Zoye" with your notes.

You need a Zoye account on the Scale plan or above. Create one at https://www.zoye.io.

## Notices

### Another AI model writes some answers

The `zoye_ask` tool ("Ask Zoye") passes your request to Zoye's own AI assistant. That assistant is a different AI model from Claude: it writes the answer, and Claude hands it to you. It is run by Zoye (ManyTours Kft., Hungary) on the Microsoft Azure OpenAI Service (GPT model family), inside Zoye's own Azure account. The meeting summaries, decisions and action items that Claude reads from Zoye are written by the same Zoye AI.

### Meetings are recorded only by a visible notetaker, so people are told

Meeting notes and transcripts in Zoye come from Zoye's meeting notetaker. It records a Zoom, Google Meet or Microsoft Teams meeting only when a Zoye user sends it there, or has turned on automatic joining for their own calendar meetings (off by default).

The other people in the meeting are told by the notetaker itself: it joins as a participant named "Zoye AI Notetaker", in the participant list for as long as it records. The host can decline to admit it or remove it at any time. It never joins hidden or under another name. The Zoye user who brings the notetaker must also tell the participants and get their consent where the law asks for it.

Through this plugin Claude reads the notes and transcripts already stored in your Zoye account. If you ask Claude to send the notetaker to a meeting, Zoye first returns a preview of the request, and the notetaker joins in the same visible way.

## Data and safety

- The plugin contains no code: only skills (text) and the address of Zoye's connector. It runs no hooks, no local server and no scripts.
- Data moves only between Claude and Zoye's API at `api.zoye.io`, over HTTPS, under the sign-in you approved. Zoye's privacy policy: https://www.zoye.io/privacy
- Anything that deletes, sends, spends or changes access first returns a preview and changes nothing. It runs only when Claude repeats the request with that preview's one-time code. Your Claude permission settings decide when Claude asks you first.
- You can revoke Claude's access at any time in Zoye.

## Support

hello@zoye.io · Documentation: https://www.zoye.io/docs/sync-users/claude · Terms: https://www.zoye.io/terms

## License

MIT, see [LICENSE](LICENSE).
