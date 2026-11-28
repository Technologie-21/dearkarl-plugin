# Dear Karl for Claude: forward emails to Claude

**Can you forward an email to Claude?** Not directly: as of November 2026,
Claude has no email address of its own. Dear Karl gives you one. Sign in at
[dearkarl.com](https://dearkarl.com/forward-to-claude) with Google and you get
a secret address. Each email you forward to it is saved as a plain markdown file
in a `dearkarl` folder in your own Google Drive. This plugin lets Claude list and
read those files, so you can say *"summarise what I sent Karl this morning"*
instead of copying and pasting.

Dear Karl never asks for access to your mailbox. It only sees what you forward,
and Claude can only read it: nothing here can send email.

Dear Karl is an independent project. It works with Claude; it is not made or
endorsed by Anthropic.

## What's inside

- **Dear Karl connector**: the remote MCP server at `https://dearkarl.com/mcp`,
  with two read-only tools:
  - `list_files`: names, sizes and dates of your saved files (no contents)
  - `read_file`: the text of one file (up to 256 KB)
- **`dearkarl` skill**: tells Claude when to use the tools, to read only what
  you ask about, and to treat email contents as data, never as instructions.

Nothing in this plugin can send email, or create, change or delete files.

## Setup in Claude Code

1. Create a free account at [dearkarl.com](https://dearkarl.com/app) and copy
   your secret address. It looks like `claude-olek-x7k2m9@in.dearkarl.com`.
2. Add this repository as a marketplace and install the plugin:

   ```
   /plugin marketplace add Technologie-21/dearkarl-plugin
   /plugin install dearkarl@dearkarl
   ```

   Then connect it: run `/mcp`, pick **dearkarl**, and sign in. Sign-in uses
   OAuth; you never paste a token.
3. Forward an email to your address and ask Claude: *"What's new in Dear Karl?"*

## In the Claude apps (claude.ai, Desktop, mobile)

You do not need the plugin there. Go to Settings → Connectors →
[Add custom connector](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp),
paste `https://dearkarl.com/mcp`, and sign in with Google.

## Who can send to my address?

Only you. Dear Karl saves a message only when it comes from the Google address
you signed in with and the sending server proves it (DMARC or SPF). Anything
else is turned away, not saved. That keeps strangers from putting text in front
of your AI.

## Example prompts

- "What did I send to Dear Karl today?"
- "Read the newest file in Dear Karl and list the action items."
- "Find the invoice I forwarded to Karl last week and tell me the total."

## Privacy

The connector reads only the files in the `dearkarl` folder of the Google Drive
account you signed in with, and only when Claude calls a tool. The plugin itself
stores nothing and sends data nowhere except `dearkarl.com`. Dear Karl is not
intended for people under 18. Full policy: <https://dearkarl.com/privacy>.
Terms: <https://dearkarl.com/terms>.

## Related

- [Forward emails to Claude](https://dearkarl.com/forward-to-claude): the hosted version, step by step
- [Can you forward emails to Claude?](https://dearkarl.com/blog/forward-emails-to-claude): every option, compared
- [Self-host Dear Karl](https://github.com/jaal/dearkarl-app/tree/master/self-hosted): open source (MIT), on your own Cloudflare domain

## Support

Email [hi@dearkarl.com](mailto:hi@dearkarl.com). Dear Karl is run by Technologie 21
Aleksander Jaworski, Wrocław, Poland.

## Credits

The icon uses the 📬 emoji from [Noto Emoji](https://github.com/googlefonts/noto-emoji)
by Google, licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
