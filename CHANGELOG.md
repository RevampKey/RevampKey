# Changelog

All notable changes to RevampKey will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.7.6] - 2026-11-30

### Added
- Teams have a dedicated screen in the sidebar, with a Work board for updates and archived team chats kept in Settings.
- Team gallery templates show the tools they will use before you hire them.
- Shared memory carries useful facts between conversations, learns helpful habits, and shows when a memory is saved.
- Teams can wake on a schedule, run scripts that use tools, and pause for approval.
- Team screens can select, cut, copy, paste, print and download their contents; teams can also save web images directly to their rows.

### Changed
- Independent team steps can run at the same time, so work finishes sooner.
- Large team instructions stay available within a fixed context limit; when content is cut, the team is told how to read the rest.
- Team updates appear as clear activity lines that open the Work board.
- The title bar and More menu are easier to scan, and clicking a popup button keeps agent mode selected.

### Fixed
- Memory learning and summaries recover when a model has no usable answer, and Gemini conversations continue correctly after an assistant response.
- Empty model replies are retried briefly before they are reported as failures.
- Team scripts handle tool calls, waits and approvals more consistently, and no longer lose rows or stop inaccurately.
- The chat draft and caret stay with the right conversation, and browser tabs recover when a connection drops.
- Logs keep authentication secrets and user content private.

## [3.7.5] - 2026-11-30

### Added
- Teams have their own row and screen in the sidebar, with archived team chats kept in Settings.
- Team updates open the Work board, where you can see what each team is doing.
- Team gallery templates show the tools they will use before you hire them.
- Memory can be shared across conversations, learns useful habits as you work, and shows when it is saved.
- Teams can wake at a set UTC time, run scripts that call tools, and pause a script for your approval.
- Save web images directly into team rows to show them on a team's screen.

### Changed
- Team screens can print and download their contents.
- Command activity lines explain what a command is for, fold background work into the timeline, and keep long commands and output contained.
- Team chats no longer appear as unfinished app setup.
- Independent team steps run at the same time, so work finishes sooner.

### Fixed
- Popup buttons keep agent mode selected, and the chat caret returns correctly when focus moves more than once.
- Drafts stay with their own conversation, and long-running commands stop showing as actively running after moving to the background.
- A dead browser tab is rebuilt instead of failing every new tab.
- Sensitive values and user content are scrubbed from logs.
- Scripts save their inputs and results reliably, stop honestly, and handle tool calls, waits and approvals more consistently.
- The runtime handles content-filter refusals and no longer ends a turn while a team job is open.

## [3.7.4] - 2026-11-30

### Added
- Teams have their own row and screen in the sidebar, with archived team chats kept in Settings.
- Team updates open the Work board, where you can see what each team is doing.
- Team gallery templates show the tools they will use before you hire them.
- Memory can be shared across conversations, learns useful habits as you work, and shows when it is saved.
- Teams can wake at a set UTC time, run scripts that call tools, and pause a script for your approval.
- Save web images directly into team rows to show them on a team's screen.

### Changed
- Team screens can print and download their contents.
- Command activity lines explain what a command is for, fold background work into the timeline, and keep long commands and output contained.
- Team chats no longer appear as unfinished app setup.
- Independent team steps run at the same time, so work finishes sooner.

### Fixed
- Popup buttons keep agent mode selected, and the chat caret returns correctly when focus moves more than once.
- Drafts stay with their own conversation, and long-running commands stop showing as actively running after moving to the background.
- A dead browser tab is rebuilt instead of failing every new tab.
- Sensitive values and user content are scrubbed from logs.
- Scripts save their inputs and results reliably, stop honestly, and handle tool calls, waits and approvals more consistently.
- The runtime handles content-filter refusals and no longer ends a turn while a team job is open.

## [3.7.3] - 2026-11-22

### Changed
- Teams pace Google, Bing and DuckDuckGo searches to at most 10 page loads every 15 minutes, then rest the site and pick the work up again by themselves, instead of running into a human check.
- The agent can keep working through longer tasks before it stops to check in.

### Fixed
- Teams' browser scripts now get proven and saved reliably, and a failing script test shows the page it ended on, so it is fixed from the real page.
- Browser scripts wait for page parts that are present but hidden, such as the first heading on Google results.
- Links that go through a redirect are opened as given.
- Long web pages are read on the live page instead of being copied into the chat, so long browsing tasks no longer stall.
- A site works again as soon as you finish its human check.
- Searches and other rows a team found are no longer lost when the team hands them over as follow-up work.
- Closing a browser tab the agent opened no longer leaves a blank tab behind.
- Page reads the agent runs in the browser now return the page's data instead of their own code.

## [3.7.2] - 2026-11-21

### Fixed
- Long team chats keep what the run is for when they are summarized, so teams no longer drift off your goal.
- A message you type to a team is done and reported, then the team waits; the rest of its queue runs only after you say go.
- Teams use a saved browser script for the steps it covers, and fix and re-test a failing script before moving on.
- Browser scripts no longer fail with "Page not found" when a new tab opens slowly, and that error is never blamed on the script.
- Browser scripts that contain regular expressions now save instead of failing with an "Invalid \escape" error.
- The chat box no longer disappears after switching away from a chat and back.
- The Microsoft Store version now shows the update screen when an update is required.

## [3.7.1] - 2026-11-20

### Added
- Chats and projects now live in one Chats list. Branch a chat from any answer, and rename, archive or split off a chat from its menu.
- Approve a team's work in one tap from the Work board, the Workspace or a bar above the chat box, and undo it until the team's next job starts.
- Team windows show counts on each tab, what each teammate is working on right now, and what each finished job cost.
- Teams can keep web links in their tables, and team screens can copy text, such as a content plan, to your clipboard.

### Changed
- The usage meter in the sidebar moves live while the agent works, instead of only after a reply finishes.
- The activity line no longer shows a red "failed" count for steps the agent retried.

### Fixed
- Questions from the agent recommend a single option, and the question card no longer lets the chat show through it.
- Teams refuse saved browser scripts that cannot run, and no longer count a partial test as proof that a script works.
- Delegated tasks no longer resend every image and PDF in the chat, so they start faster and cost less.
- On macOS, the cursor stays in the chat box when you switch back to RevampKey.
- If this computer has already used its free trial, RevampKey says so clearly, with an option to upgrade.

## [3.7.0] - 2026-11-12

### Added
- Open a connector's link to set it up, and attach a connected connector's skills so the agent can use them.
- Search Google in the built-in browser and stay signed in to your Google account.
- Take back a message you stopped, with its attachments restored, and edit your last message.
- Long pasted text appears as a small inline chip where your cursor was. Short plain text is pasted as normal text.

### Changed
- Replies start sooner and use fewer tokens, because the agent carries a lighter set of tools on every turn.

### Fixed
- Your cursor is back in the chat box after you switch to another app and return, on Windows too.
- The agent notices the pages you opened in the built-in browser and works in them instead of opening a second copy.
- The agent stays on your request after fixing something along the way instead of stopping to ask.

## [3.6.0] - 2026-11-03

