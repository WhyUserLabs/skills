# WhyUser skills

Skills that let an AI assistant work with [WhyUser](https://whyuser.com).

| Skill | What it does |
|---|---|
| `whyuser` | The way into WhyUser for any request. It runs a simulation of any kind (a page's buying committee, or a few personas reading on their own, from a committee or from buyers on no committee), re-runs one on the page as it is now so the result says what changed, reads results, creates personas on a committee or on none, builds or changes a buying committee, and runs a WhyUser workflow end to end, such as **Revise Email Sequence** (rewrite an outbound sequence from what a simulated buying committee made of each email, merge fields kept, then save it for WhyUser to audit; from job titles and the emails, it builds the committee and runs the email simulation first, each priced and started only on your yes), **Find Common Patterns** (what keeps working and breaking across a set of runs), **Compare Before and After** (a page's new read against its earlier one: what improved, what regressed and the fixes left, in a report your team marks agree or disagree) **Write Persona Messaging** (what one buyer must hear, see proved and not hear, with a draft for email, LinkedIn, voicemail or a call script) **Audit Buyer Questions** (each product's rivals, the page of your site that answers each open question, why each Partly is only partly answered, and which rivals' own sites answer each, beyond WhyUser's own check: it proposes the fixes, makes the ones you tick in WhyUser and saves the log for WhyUser to audit; questions you add from a report or notes, with who answers each when the source says, skip the search and are audited the same way) or **Audit Buyer Context** (your company profile, market research, competitor reviews or trends checked against their own quotes and sources, one at a time: it proposes edits and removals, makes the ones you tick, kept through every refresh and undoable, and saves the log for WhyUser to audit), **Buyer Question Gaps Report** (every buyer question your pages miss, checked on one competitor's own site, each answer recorded in WhyUser: a PDF and Markdown with every answer linked) or **Competitor Intel Report** (where one competitor wins, loses, when buyers bring it up and the claims about you to correct, each point linked to its public source and WhyUser id: a PDF and Markdown). With a key that can run, it also edits any field of your company profile or buyer questions on request; each edit is locked so a refresh keeps it, and buyer question edits can be undone. |

The steps of each workflow come from WhyUser's server when the workflow runs, so the skill itself rarely changes. This repository holds no keys and no customer data.

## 1. Install

The skill tells the assistant which path a request takes: a workflow, or the WhyUser tools directly. The WhyUser connection (the MCP server and your key) is what gives it your data and the workflow's steps. **Every assistant needs the connection; without it the skill does nothing.** Claude also uses the skill.

Create a key in WhyUser under **Settings → AI assistant access → New key**: one key per client. It starts with `wu-mcp-` and is shown once.

**Claude Code** (one plugin does both)

```
/plugin marketplace add WhyUserLabs/skills
/plugin install whyuser@whyuser
```

Claude Code asks for your WhyUser MCP key and keeps it in your system's secure storage. To enter it again later, for example after you replace the key, run `/plugin configure whyuser@whyuser`. The plugin connects to `https://mcp.whyuser.com/mcp`. If you already added WhyUser with `claude mcp add`, remove that entry (`claude mcp remove whyuser`) so the tools are not listed twice.

**Claude desktop app** (two steps)

1. Connect WhyUser. On the new key in WhyUser, open **Show client configuration**, copy **Claude Desktop** into `claude_desktop_config.json`, and restart Claude. It connects through the `mcp-remote` bridge, which needs Node. Skip this step if WhyUser is already a connector on your Claude account (below): connectors work in the desktop app too.
2. Add the skill. Download [`dist/whyuser.zip`](dist/whyuser.zip). In Claude, open **Customize → Skills**, click **+**, then **Create skill → Upload a skill**, and choose the zip. Code execution must be on. This zip is a skill, not a plugin: uploading it where Claude asks for a plugin fails with a missing manifest. To upload a plugin (the skill plus the WhyUser server and the key prompt), use [`dist/whyuser-plugin.zip`](dist/whyuser-plugin.zip).

**Claude on the web (and the desktop app, through your account)**

Add WhyUser as a custom connector with the server URL `https://mcp.whyuser.com/mcp`, **Authentication: No sign-in**, and the request header `authorization` set to `Bearer wu-mcp-…`. On Free, Pro and Max you add it yourself under **Customize → Connectors**, with your own key. On Team and Enterprise an owner adds it under **Organization settings → Connectors**, and everyone shares that one key and its access level, so a read-only key is the safe choice. Claude's request headers are a beta that not every account has yet: without them, use the desktop app's config file or Claude Code. Then add the skill as in step 2 above, or an owner adds it for everyone under **Organization settings → Plugins & skills**.

**Cursor, Codex, VS Code, Zed and other MCP clients**

Connect with the configuration WhyUser's Settings shows for your client. No skill is needed: ask for the workflow by name and the assistant reads its steps from WhyUser.

## 2. Use it

> Revise https://example.com/pricing with WhyUser and get it ready for sign-off.

The assistant asks one question (which run to work from, a re-run of it on the page as it is now, or a new one, each with its price), writes the revised content, and saves it. WhyUser audits the result and returns a link to the run.

> Write persona messaging for the SRE landing on https://example.com, email only, with WhyUser.

WhyUser finds the persona that title means and says why. The assistant asks which of that persona's reads of the page to work from (or a new one, with its price), writes the brief and the email, and saves it. WhyUser checks that every line rests on evidence and every claim on proof.

> Here are our buyers' titles and our five-email sequence. Test it and rewrite it with WhyUser.

The assistant finds or builds the committee for those titles and runs the email simulation, each with its price and only on your yes, then rewrites the sequence and saves it for WhyUser to audit. Testing the rewrite is offered as the next step, never run on its own.

> Compare the new reads of our pricing and demo pages with the earlier ones with WhyUser.

WhyUser pairs each page's new read with its earlier one and says how alike the two reads are. The assistant confirms the pairs in one question (a re-run or extra read is priced first), writes the report from what WhyUser counted, and saves it for WhyUser to audit. Your team then marks each finding and fix agree or disagree on the comparison's page in WhyUser.

> Write content from our buyer questions with WhyUser.

WhyUser lists your buyer questions by topic, each marked FAQ or content with a suggested type. The assistant asks one question (which to answer, as what, at what length), writes in your voice guide (or writes one from your site when you have none, which WhyUser keeps), and saves it. WhyUser checks that every question picked is answered and every claim rests on your own site.

> Review our buyer questions with WhyUser: fix the rivals, add the missing page links and check the use cases.

WhyUser gives your products and use cases with their rivals and pages, and the questions not answered, about a rival you no longer track or filed under no use case. The assistant reads your site for the pages that answer them, asks one question (a table of proposed fixes to tick), makes the ticked ones in WhyUser, and saves the log. WhyUser checks every change is in place and every answer page is on your own site. Editing needs a key that can run.

> Set the docs link in our WhyUser profile to https://example.com/docs.

A single change is made directly, as your edit: WhyUser keeps it through every refresh.

## What is in this repository

```
.claude-plugin/marketplace.json                      the marketplace Claude Code adds
plugins/whyuser/.claude-plugin/plugin.json           the plugin: the WhyUser server and the key prompt
plugins/whyuser/skills/whyuser/SKILL.md              the skill
dist/whyuser.zip                                     the skill alone, for Upload a skill (no server, no key)
dist/whyuser-plugin.zip                              the plugin, for a plugin upload: .claude-plugin/plugin.json and skills/ at its root
```

## Changing the plugin

1. Edit `plugins/whyuser/skills/whyuser/SKILL.md`. Its `description` must stay at most 1024 characters, or Claude refuses the upload. Check it:

   ```
   awk '/^description:/{sub(/^description: */,""); print length($0)}' plugins/whyuser/skills/whyuser/SKILL.md
   ```
2. Rebuild both zips from the repository root, without .DS_Store files:

   ```
   rm -f dist/whyuser.zip dist/whyuser-plugin.zip
   (cd plugins/whyuser/skills && zip -r -X ../../../dist/whyuser.zip whyuser -x '*.DS_Store')
   (cd plugins/whyuser && zip -r -X ../../dist/whyuser-plugin.zip .claude-plugin skills -x '*.DS_Store')
   ```

3. Raise `version` in `plugins/whyuser/.claude-plugin/plugin.json`. Claude Code users stay on the version they installed until it changes.

   The server address (`mcpServers`) and the key prompt (`userConfig`) are in the same file. When only those change, rebuild just `dist/whyuser-plugin.zip`: `dist/whyuser.zip` holds the skill alone.

4. Check it with `claude plugin validate .`

## License

[Apache License 2.0](LICENSE). The WhyUser name and logo are not covered by this license.