### Added
- 16 new team templates for legal work, including legal pages, contract review, privacy compliance, brand protection, open-source licences, company admin, freelancer legal kits and breach readiness. Find them under Legal in Hire a team.

### Changed
- Hire a team has a calmer new look: a category list with counts, a featured team, plain-language descriptions, member avatars, and a team page with live screen previews, members, how it works and a configurable section.
- Hire a team now has a "Create your own team" entry point.
- The team gallery loads from RevampKey's servers, so new teams show up without updating the app, and it keeps working offline from its last copy.
- The hire dialog follows your theme colours in dark mode.

## [3.5.2] - 2026-11-03

### Added
- Teams (experimental): an autopilot is now a team. Its members work through a queue of jobs on their own, and it stops at a check-in to ask you before it continues. Type `New team:` in chat to start one.
- Each team has a workspace of full-page screens. Move between them from the side rail, and each screen keeps its history.
- A People tab shows a team's members and their skills. Edit a skill and it is saved as a new version.
- Each team keeps linked notes, and you can @-mention a member in team chat.
- Team members can work through the rows of a table at the same time as light, independent workers.
- New team templates for Job applications, Support desk and SEO pages. Each asks for the kind of tool it needs, and any connected tool or the in-app browser can fill it.
- Install connector skills from marketplace links.

### Changed
- The App Gallery's ready-made apps are now teams, with members and notes built in.
- Check-ins are action-first. Each one names the job, shows where the work has drifted from the plan, and a paused app shows a single line saying so.
- Chat text reads at a comfortable 14px, and fonts and text sizes are the same across the app.
- Resuming or retrying a bulk run can raise a limit the run already reached.

### Fixed
- A team's tab no longer stays open when you start a new task in another conversation.
- Browser tabs restored from an earlier session load only when their conversation's pane is showing.
- Google pages opened in the in-app browser keep the Google account you are signed in with.
- Tool-call spinners stop when the runtime stops in the middle of a turn, and a turn ends with a visible message when an unexpected error interrupts it.
- If you write while an app is running, the app answers your message first.
- Research that finds nothing to save now says why, instead of being marked done.
- Interrupted team turns no longer show their reasoning in the reply.
- The linter note appears only when it finds problems.
- Settings shows USD top-up prices as $12, not US$12.

## [3.4.0] - 2026-10-22

### Added
- The agent can now resize the in-app browser, for example to 1600x1000, when a narrow pane hides tabs or menus. The page is shown scaled to fit, screenshots match the new size, and the agent can switch back to the pane's own size afterwards.

### Fixed
- Chats and other saved work no longer fail to save on Windows when antivirus, search indexing or a cloud-sync app has the file open for a moment. The save now retries briefly instead of showing an error.
- Long conversations that include a PDF attachment are summarized again once they reach the model's limit. Before, a PDF stopped the size check from working, so these chats kept growing.
- A turn no longer ends with an error when the conversation holds a screenshot or attachment and something outside the chat changed, such as an app's data.

## [3.3.1] - 2026-10-22

### Fixed
- The App Gallery now shows its ready-made apps in the installed app. In 3.3.0 the gallery could open empty.

## [3.3.0] - 2026-10-22

### Added
- App Gallery: browse ready-made apps for sales, marketing, SEO and ads, install one in a click, and connect what it needs. Find it, along with New app, under Apps in the sidebar.
- RevampKey Light, a warm light theme. RevampKey now follows your computer's light or dark appearance by default.
- Plans & pricing: confirm the exact price before changing plan, see a pending change and withdraw it, and find a Set up a team entry. Team plans appear in the model picker.
- Double-click a pasted snippet in the chat box to edit its full text before sending.

### Changed
- On the Go plan, Pro models show a Pro label with an upgrade option in the model picker, and the chat falls back to Auto if your saved model is no longer included.
- Helpers the agent delegates work to now run in the background by default, so you can keep chatting while they work.
- The thinking slider is slimmer and your pick is kept while you write the first message.
- Chat looks right in light themes: the message box, menus and terminal output follow the theme.

### Fixed
- A message with only an attachment now starts a reply, and the chat is titled from the attachment.
- macOS screenshots with special characters in their names can be opened by the agent.

## [3.2.0] - 2026-10-19

### Added
- Pick a model from a searchable list with maker logos and a filter for models that can see images, and choose how much each chat thinks before it answers.
- Connectors: browse the catalog in Settings, open a connector's own page, and sign in from there. Gmail, Google Calendar, Google Drive and BigQuery connect with your Google account.
- The agent can search for a connector it needs and ask you to connect it through a card in the chat.
- Free trial: see how much of your trial is left, preview Pro models from the model list, and get a reminder before the trial runs out.

### Changed
- Apps belong to you, not a folder: the Apps list shows all of them, and an app opens from any folder in the current window.
- The home screen suggests everyday tasks and apps, and every side-pane tab shares one consistent empty state.
- The Agent button in the title bar stands out more and shows its shortcut on hover.
- Updated agent runtime, with app building that starts from the design.

### Fixed
- Apps now work in installed builds, and a new folder window no longer shows an empty Apps list while the agent starts.
- Connectors start correctly on Windows.
- Connector sign-in finishes as soon as your browser returns.
- Closing a browser tab always removes it from the tab list.
- The agent is no longer told that your repositories changed when they did not, and a connector added mid-chat is now announced to it.
- The chat history file stays small, so long-running projects load faster.

## [3.1.0] - 2026-10-15

### Added
- Apps: turn work from a chat into an app you can run again, with its own screen, settings, data, schedules and a "How it works" tab. Find them in the new Tasks and Apps home, and archive or restore an app from its row menu.
- Ask questions and approve changes from an app's screen, and pick up where an approval left off.
- Connect Apollo, or any custom remote server, signing in through your browser, and let the agent ask you to connect a provider when it needs one.
- When you report an AI response, you can include the conversation so our team can review it.

### Changed
- Updated agent runtime.

### Fixed
- A lapsed plan now shows in Usage & plan instead of "Free".
- Windows now shows the folder name in the sidebar instead of the full path.
- Dragging the sidebar divider no longer sticks when released over an app.

## [3.0.1] - 2026-10-13

### Added
- Report any AI response from the flag icon under the reply, choosing a reason and optionally sharing the response with our team.

### Changed
- Windows builds are now also prepared for distribution through the Microsoft Store.

## [3.0.0] - 2026-10-09

### Added
- Browse and inspect websites in RevampKey’s built-in browser, let the agent interact with pages, and attach selected elements to a chat; each conversation keeps its own tabs.
- Save browser downloads directly and preview pages in phone or tablet sizes.
- Run delegated tasks in the background, stop, message or resume them, and get a heads-up when the agent needs your input.

### Changed
- Browser, report, flow, and design work now opens in conversation-specific workspace tabs, so you can switch between a page and chat without losing your place.
- Chat activity is easier to scan with folded tool summaries and clearer task statuses; live thinking and its duration remain visible and survive reloads.
- Background runs stop promptly and quietly, and their findings wait for the next turn instead of holding up the main agent during a status check.

### Fixed
- Browser pop-ups and sign-in windows now open as tabs; returning to a conversation restores its browser, and the agent can reach pages while they are still loading.
- Browser downloads use safe filenames on Windows, browser language settings work on Linux, and full-screen previews and dialogs no longer reveal the page underneath.
- Background runs keep their correct status when they finish; tool-only and empty status checks no longer leave misleading chat replies, and any supplied guidance remains visible.

### Removed
- The external Playwright MCP connector and its sign-in command; the in-app browser replaces them. Existing Playwright connector settings are removed during migration.

## [2.8.0] - 2026-10-01

### Added
- Chats created before this update stay with their original workspace; new conversations are shared across windows, with chats from other folders easy to find and reopen.
- Attach files and folders directly to a conversation, with up to 15 image or PDF attachments at a time and other files included by reference.
- Plan mode can now use project reports while working through a task.

### Changed
- Thoughts are collapsed by default, making conversations easier to scan.
- Planning and design work stays focused on the requested states, and related updates and checks stay proportionate to the task.

### Fixed
- Attached files now resolve correctly in Agent mode.
- Opening a conversation after a Runtime update refreshes its instructions instead of replaying stale prompts.
- Images and PDFs read with the file tool are now attached for analysis.

## [2.7.1] - 2026-09-28

### Fixed
- Reports can be created again in the installed app; previously the agent could not open a report and wrote a plain markdown file instead.
- Questions from the agent now mark at most one option as recommended, and show no recommendation when there is no clear pick.

## [2.7.0] - 2026-09-27

### Added
- Buy add-on credits from Usage & plan, choose the pack that fits, and see the price in your currency; you can also control whether remaining credits are spent.
- See loaded skills and project-planning documents in dedicated chat views.
- Create and manage project reports with richer layouts, and keep structured findings available across delegated work.
- Answer grouped agent questions with single choice, multiple choice, ranking, and rating controls.
- Schedule workspace follow-ups in natural language or cron, with timing that remains correct across daylight-saving changes.
- Prepare pull requests using branch details, repository templates, linked work, and recorded test results.
- Search the web with DuckDuckGo without installing a separate search tool.

### Changed
- Chat shows processing feedback sooner, distinguishes active reasoning from completed thoughts, and scrolls directly to new messages.
- Project planning retains tracker and spec context; flow and design reviews focus on decisions the agent leaves open.
- New project-scope sections no longer repeat a truncated copy of your initial request.
- Research is more focused and source citations are easier to verify; blocked searches and JavaScript-rendered pages are handled more accurately.
- The plan canvas uses a more compact default width, leaving more room for chat.
- Git commit messages cover each coherent change, and co-author trailers use readable model names.
- Detailed request-content diagnostics are disabled by default, reducing the risk of storing private conversation data.

### Fixed
- Usage warnings now explain what happens when plan credits run out and how to continue working.
- Plan/Tracker state stays independent of the canvas and flow board.
- Scheduled follow-ups now run in the workspace where they were created.
- Switching from OpenAI to Anthropic no longer forwards incompatible reasoning data.
- Commands and tools no longer inherit Runtime credentials or a bundled Python path, preventing credential leaks and interpreter conflicts.
- Browser evidence stays with the conversation that created it and can be read again without cluttering the project.
- Pull-request evidence keeps commit attribution and the required footer in place.

### Removed
- Flow and report lifecycle-status and supersession controls; revision and deletion history remain.
- The native Accounts title-bar button; account and settings access remains in the RevampKey interface.

## [2.6.0] - 2026-09-13

### Added
- **Buy add-on credits when you run out mid-cycle** - the Usage & plan panel now offers a one-time top-up of the current cycle, priced in your own currency. Add-on credits are only used once your plan capacity is gone, anything you do not use carries over to the next cycle, and buying them changes nothing about your plan or what renews. Your usage updates on its own once the payment goes through, without restarting the editor.

### Fixed
- **Usage warnings now say what actually happens when you run out** - they suggested the editor would quietly carry on with a lesser model. It does not: requests stop until the cycle resets, and the warnings now say so, alongside the two ways to keep working.

## [2.5.1] - 2026-09-13

### Fixed
- **A new plan now appears as soon as it is active** — buying or upgrading a plan happens on the payment provider's page in your browser, and the editor had no way of learning that it finished, so it kept showing your previous plan until the window was restarted. It now picks up the change on its own, and checks immediately when you come back to the editor.

## [2.5.0] - 2026-09-04

### Added
- **Choose a separate AI model for design work** — design requests can now use a model suited to visual and interface tasks without changing the model used for the rest of your work.
- **Design projects now make their target surface, theme authority, and token sources explicit** — unresolved assumptions are surfaced instead of being silently carried into the result.
- **Specs now open as one continuous document** — update cards can take you directly to the section that changed.
- **Chat and design or flow boards can now be resized side by side** — adjust the split to give each part of your workspace the room it needs.

### Changed
- **Plan panes keep project destinations available while work is being created** — Modules, Specs, Design, and Flows now provide clear empty states instead of disappearing until an artifact exists.
- **Canvas and flow controls are simpler and more responsive** — boards adapt their cards to the available space without requiring a density setting.
- **The Plan pane now opens to the most useful available view** — existing modules take priority, while new or empty plans start somewhere usable.
- **Large-file creation and replacement now completes with a warning** — files are no longer rejected solely for exceeding 600 lines.

### Fixed
- **Artboards now fit the available canvas width** and use borders that match the surrounding VS Code theme.
- **Empty plan states are clearer and vertically centered**, making missing modules and documents easier to understand.
- **Repository work now shows waiting progress** when another operation has exclusive access.
- **Queued follow-ups are combined into one turn and tracked together** — every message entered during a running request remains accounted for in the conversation.

## [2.4.0] - 2026-08-29

### Added
- **Plans and pricing are now available inside RevampKey** — review available plans, compare options, and begin checkout without leaving the app.
- **Paid plans now unlock manual model selection** — trial accounts receive a clear upgrade path instead of a setting that silently reverts.
- **Design workspaces are now available for projects** — view responsive artboards, compare designs, inspect revisions, and navigate a project visually.
- **An experimental Flows workspace is now available** — explore connected process diagrams directly alongside project work.
- **A Files tab now makes workspace context easier to browse and attach** — search files, inspect their status, and add them to chat.
- **Design and flow boards now explain empty projects and offer a clear first action.**
- **Pane navigation now supports consistent keyboard shortcuts** — switch tabs and show or hide the pane without leaving the keyboard.
- **Design and flow results now appear directly in the plan pane** — inspect generated artifacts and open their corresponding board.
- **Tool permissions can now be remembered for a conversation**, reducing repeated approval prompts for connected tools.
- **Long-running terminal tasks can now be listed and stopped** while work continues in the background.
- **Instructions can intentionally replace an existing file** when a full rewrite is the requested outcome.

### Changed
- **Design and flow boards refresh as changes happen** — updates appear without requiring a manual reopen.
- **The design workspace now keeps chat, navigation, canvas, and plan context together** with controls for focus, density, zoom, and inspection.
- **Canvas actions now prepare editable prompts in the composer** so you can review or adjust a request before sending it.
- **Flow diagrams are easier to read and follow** — zoom into a diagram and jump to linked flows from its card.
- **Workspace and plan tabs now keep a stable order**, and plain chats stay compact until plan content is available.
- **Multi-root file searches now identify the workspace folder for each result.**
- **AI-assisted work now carries more focused project context and clearer progress across planning, handoffs, and long-running tasks.**

### Fixed
- **Design previews now render reliably from their actual document content**, and the canvas layout loads correctly when it opens.
- **The sidebar no longer risks a crash during loading and sign-in transitions.**
- **Boards from another project no longer remain visible after switching projects.**
- **Files and file-mention requests now reach the workspace correctly.**
- **Derived design states stay grouped beneath their base artboard** instead of appearing as unrelated screens.
- **Connected-tool approvals, restored context, interrupted work, and browser verification behave more reliably across sessions.**

## [2.3.0] - 2026-08-19

### Added
- **Plans and pricing are now available inside RevampKey** — review available plans and start checkout without leaving the app.
- **Manual model selection is now available through paid plans** — trial accounts are guided to upgrade when they choose it.

### Changed
- **Concurrent work targeting the same repository is coordinated more safely** — Git and file changes no longer interfere with each other when multiple tasks run at once.

### Fixed
- **RevampKey now starts correctly on systems without Git installed** — no-Git workspaces no longer fail during startup.

## [2.2.0] - 2026-08-13

### Added
- **Interactive Mermaid diagrams now open directly in chat** — explore visual flows without leaving the conversation, with clearer cards and theme-aware colors.
- **PDF attachments are supported alongside images** — share more of the material you are working with in a request.
- **Subagent activity is easier to follow as work happens** — grouped runs, live status, clearer activity titles, and visible results make background work easier to understand.
- **Concurrent tool and AI work can run in parallel more reliably** — longer requests spend less time waiting on independent work.
- **MCP workflows provide broader guidance for connected services** — work with more provider capabilities and setup paths.

### Changed
- **Attachment handling is more dependable** — transfers are acknowledged correctly, failed uploads preserve your draft, and attachments stay with the request that supplied them.
- **Diagrams render more consistently across chat sizes and can be saved through the app** — visual content remains usable from creation through export.
- **Plan conversations are ordered by their latest activity** — the work you touched most recently is easier to find.
- **Search-and-replace results explain multi-edit changes more clearly** — previews better match the changes that will be applied.
- **Auxiliary sidebar defaults are balanced again** — opening the workspace starts from a more predictable layout.

### Fixed
- **Confirmation prompts no longer compete with each other** — concurrent requests wait their turn instead of presenting overlapping choices.
- **Repository-map context is no longer sent to code subagents when it is disabled** — delegated investigations follow the selected workspace-context settings.
- **The obsolete Source Control commit-message action has been removed** — the SCM view no longer shows an unavailable command.
- **Interactive diagrams no longer appear with incorrect viewport dimensions** — flowcharts remain visible and proportioned correctly in chat.

## [2.1.0] - 2026-08-10

### Added
- **Live plan usage is now visible and updates after each completed request** — see how much of your plan capacity you have used, including public-rate plans.
- **Earlier summary records can be opened to recover conversation context** — find the details you need when returning to long-running work.
- **Notebook edits now show a structured preview before changes are applied** — review source changes and cleared outputs before opening the notebook.
- **Notebook and individual cell contents now appear directly in chat** — inspect notebook results without leaving the conversation.
- **The Agent navigation rail can be resized** — give active work more room while keeping the workspace comfortable to scan.
- **MCP-aware workflows now explain configured-but-disabled servers and available connector options** — understand what needs credentials or activation before continuing.
- **Code subagents can safely inspect shell and runtime behavior** — investigate projects that need more than static file discovery.
- **MCP operations now use scoped delegation, provider-specific guidance, and current tool schemas** — work with connected services more reliably.

### Changed
- **Related tool activity and recovered conversation history are grouped more clearly** — compact reports and replies are easier to scan.
- **Approval and prompt cards now wait for your explicit choice** — they no longer select a default after a timeout.
- **Conversation compaction preserves more of your work across restarts and checkpoint reverts** — user decisions, complete turns, reasoning, tool results, tracker context, revisions, and subagent edits remain recoverable.
- **Search and environment discovery cover more workspace paths, project types, and local tools** — repository investigation is broader while remaining bounded.
- **Git workflows preserve structured targets and ranges, support bounded retries, and keep oversized terminal output recoverable** — important context is less likely to be lost during operations.
- **Delegated research now carries the current request, reuses reports already available, and limits automatic handoffs to the active reflection** — follow-up work stays focused and avoids unnecessary repetition.
- **Planning and delegated work stay aligned with the current project state** — tracker and specification context remains authoritative as work progresses.
- **Billing and request metadata remain available through completion and persistence** — usage-related responses continue to carry the information needed by the app.
- **MCP operation reports are easier to find after delegated work completes** — they are grouped with other operations instead of being misplaced.

### Fixed
- **Failed requests, prompt errors, and unexpected disconnects now remain visibly interrupted and retryable** instead of appearing complete.
- **Plan and tracker updates now route to the root plan correctly after a cold start or child task session**.
- **The Revamp AI layout-control icon is available again in Editor mode**, while maximized auxiliary views hide redundant layout actions.
- **Stale subagent calls from ended sessions are marked abandoned** instead of remaining indefinitely pending.
- **Failed streamed tool calls are no longer dispatched as if they were valid**, and interrupted operations report an unknown outcome instead of a misleading failure or success.
- **Prompt construction and caching no longer hit the identified crash paths**.
- **Completed sibling tool results are retained when another tool in the same batch is slow**.
- **Conversation summaries and checkpoint reverts no longer silently lose content, surviving segments, user decisions, or subagent edits**.
- **Search-and-replace accepts unambiguous partial-line matches and explains the actual mismatch when a replacement cannot be applied**.
- **Stopped subagents retain useful work and handoff context** instead of collapsing to a single interruption notice.
- **Attachments remain scoped to the message that supplied them** instead of leaking into later work.
- **Public-rate billing rejections now explain the server-provided reason and avoid futile retries**.
- **Large repository maps avoid dependency trees and remain bounded on unusually large workspaces**.

## [2.0.1] - 2026-07-31

### Added
- **Artifact search and retrieval results now appear directly in chat** — inspect past work and supporting evidence without leaving the conversation.
- **Past Work Reports settings give you control over artifact search** — choose whether the main agent and subagents search the current conversation, specifications, workspace, or all available reports.
- **Codebase structure sharing can now be configured independently** — keep the context available to the main agent and subagents aligned with the way you work.

### Changed
- **Long-running AI work is easier to resume** — interrupted subagent work retains more of its context and can continue after a restart instead of requiring a fresh run.
- **Research context is easier to carry forward** — earlier reports, repository identity, attachments, and follow-up context remain available when later work builds on them.
- **Queued follow-ups now preserve the original request while applying consistent safety checks** — the message you entered remains the message the assistant processes.
- **Agent navigation spacing is more consistent** — the workspace rail is easier to scan while moving between active work.

### Fixed
- **Queued follow-ups no longer enter the active run too early** — they wait for the correct handoff point before being processed.
- **Queued messages now replay consistently after a restart** — exact model-facing content is preserved instead of being regenerated differently.
- **Inline follow-ups resume with the correct conversation context** — continuing work no longer loses the connector-owned handoff state.
- **Artifact search and retrieval results render safely and clearly** — tool responses no longer show redundant metadata or fail to display usable results.
- **Main-agent and subagent context stays separated correctly** — codebase structure and artifact scope no longer leak across agent boundaries.
- **Attachments and summaries preserve the right order and context** — longer multi-step work is less likely to lose evidence or continue from stale state.

## [2.0.0] - 2026-07-22

### Added
- **A new agent-first workspace makes active work easier to follow** — projects, conversations, and tasks are organized in a dedicated navigation rail with nested conversations, processing indicators, timestamps, and quick new-task actions.
- **Plans now have a dedicated workspace** — review modules, live file changes, and specifications in separate tabs, open changed files in the editor, and resize or collapse the plan pane to fit your workflow.
- **Settings now have a redesigned home** — Account, Usage & Plan, Models, Code Structure, Git Workflow, and MCP Servers are organized in a clearer, responsive layout.
- **The workspace now remembers more of your layout** — expanded projects and the last active conversation are restored when you return.

### Changed
- **Agent and Editor mode feel more consistent** — the composer, landing screen, navigation, and surrounding controls now share the same polished visual language.
- **The new workspace is optimized for focused AI work** — wide layouts use a calmer hero/composer experience, clearer context controls, and less distracting chrome.
- **Tool activity is easier to scan** — low-attention tool calls are grouped into concise summaries, while important file changes and results remain easy to expand.
- **The default dark theme has a refreshed Graphite and Violet palette** — navigation, cards, controls, and focus states have clearer hierarchy and contrast.

### Fixed
- **Changed files and diffs are more reliable** — staged, unstaged, untracked, empty, and large diff states now open and display with the correct scope.
- **Plan-pane navigation is more dependable** — selecting a tool result or changed file opens the right destination, including falling back to the editor when no plan view is available.
- **Sidebar and plan-pane interactions work consistently across layouts** — project rows, conversation selections, collapsed pane tabs, and wide-mode clicks now respond as expected.
- **The chat workspace no longer reloads unnecessarily on startup** — cold starts avoid duplicate initialization and preserve the active context more reliably.
- **Composer states and uploaded images render correctly** — working indicators, image thumbnails, focus borders, and spacing no longer get stuck or drift between modes.

## [1.5.5] - 2026-07-16

### Added
- **Background AI work is now visible in your conversation list** — active conversations show a live indicator even when you are viewing another conversation.
- **Multi-repository workspaces now provide repository-level Git status** — RevampKey can distinguish the status of each repository instead of treating the workspace as one undifferentiated folder.
- **Searches can include or exclude hidden and gitignored files independently** — file discovery gives you more control while preserving which results come from ignored files.

### Changed
- **AI responses are easier to read** — source lookup markers, file paths, and line-range tags are no longer shown in chat, while the referenced code and formatting remain intact.
- **Progress indicators now reflect live activity** — progress and stop-button animations appear only while the assistant is actively processing.
- **Model changes now create a clean conversation boundary** — switching models during a conversation preserves the conversation state more reliably, and notices use the model’s display name.
- **Workspace context is carried through more reliably** — AI requests retain the relevant workspace folders, repository scope, Git context, and shared prompt context across multi-root workspaces and recursive planning.
- **Terminal results can include more output** — longer command output is available before it is truncated.
- **Conversation summarization is more reliable** — summaries avoid repeated processing, preserve workspace scope, and retain memory across the appropriate project context.
- **Large-context subagent work is more resilient** — oversized requests are handled more safely instead of failing because the input is too large.
- **The desktop layout is easier to navigate** — persistent sidebar controls now appear in the title bar, title-bar spacing is improved across platforms, and default sidebar widths adapt better to the window size.
- **New launches go directly to the workspace** — the startup editor is disabled by default.
- **Dark mode has clearer controls and hierarchy** — checkbox borders are visible and sidebar titles use a quieter contrast.

### Fixed
- **Extension browsing is available again** — the built-in extension marketplace configuration has been restored.
- **Explicit auxiliary-sidebar visibility settings are now respected** — RevampKey no longer overrides a user’s chosen visibility.
- **Workspace storage and conversation checkpoints now use the correct location** — AI operations are less likely to lose the workspace context needed to restore or continue work.

## [1.5.4] - 2026-07-09

### Added
- **Queued messages now show clearly while the assistant is busy** — sending a message while the assistant is still replying shows it as queued and picks it up automatically once its turn starts.
- **Multi-step assistant responses are now saved as individual steps** — so your conversation history accurately reflects each action taken, instead of merging everything into one message.

### Changed
- **Follow-up messages are picked up sooner** — a message sent during an active response is now picked up as soon as the assistant reaches a natural pause, instead of waiting for the entire response to finish.

### Fixed
- **Queued messages no longer look stuck or out of order** — fixed queued messages sometimes appearing out of order, showing a stuck highlight, or losing their status indicator once picked up.
- **Fixed a rare conversation-corrupting race condition** — sending a new message while the assistant was still replying could occasionally corrupt or crash the conversation; this no longer happens.
- **AI sessions start up more reliably** — fixed slow or failed AI session startup when GitHub was unreachable.
- **Clearer error when a firewall or VPN blocks the connection** — SSL/TLS connectivity failures now show a plain Retry/Cancel dialog instead of failing silently after a long retry delay.
- **Clearer error on full network loss** — when your connection drops completely, RevampKey now shows a Retry/Cancel dialog instead of appearing to hang.
- **Friendlier error when the AI provider has an outage** — a mid-response provider failure now shows a plain-language message instead of a raw error, and the conversation stays usable.
- **Fixed new conversations failing on the very first message** — an unavailable model no longer gets auto-selected behind the scenes, which was blocking some fresh workspaces from sending their first message.
- **Fixed the assistant losing context partway through multi-step actions** — tool results and reasoning no longer get dropped between steps of a longer task.
- **Fixed an unexpected sign-in browser window appearing when using OpenRouter** — the packaged app no longer tries to open an interactive OAuth flow it can't complete.

## [1.5.3] - 2026-07-01

### Added
- **You can now mention files directly in chat** — type to search your workspace and attach files as context, with recently used files surfacing first.

### Changed
- **File mention and attachment chips look cleaner** — the picker and chip layout have been refined for a more polished feel.

### Fixed
- **Model selection and attachments now survive sidebar toggling** — switching the sidebar in and out no longer resets your chosen model or in-progress attachments.
- **Image attachments stay stable when maximizing or minimizing the window** — thumbnails no longer resize incorrectly during window state changes.
- **Fullscreen/maximized view is restored correctly after toggling window mode** — returning from a mode switch keeps you on the tab you were viewing.
- **Model changes now reach active conversations reliably** — switching models mid-conversation no longer leaves a stale model applied to ongoing requests.

## [1.5.2-beta] - 2026-06-29

### Changed
- **Model selection now stays aligned more consistently across RevampKey** — Auto and Manual mode behavior now follows the same active setting across the app, runtime-backed requests, and follow-up AI work.

### Fixed
- **Manual model selection no longer loses state while responses are in progress** — the toolbar selector now stays stable instead of dropping or resetting your choice during active processing.
- **Workspace model preferences now persist more reliably between sessions** — RevampKey is less likely to drift back to stale model settings after reopening a workspace.
- **Windows releases now include the expected RevampKey app icons** — installers and shortcuts now show the branded icon set more consistently across supported sizes.
- **AI configuration updates now reach the bridge more reliably** — background configuration messages are less likely to fail while RevampKey is syncing AI settings.

## [1.5.1-beta] - 2026-06-28

### Changed
- **RevampKey Icons are now the default product icon theme** — the editor now uses the updated RevampKey icon set by default, making product branding more consistent across the interface.
- **RevampKey branding assets have been refreshed** — updated logo and icon assets give the app a cleaner and more consistent branded look.

### Fixed
- **AI bridge startup is more reliable** — the bridge now uses a standardized ready signal and a longer startup timeout, reducing failed launches during startup.
- **Built-in registration no longer uses the wrong marketplace-style flow** — bundled product integrations now register using the correct built-in behavior instead of an incorrect marketplace-style path.

## [1.5.0-beta] - 2026-06-27

### Changed
- **A new titlebar mode toggle is now built into the custom titlebar** — you can switch modes directly from the editor chrome without leaving your current workspace.
- **Dark mode looks more polished and consistent** — the refreshed dark theme colors improve the app’s overall visual clarity.
- **RevampKey sign-in is now integrated into the app** — authentication flows are more seamless and feel more native inside the editor.

### Fixed
- **AI bridge startup is more resilient** — RevampKey now falls back to a free local port automatically if the preferred port is already in use.
- **Sign-in and session recovery are more reliable** — callback handling, token refresh, and profile updates are less likely to stall or get lost during authentication.
- **Error reporting is more dependable when something goes wrong** — sidebar diagnostics and console failures are captured more consistently, helping problems surface sooner instead of failing silently.

## [1.4.1-beta] - 2026-06-25

### Fixed
- **Model dropdown deadlock is gone** — The chat toolbar model selector no longer freezes when opened.
- **AI bridge startup is more resilient** — RevampKey now falls back to any free local port if the preferred AI bridge port is already in use.
- **Orphan dialog cards now render consistently** — Conversations now show a placeholder AI message when a dialog card arrives without its original assistant message, so the chat no longer appears blank or broken.

## [1.4.0] - 2026-06-23

### Changed
- **RevampAI now starts in Auto model mode by default for new installs** — New users start with backend-managed model selection automatically, while manual mode remains available whenever you want to take control.
- **Model controls are simpler and more compact** — The chat toolbar now includes a compact Auto/Manual switch, and settings focus on the primary model instead of exposing internal weak/architect selectors.

### Fixed
- **Auto/manual model selection now persists reliably across restart** — Choosing Auto no longer flips back to Manual after restarting RevampKey.
- **Backend-owned model defaults refresh more reliably for Auto mode** — Auto-routed requests now follow the backend’s latest main, weak, and architect model defaults without needing stale local selections.
- **Manual toolbar model dropdown is visible again** — The compact toolbar selector no longer gets clipped when opening the model menu.

## [1.3.1] - 2026-06-20

### Changed
- **Strengthened protection of RevampKey's underlying AI engine** — Hardened the app's internals to make them harder to extract or tamper with, with no change to how you use RevampKey.

## [1.3.0] - 2026-06-19

### Added
- **Required updates can now block outdated app versions** — When your installed build is no longer supported, RevampKey now shows a dedicated update prompt and guides you to install a newer version before continuing.

### Fixed
- **Required update notices now show the right minimum version** — Update prompts now display the supported version details correctly instead of leaving them blank.
- **Version checks now identify your installed RevampKey build more reliably** — Compatibility checks now use the app's actual release version consistently, so supported builds are recognized more accurately.

## [1.2.2] - 2026-06-19

### Changed
- **Chat prompts now start with clearer guidance** — The main prompt box now uses more helpful starter copy, making it easier to describe what you want RevampKey to do.
- **Tool approval cards are easier to understand** — Confirmation prompts now hide raw CLI plumbing and show cleaner action wording instead.

## [1.2.1] - 2026-06-17

### Changed
- **Figma help links open more smoothly during MCP setup** — RevampKey now recognizes Figma's help center as a trusted destination during protected link flows.

### Fixed
- **Always Allow now actually sticks for approval prompts** — Choosing Always Allow or Don't ask again now prevents repeated approval interruptions for the same action flow.
- **Model defaults stay in sync more reliably** — Model selection and fallback behavior now update more consistently instead of drifting back to stale defaults.

## [1.2.0] - 2026-06-17

### Added
- **Custom MCP server secrets are easier to configure** — You can now define secret environment variables for your own MCP servers and start from clearer setup examples.

### Changed
- **Figma connections work with more setups** — Design workflows now support Framelink-based MCP configurations more smoothly across platforms.
- **Slash-triggered command handling is more predictable** — Typing a slash now behaves like normal prompt input unless you actually intend to use a command.

### Fixed
- **Separate AI conversations no longer mix their state** — Planning activity, processing state, restored prompts, and interactive cards now stay with the conversation where they belong.
- **Reply threading is more stable during AI updates** — Assistant messages now preserve the correct IDs and stay attached more reliably during streaming and follow-up actions.

## [1.1.2] - 2026-06-15

### Added
- **New MCP connectors for Filesystem and PostgreSQL** — You can now connect to these services directly from RevampKey.
- **More reliable local connector startup** — Local connections now show clearer progress and stay responsive while they launch.
- **New browser, search, and productivity connectors** — Browser automation, web search, and additional workspace connectors are now available in the assistant.

### Changed
- **Connector setup and sign-in flows are more consistent** — Several integration flows now complete with clearer handoff and more dependable account linking.
- **Connector status is easier to follow** — The assistant now shows clearer activity and success feedback while connections are running.

### Fixed
- **Interrupted or pending connection flows recover more reliably** — Stopped or delayed actions now leave the assistant in a better state for retrying.
- **Tool and response rendering is more stable** — Chat output now stays readable more consistently in compact layouts and mixed-content responses.
- **OAuth and connector handoff issues are more reliable** — A number of connection and authorization flows now complete more consistently.

## [1.1.1] - 2026-06-13

### Added
- **Live request timing while AI is working** — The status area now shows elapsed time during each response, so long-running requests are easier to track.
- **Current subagent tool activity in collapsed view** — Even with a subagent card collapsed, you can now see which tool is actively running.

### Changed
- **Stopped prompts return to the input box** — If you interrupt a request, your prompt is restored so you can quickly edit and retry.
- **Diff output is clearer in narrow sidebars** — Multi-file and multi-hunk tool changes are grouped and rendered more cleanly in compact layouts.
- **Tool labels are more consistent across chat cards** — Tool actions now use clearer, unified naming throughout the chat UI.

### Fixed
- **Processing state and stop controls stay aligned** — Status indicators now track active processing more reliably while requests are running.
- **Mixed markdown and HTML responses render more reliably** — Structured responses now display correctly without breaking surrounding layout.
- **Compact chat layouts avoid overflow more consistently** — Long content now stays contained in narrow panels.

## [1.1.0] - 2026-06-11

### Added
- **Subagents are more aware of your machine and repository context** — Runtime-backed workflows now receive clearer platform details and git identity information during tool-driven tasks.

### Changed
- **Tool-heavy AI workflows are more environment-aware** — Runtime context now carries stronger platform and repository details, helping multi-step automation stay aligned with your active setup.

### Fixed
- **Reflected replies land more reliably in the intended conversation** — Follow-up responses after reflection now route more consistently.
- **Runtime-backed replies respect your language more consistently** — AI responses now adhere more reliably to the language you used.
- **Requests for extra information are better timed** — The assistant is clearer about when it genuinely needs more input before continuing.

## [1.0.1] - 2026-06-11

### Changed
- **Configurable child tool visibility** — Child tools can now be shown or hidden with a configuration option.
- **More consistent chat UI and reply handling** — Chat presentation and reply behavior have been tightened up for a steadier experience.

### Fixed
- **Reply routing is more reliable** — Replies now route to the intended thread more consistently.
- **Message ordering is more stable** — Chat messages now appear in a steadier, more predictable order.
- **External markdown links open correctly** — Links in markdown content now open as expected.
- **Sidebar streaming autoscroll is smoother** — Streaming updates in the sidebar now keep the view following along more naturally.
- **Narrow chat layouts avoid overflow** — Fixed overflow issues in compact chat layouts.

## [1.0.0] - 2026-05-19

### Added
- **Improved planning workflow visibility** — You can now follow active planning work in a dedicated sidebar while continuing the conversation.
- **More flexible chat layout** — The chat and planning areas now support a responsive two-panel experience for better use of screen space.
- **Built-in codebase context controls** — New settings make it easier to tune how codebase context is generated for AI responses.

### Changed
- **Settings are easier to understand** — Labels and descriptions were rewritten in plain language with a clearer configuration flow.
- **Large pasted content is easier to manage** — Big snippets now collapse into lightweight reference items so the composer stays readable.
- **Conversation and plan state restores more reliably** — Returning to RevampAI after hiding or showing the panel better preserves where you left off.
- **Release handoff is more reliable** — Finished planning work now leaves clearer save points, so completed progress is easier to keep and review.
- **Tool-heavy workflows are more dependable** — Subagent-driven work now keeps its steps in better order, making longer execution chains feel steadier.
- **Release checks are stricter** — Extra guardrails help catch out-of-date release states before publishing, reducing avoidable release mistakes.

### Fixed
- **Draft text is more reliable** — Fixed cases where in-progress draft content could be lost during UI transitions.
- **Planning controls appear correctly in narrow layouts** — Fixed visibility issues so tracker controls show as expected in compact panel sizes.
- **Runtime and packaging behavior is more stable** — Updated core integration and build flow for a smoother release experience.

## [0.4.0-beta] - 2026-04-24

### Added
- **New plan tracker sidebar for AI planning work** — You can now view and follow implementation modules/tasks in a dedicated panel while continuing the conversation.
- **More flexible RevampAI layout** — The chat and plan areas now support a responsive two-panel experience with a draggable sidebar for better use of screen space.
- **Built-in codebase structure controls in settings** — New options make it easier to tune how codebase-structure context is generated for AI responses.

### Changed
- **RevampAI settings are easier to understand and configure** — Labels and descriptions were rewritten in plain language, with clearer model naming and an improved settings flow.
- **Chat input is smoother for large content** — Large pasted snippets now collapse into lightweight reference pills so the composer stays readable.
- **Conversation and plan state now restores more reliably** — Returning to RevampAI after hiding/showing the panel better preserves where you left off.

### Fixed
- **Draft text in chat is more reliable** — Fixed cases where in-progress draft content could be lost during UI transitions.
- **Narrow layouts now surface planning controls correctly** — Fixed visibility issues so tracker controls appear as expected in compact panel sizes.
- **General runtime and packaging reliability improvements** — Updated core runtime integration and build/signing flow for a more stable release experience.

## [0.3.2-beta] - 2026-04-13

### Changed
- **Search is now more reliable when looking through code** — Improved fallback behavior reduces missed matches when an initial lookup path fails, so search results are more dependable during everyday work.
- **Search feels faster and more consistent** — File discovery and lookup-heavy workflows now return results with better responsiveness and steadier behavior.

### Fixed
- **Tool status is now shown correctly after recovery** — Fixed an issue where search-and-replace status details could appear incorrect after automatic recovery.

## [0.3.1-beta] - 2026-04-07

### Fixed
- **RevampAI sidebar now loads every time** — Fixed an issue where the RevampAI panel would show a blank screen or fail silently on roughly 2 out of 3 cold starts. It now loads correctly and consistently on every launch.
- **Model picker remembers your selection** — The AI model dropdown was occasionally resetting to the first available model (about 2 in 10 reloads) instead of showing the one you last selected. Your choice is now preserved reliably across sessions.

## [0.3.0-beta] - 2026-04-07

### Added
- **RevampKey Dark theme** — A new built-in dark theme with a refined charcoal palette is now included and set as the default dark theme. No extra installation needed; it applies automatically on first launch.
- **Open Folder shortcut in sidebar** — When RevampKey is launched without a workspace, the sidebar now shows a direct "Open Folder" button so you can get started without hunting through the menus.

### Changed
- **Faster sign-in experience** — The login screen now appears instantly on first install or after signing out, instead of sitting through a loading animation before being redirected.
- **AI model display auto-syncs** — The selected AI model name in the toolbar now correctly reflects your account's available models right away, without requiring a manual re-selection after sign-in.
- **Cleaner editor UI** — Removed third-party AI assistant icons and suggestions from the title bar, command center, status bar, and Help menu to keep the interface focused and uncluttered.
- **Smoother extension installs** — Extension installation no longer shows signature verification dialogs, resulting in a faster and less noisy install flow.

### Fixed
- **Sign-in retry now works correctly** — Dismissing the browser sign-in window and clicking "Sign In" again now reliably reopens the browser. Previously, cancelling could leave the login flow in a stuck state.
- **Cold start "Open a folder" prompt** — Fixed an issue where launching RevampKey with no workspace open would show "Initializing Revamp AI…" indefinitely instead of the expected "Open a folder to get started" prompt.


## [v0.2.3-beta] - 2026-04-06

### Added
- Expanded observability in the integrated RevampKey Runtime with analytics sampling controls, richer message/repo telemetry, and version-aware request metadata.
- Added public observability documentation coverage for Loki logging and PostHog event flow to improve operational clarity.

### Changed
- Updated integrated runtime from `revampkey-runtime-v0.1.19` to `revampkey-runtime-v0.1.23`.
- Improved runtime traceability and analytics identity handling with stronger user/context propagation and extension/runtime build metadata alignment.
- Advanced bridge-level and model-request observability context so diagnostics are more actionable across extension and runtime boundaries.

### Fixed
- Applied cumulative runtime fixes from `v0.1.20` to `v0.1.23`, including cross-platform compatibility hardening and repo-map crash prevention for empty graph scenarios.

### Security
- Continued local-first and privacy-focused defaults with telemetry/analytics disabled by default unless explicitly configured.

### Runtime Stability Note
- **RevampKey Runtime is the main engine behind RevampKey.**
- This release carries cumulative runtime hardening and observability maturation through `v0.1.20` to `v0.1.23`, improving reliability, debuggability, and release confidence.

## [v0.2.2-beta] - 2026-03-30

### Added
- Introduced a smoother checkpoint revert experience in RevampAI so users can confidently roll conversations back and continue from a cleaner state.
- Expanded release quality coverage with new automated checks around complex chat/stream flows.

### Changed
- Updated the integrated RevampKey Runtime to `v0.1.20`, bringing broad quality and reliability improvements to day-to-day AI-assisted workflows.
- Refined chat readability by replacing aggressive message truncation with better word wrapping in question cards.
- Improved release packaging flow to make distribution output more consistent across builds.

### Fixed
- Improved streaming and checkpoint handling stability in RevampAI to reduce interrupted responses during longer interactions.
- Resolved edge-case save/order issues around checkpoint operations for more predictable conversation state.

### Removed
- 

---

## [0.2.1-beta] - 2026-03-26

### Added
- RevampKey Runtime evolution summary integrated into the product changelog to improve transparency around core engine maturity.
- Runtime capabilities added since `revampkey-runtime-v0.1.3` include:
  - Turn-based conversation summarization and improved tool result management.
  - File memory management/status tracking and stronger context-handling workflows.
  - Safety checks and cleanup for orphaned/incomplete tool results before API submission.
  - RevampKey Model Info API integration with local caching, diagnostics, and environment metadata merge support.
  - Multi-conversation plan architecture with shared tracker/spec resources and restoration/self-healing flows.
  - Context-management, error-recovery, and design-document prompt systems for more resilient operation.
  - Prompt compression analysis/utilities and repo map regeneration documentation.

### Changed
- Updated integrated runtime from `revampkey-runtime-v0.1.3` to `revampkey-runtime-v0.1.17`.
- Runtime and engine-level improvements delivered across `v0.1.4` to `v0.1.17`:
  - Prompt, cache, and context optimization to reduce token usage and improve responsiveness.
  - Improved model/provider handling, metadata processing, and API settings behavior.
  - Repo map generation, timeout behavior, and cache handling refinements.
  - Dependency and compatibility updates (including tree-sitter/litellm-related updates).
  - Logging, storage, and conversation lifecycle refinements for better reliability and traceability.

### Fixed
- Core runtime fixes delivered across the upgraded range include:
  - Removal/cleanup of orphaned and incomplete tool-result sequences to prevent malformed message flows.
  - Cache-key and cache-control reliability issues affecting consistency/performance.
  - Model/provider routing and metadata edge cases.
  - Repo map and signature-related reliability issues.
  - Tracker patch update behavior improvements to preserve existing task/module titles during partial updates.

### Removed
- Runtime cleanup and maintenance in the upgraded range removed obsolete/unused references and outdated documentation where applicable to keep the engine lean and maintainable.

### Security
- Continued local-first and privacy-focused operation with telemetry/analytics disabled by default.

### Runtime Stability Note
- **RevampKey Runtime is the main engine behind RevampKey.**
- This release includes cumulative runtime hardening from `v0.1.4` through `v0.1.17`, with focused work on resiliency, context integrity, cache stability, and tracker correctness.

## [0.2.0-beta] - 2025-01-20

### Added
- Initial beta release of RevampKey
- AI-powered code refactoring capabilities
- Modern code editor based on Visual Studio Code (v1.108.0)
- Open VSX extension marketplace integration
- Privacy-first architecture - all processing on local machine
- Cross-platform support (Windows (Coming Soon), macOS, Linux)
- Automatic update system with GitHub releases integration
- Custom branding and user interface
- RevampAI auxiliary bar with enhanced UI/UX
- Linux package support: `.deb`, `.rpm`, `.tar.gz`
- macOS: Universal binary (Intel + Apple Silicon)
- Support for x64, ARM64, and ARMv7 architectures

### Changed
- Updated to VSCode upstream version 1.108.0
- Enhanced webview activation logic for RevampAI
- Improved build configuration for all platforms
- Updated license and copyright information
- Privacy-focused documentation and URLs

### Security
- Disabled telemetry by default
- Removed analytics and tracking
- Local-first data processing


## [0.1.0-beta] - 2025-01-19

### Added
- Initial beta release of RevampKey
- AI-powered code refactoring capabilities
- Modern code editor based on Visual Studio Code (v1.108.0)
- Open VSX extension marketplace integration
- Privacy-first architecture - all processing on local machine
- Cross-platform support (Windows, macOS, Linux)
- Automatic update system with GitHub releases integration
- Custom branding and user interface
- RevampAI auxiliary bar with enhanced UI/UX

### Changed
- Updated to VSCode upstream version 1.108.0
- Enhanced webview activation logic for RevampAI
- Improved build configuration for all platforms
- Updated license and copyright information
- Privacy-focused documentation and URLs

### Technical
- Linux package support: `.deb`, `.rpm`, `.tar.gz`
- Windows installers: x64 and ARM64
- macOS: Universal binary (Intel + Apple Silicon)
- Support for x64, ARM64, and ARMv7 architectures

### Security
- Disabled telemetry by default
- Removed analytics and tracking
- Local-first data processing

## Version History

### Beta Releases
- **0.3.1-beta** (2026-04-07) - Startup reliability and model picker fix release.
- **0.3.0-beta** (2026-04-07) - Dark theme, UI polish, and stability improvements.
- **v0.2.2-beta** (2026-03-30) - Streaming/checkpoint stability and runtime upgrade release.
- **0.2.1-beta** (2026-03-26) - Runtime maturity and reliability expansion release.
- **0.2.0-beta** (2025-01-20) - Initial feature-complete beta milestone.
- **0.1.0-beta** (2025-01-19) - Initial public beta release.

---

## How to Update

### Automatic Updates (Recommended)
RevampKey will notify you when updates are available:
1. Click the notification or go to **Help > Check for Updates**
2. Download and install the update
3. Restart RevampKey

### Manual Updates
1. Visit the [Releases page](https://github.com/revampai/revampkey/releases)
2. Download the latest version for your platform
3. Install following the platform-specific instructions

### Linux Package Managers
```bash
# Debian/Ubuntu
sudo apt update
sudo apt upgrade revampkey

# Fedora/RHEL
sudo dnf upgrade revampkey
```

---

## Reporting Issues

Found a bug or have a feature request? Please report it on our [GitHub Issues](https://github.com/revampai/revampkey/issues) page.

---

## Links
- **Website**: [revampkey.com](https://revampkey.com)
- **GitHub**: [github.com/revampai/revampkey](https://github.com/revampai/revampkey)
- **Releases**: [github.com/revampai/revampkey/releases](https://github.com/revampai/revampkey/releases)
