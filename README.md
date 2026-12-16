# Emilia: a Discord bot for LM Studio

A Discord bot that chats through a local model running in [LM Studio](https://lmstudio.ai/).
Everything stays on your machine, apart from the web searches the model chooses to make.

- **Only answers @mentions.** Every other message is ignored, and so are other bots unless you set `RESPOND_TO_BOTS=true`. (The one opt-in exception: she can speak up on her own in channels you list, during hours you choose; see "Her day".)
- **Remembers the conversation**, per channel, even across restarts.
- **Searches the web when it's unsure**: the model decides when, using LM Studio's tool calling.
- **Can work on a local workspace** when explicitly enabled: read, write, edit and delete files, and run shell commands.

## Requirements

- Python 3.10 or newer
- LM Studio with a model loaded and its local server running
- For web search, a model with **tool use** support (it shows a hammer badge in LM Studio's model list)
- Optional, for `BROWSER_TOOLS`: Playwright and its Chromium (`pip install playwright && playwright install chromium`)

## Setup

1. **LM Studio.** Load a model and start the server (Developer tab, or `lms server start`). Note the port.
   Give the model plenty of context: 8k at least, 16k+ for reasoning models, which spend a lot of it thinking.

2. **Discord application.**
   1. In the [Developer Portal](https://discord.com/developers/applications) create an application, open its
      **Bot** tab and click **Reset Token** to copy the token.
   2. On the same tab, under *Privileged Gateway Intents*, switch on **Message Content Intent**. (Also switch on
      **Server Members Intent** only if you set `MEMBERS_INTENT=true`; see "Pinging" below, and **Presence Intent** only if you
      set `PRESENCE_INTENT=true`.)
   3. Open **OAuth2 → URL Generator**, tick the scopes `bot` and `applications.commands` (for the slash commands), then tick the permissions *View Channels*,
      *Send Messages*, *Send Messages in Threads* and *Read Message History*. Open the generated URL to add the bot to your server.

3. **Install.**
   ```bash
   python -m venv venv
   venv\Scripts\activate            # macOS/Linux: source venv/bin/activate
   pip install -r requirements.txt
   ```

4. **Configure.** Copy `.env.example` to `.env` (Windows: `copy .env.example .env`) and set at least
   `DISCORD_TOKEN`, `LMSTUDIO_URL` (check the port) and `LMSTUDIO_MODEL`.
   A `.env` from the previous version keeps working: the variable names are unchanged.

5. **Run.** `python bot.py`

## Using it

- `@Emilia what's the capital of Australia?` (mention the bot *user*; `@everyone` and role pings are ignored)
- Reply to someone's message and mention the bot, e.g. `@Emilia is this true?`: the message you replied to is included as context.
- Forward a message with a comment that mentions the bot, e.g. `@Emilia look at what Kiwi said lmao`: Emilia sees what you forwarded,
  with who wrote it (if she can see the original's channel), where and when. Discord posts the forward and your comment as two
  messages, so your next message in that channel within a minute counts as the comment. In a DM a forward on its own is answered too.
  The forward's author is only named: forwarding someone's message never lets Emilia ping them.
- Attach images or files to your message, or reply to a message that has them: `@Emilia what's in this picture?`. Emilia reads
  text files, and sees images if you load a vision model and set `VISION=true` (see "Images and files" below).
- `@Emilia tell @Bob dinner is ready`: Emilia can ping people when it helps. She can ping the sender, people mentioned or replied to,
  and people in her memory of the channel. She can also ping someone in the server who is not in the conversation yet if **you type
  their name** in your message: `@Emilia ping Jack, dinner is ready` (see "Pinging" below).
- Commands are Discord slash commands, so typing `/` lists them with a description of each:
  - `/forget` clears the memory of that channel. It needs the *Manage Messages* permission (Discord hides it from everyone else unless
    a server admin changes that under *Server Settings → Integrations*); in a DM anyone can use it. Her answer is visible to the channel.
  - `/about set I garden and like tea` saves a short note about **yourself** (up to 160 characters). `/about show` shows it and
    `/about clear` removes it. Emilia sees the note when you talk to her, or when someone else mentions you.
  - `/forgetme` deletes the note and the names saved about you.
  - `/giveup` makes her drop what she is doing in that channel, right away, and not pick it back up unless someone asks again (see
    "Giving up" below). You can stop the replies to your own messages; stopping someone else's needs *Manage Messages*, like `/forget`.

  Answers to `/about` and `/forgetme` are only shown to you, and no command answer ever pings anyone. The commands are registered with
  Discord each time the bot starts; a new or changed command can take a moment to show up (restarting your Discord client helps).
  Typing the old `@Emilia !forget`, `!reset`, `!about` or `!forgetme` gets a short pointer to the slash commands instead of an answer.
- DMs are ignored unless you set `RESPOND_TO_DMS=true`.
- Other bots are ignored unless you set `RESPOND_TO_BOTS=true` (see "Talking to other bots" below).

## How it works

### Only @mentions
`EmiliaBot._is_for_me` in `bot.py` is the whole rule: the message must come from a human (or another bot, if enabled below), be an
ordinary message or reply, and mention the bot (a reply that pings the bot counts). Anything else is dropped before any work is done.
Replies can never ping `@everyone` or roles, whatever the model writes. When the model writes `@Name` for someone in the
conversation, `link_mentions` in `bot.py` turns it into a real ping for that user only; any other name stays plain text.

How her own mention reads: a mention at the very start of a message is dropped (it is how you got her attention), but one anywhere else is shown to the model as `@Emilia`, so "I can't believe @Emilia is going to hug @Jack!" isn't read as "I can't believe is going to hug @Jack!". Mentions of her in quoted messages and in messages she reads with the Discord tools are always kept.

### Talking to other bots
By default every bot is ignored. With `RESPOND_TO_BOTS=true`, another bot that @mentions Emilia gets an answer, with these limits:
- **Never herself.** Her own messages are always ignored.
- **Explicit @mentions only.** A bot's DM doesn't count, even with `RESPOND_TO_DMS=true`.
- **A loop guard.** Two bots that answer each other's pings would never stop. After `BOT_REPLY_LIMIT` replies to bots in a row in one
  channel (default 3), Emilia ignores bots there until a person posts anything in that channel. `BOT_REPLY_LIMIT=0` turns the guard
  off; only do that if the other bots can't get into a loop with her.
- **Less power than a person.** Bots can't use the slash commands (Discord doesn't let them), can't make her ping someone by
  name (only people already in the conversation can be pinged), and never get the computer tools or `restart_bot`, whatever
  `COMPUTER_TOOLS` says. Web search and page reading work as usual.

### Pinging
When the model writes `@Name`, `link_mentions` turns it into a real ping if the name belongs to someone in the conversation (by their
prompt name, username or an earlier name). Every remembered message from a person carries their real Discord user ID, and that is
what the ping uses.

If the name isn't in the conversation, and the **sender typed it (or at least its first word) in their own message**, the bot looks
for exactly one human member of the server it could mean:

- **Where it looks:** the members Discord has told the bot about, Discord's member search (which needs no privileged intent), and the
  people directory (anyone seen under a similar name who is still in the server, which finds people by an old name).
- **How it matches:** from strictest to loosest: the whole name the model wrote, the whole name you typed, the first word of a name
  (`Jack` finds `Jack Larpel`, and a username such as `jack_p` counts by its first part), then any other word of a name (`Larpel`).
  If a level matches more than one person, nobody is pinged.
- **Last names and other middle words** are only found among members the bot has cached. Discord's own search only matches the *start*
  of a username or nickname. To make the whole member list available, set `MEMBERS_INTENT=true` and switch on **Server Members Intent**
  in the Developer Portal (Bot → Privileged Gateway Intents); the bot won't start if the intent is requested but not switched on.

Bots, DMs, ambiguous names and failed searches all leave the name as plain text, and at most 3 names are looked up per reply. Because
the name must come from the sender, text from the web or from old messages can't make the bot ping anyone. Pings can never reach
`@everyone` or roles. A member who is found is saved in the directory with their real ID and names.

Messages saved before user IDs were recorded name their author but have no ID. When someone whose name matches takes part in a
conversation, or is found by name in the server, their real ID is attached to those older messages in that channel, so they can be
pinged from memory afterwards. A display name shared by two people in the same message is skipped, since the old messages could belong
to either.

### Web search
LM Studio has no built-in search. What its OpenAI-compatible API offers is **tool calling**: the bot describes a
`web_search` tool to the model, and if the model decides it is unsure of something, LM Studio sends back a tool
request instead of text. The bot runs the search (via the [`ddgs`](https://pypi.org/project/ddgs/) package, no API key),
hands the results back, and the model writes its answer. At most two rounds of up to two searches per message.

- The instructions in `prompts.py` tell the model to search for things that may be wrong or out of date (news, prices,
  scores, versions, "who currently…") and not for small talk or things it knows.
- Models without native tool support are emulated by LM Studio and vary in quality. If a model prints its tool request as text
  (`<tool_call>…` or `[TOOL_REQUEST]…`) the bot recognises and runs it instead of posting it; if the server rejects tools
  outright, the bot answers without searching.
- Searches leave your machine: queries go to public search engines through `ddgs`. It scrapes them, so it can be rate-limited;
  when a search fails the model is told so and says it couldn't check. To use another engine (SearXNG, Brave, Tavily…),
  replace the one function `search_sync()` in `websearch.py`.
- Each search costs an extra generation, which on a large reasoning model can mean a minute or more.
  Turn it all off with `WEB_SEARCH=false`.
- Each search shows up as a small grey line such as `🔎 Searching the web for "..."`; once the results are in, a few of the links
  consulted are added to it (`SHOW_SOURCES=false` leaves them out).
- LM Studio 0.4+ can also run MCP servers itself through its native `/api/v1/chat` endpoint. This bot uses the
  OpenAI-compatible endpoint instead, so it works on any version with no extra setup.

### Tool use
Whatever the model writes next to a tool call is posted straight away, so a reply can come as several Discord messages
("Let me check..." and then the answer). Every tool call is posted as its own small grey message the moment the tool runs,
written by the tool itself: `🔎 Searching the web for ...`, `📄 Reading notes.txt`, `💻 Running ls -la` and so on (a tool adds
these through a `describe(arguments)` method; tools without one show their name and first argument). A web search line is
edited to add its links once the results are in. These lines are sent to the channel, not as replies, and never ping anyone.
Memory keeps everything the model said for one request as one reply; the tool lines are not stored.
When the model asks for several read-only tools in one round (two searches, or a search and a page), they run at the same time
instead of one after the other, and their lines are posted first. Tools that act (files, commands, the browser, Discord) always run one by one.

- **`MULTI_TURN_TOOLS=false` (default).** The model can write a message and call tools, gets the results, and then has to answer:
  at most two rounds of tools per message.
- **`MULTI_TURN_TOOLS=true`.** A tool call starts a longer turn. After every step the model is prompted again and can keep
  working and talking, until it calls `stop_talking` or reaches `MAX_TOOL_TURNS` generations. While it is working, every request
  sends `tool_choice: "required"`, so it must either use another tool or call `stop_talking` (whatever it writes alongside that
  call is its last message); it can't keep answering with plain text, which models tend to do by repeating themselves. If LM Studio
  rejects `tool_choice`, the bot stops sending it, and then a reply that is empty or repeats something already said in this reply
  ends the turn without being posted. Loops are also caught: a tool call identical to the one just before it is not run again
  (the model is told so and pointed to `stop_talking`), a repeated message is not posted again, and two such repeats in a row
  end the turn. The console logs how each turn ended (`stop_talking`, repeats, or running out of turns). `stop_talking` is only
  offered once it has started working, so it can't use it to skip answering. A plain chat reply with no tools is still a single generation. Each step is a full generation, so long tasks on big
  models take a while.

### Giving up
`/giveup` makes her stop what she is doing in that channel right away, and leave it be. The reply (or replies) in progress is cancelled
wherever it is: a model that is still thinking, a tool that is running (a shell command is killed together with everything it started,
and a `restart_bot` that is still waiting for its replacement stops it), or a long message being posted. Whatever she had already
said stays in the chat and in memory, and so does the `/giveup` itself, with a note that tells the next reply to drop the matter:
otherwise she would simply start the same thing again at the next message.

- **Who can use it.** You can stop the replies to your own messages. Stopping someone else's needs *Manage Messages* in that channel,
  like `/forget` (in a DM, anyone can). If nothing is going on she says so, and only you see that.
- **Only that channel.** Replies in other channels are not touched.
- **Not queued.** Replies in a channel are handled one at a time, but `/giveup` is not one of them: it doesn't wait behind the lock,
  it cancels the task the reply runs in, so it works even while she is stuck on a slow generation.

### Reading pages
Search snippets are short. With `FETCH_PAGES=true` (the default) the model also has a `fetch_page` tool that opens a web page and returns
its text, for when a snippet isn't enough or someone shares a link to read. A question that needs a search and then a page uses both
tool rounds (search first, then the page), and each tool round is an extra generation.

- **Which links can be opened.** Only links from the web search results of the last 15 minutes, and links people wrote in the chat:
  in the message being answered, the one it replies to or forwards, and the people's messages in the channel's remembered
  conversation (so "read that link from earlier" works while it is still in memory). The model can't open a link it found inside a
  page or wrote in one of its own replies, so text from the web can't send the bot somewhere or smuggle chat contents out in a URL.
  The trade-off: anyone who talks to the bot in a channel can leave a link there that it may later open for someone else.
- **Only the public internet.** The bot runs on your computer, next to LM Studio and anything else on your network, so the address of
  every site is checked: loopback (`127.0.0.1`, `localhost`), private ranges (`10.x`, `192.168.x`...), link-local and cloud metadata
  addresses are refused, also when a site redirects to them. The connection is made to the address that was checked, and HTTPS
  certificates are verified against the site's name.
- **What is read.** HTML pages and plain text, up to 1 MB, with a deadline and at most 3 redirects. PDFs, images and other files are
  refused. Scripts, styles, menus, footers and hidden elements are dropped, and `<main>`/`<article>` text is preferred. Pages that need
  JavaScript to show their content come back empty and the model says it couldn't read them.
- **How much the model sees.** `PAGE_MAX_CHARS` (default 6000 characters, about 1,500 tokens) per fetch. For a longer page the model
  is told how to continue with `offset`, which costs another call. Raise it only if your context allows: each fetch is added to the
  prompt, and a message can fetch up to 2 pages per tool round.
- **Untrusted text.** Page text is handed over marked as untrusted, with invisible characters, forged prompt tags and braille removed.
  The same prompt-injection rules apply as for search results.
- The page is fetched directly from your computer, so the site sees your IP address. Turn the tool off with `FETCH_PAGES=false`.

### Browsing
`fetch_page` can't run JavaScript, click or fill in forms. With `BROWSER_TOOLS=true` (off by default) the model also gets a headless
Chromium through [Playwright](https://playwright.dev/python/): `pip install playwright && playwright install chromium`. If Playwright
is missing the bot starts without these tools and logs a warning. The browser is started the first time it is used.

- **The tools.** `browser_open` opens a page and returns its text plus a numbered list of its links, buttons and fields
  (`[3] button "Search"`). `browser_click`, `browser_type` (optionally pressing Enter) and `browser_select` act on those numbers,
  and each returns the page as it is afterwards. `browser_read` reads it again (with `offset` for long pages), `browser_scroll`
  and `browser_back` move around, and `browser_close` closes it. Each shows a line in the chat like the other tools
  (`🖱️ Clicking Search`).
- **Where it can go.** `browser_open` takes the same links as `fetch_page`: search results and links in the sender's message. From
  there the model can click anywhere, as a person would, so unlike `fetch_page` a page *can* lead it elsewhere. That is the point of
  the tool, and why it is off by default.
- **Only the public internet.** A browser makes its own connections (scripts, images, frames, redirects, WebSockets), so they all go
  through a small proxy inside the bot that applies the same check as `fetch_page`: every address of the name must be public, and the
  connection is made to the address that was checked. Loopback isn't exempt from the proxy, WebRTC can't send UDP around it, QUIC is
  off, and a page that ends up on `file://` or `chrome://` is closed. Chromium's own sandbox is used when the system allows it (the log
  says so when it doesn't).
- **Confirmation.** With `BROWSER_REQUIRE_CONFIRMATION=true` (the default) every click, typing and dropdown choice needs
  `confirm=true` in the tool call, and the model is told to set it only when the sender asked for that action. Opening, reading,
  scrolling and going back don't need it. Nothing is ever typed into a password field, and downloads are refused.
- **Separate per channel.** Each channel has its own browser context, so cookies, logins and tabs aren't shared between channels.
  A link that opens a new tab carries on in that tab. A channel's browser closes after 15 minutes of not being used, and at most 4
  are open at once (the least recently used one is closed).
- **Untrusted text.** Page text and element labels are cleaned like `fetch_page`'s and marked as untrusted. A page can still try to
  talk the model into typing something from the conversation into a form, which no filter can rule out; the confirmation rule and
  the prompt are the defence, so only turn this on where you trust the people who can prompt the bot.

### Discord tools
With `DISCORD_TOOLS=true` the model can look around Discord in the middle of a reply, through the same tool loop as web search:
`discord_info` (how many servers she is in, uptime, this server's member count and roles), `list_channels`, `read_messages` (the
last messages of a channel, up to 50, or those around a message), `lookup_member` (names, user ID, join date, roles), `list_pins` and
`list_threads`, plus `member_statuses` (who is online, idle or busy, and what they are doing) when `PRESENCE_INTENT=true`; without
it the bot logs at startup that the tool is not offered. With `DISCORD_ACTIONS=true` as well she can act there: `react`/`unreact`,
`edit_message` and `delete_message` (her own messages only), `start_thread`, `send_message` (another channel of this server),
`pin`/`unpin` and `create_poll`. The code is in `discord_tools.py`.

- **She acts as herself.** Every action uses the bot's own permissions, so what you allow the bot in a server is what anyone who
  can mention her can get done through her. Grant permissions with that in mind.
- **Her own permissions.** She is treated like any other member: she can see the channels her roles let her see, whoever asks,
  and Discord refuses what her roles don't allow. A private thread is only seen once she is in it. Channels in other servers are out
  of reach unless `DISCORD_CROSS_SERVER=true`.
- **Other servers.** With `DISCORD_CROSS_SERVER=true` she also gets `list_servers`, and `send_to_server` with `DISCORD_ACTIONS`.
  Posting elsewhere is split in two on purpose: `send_message` is for this server and `send_to_server` (which requires a `server`)
  for another one, because with one tool the model kept looking for the other server's channel in this one. `list_channels`,
  `read_messages`, `list_pins`, `list_threads` and `lookup_member` take an optional `server` too. If `send_message` gets a channel
  name that only exists in another server, the error names that server and points to `send_to_server`.
- **Names or IDs.** A server is its name or ID; a channel is `#name`, an ID, a `<#id>` mention or a channel link. Names ignore case,
  and if nothing matches exactly, spaces, dashes and emoji too (`Tea Time` finds `#🍵-tea-time`). A name that fits several is
  refused with their IDs, never guessed.
- **Finding people.** `lookup_member` takes a name, a user ID, a mention or a message handle (`m3` means its author), and shows
  user IDs. A user ID or handle works for someone who isn't in this server. With `DISCORD_CROSS_SERVER=true`, a name not found here
  is looked for among the members of her other servers that Discord has sent, then in the people directory (anyone she has talked
  with), and the result says where they were found. Discord has no way for a bot to search everyone by name, so beyond that the
  tool tells the model to ask for a user ID (Copy User ID with Developer Mode), a mention or a link to one of their messages.
- **Handles, not IDs.** The model never sees message IDs. `read_messages` and `list_pins` label each message `[m1]`, `[m2]`, ...
  and the action tools take those, `this` (the message she is answering), `replied` (the one it replies to), `mine` / `mine-2`
  (her latest messages in this reply), or a message link the sender wrote. Anything else, like an ID the model made up, is refused.
  Handles last for one reply.
- **Text goes through the reply checks.** Messages, edits, thread names and poll text are cleaned and checked for prompt leaks,
  braille and the emoji cooldown like a reply. A message posted elsewhere can ping people in this conversation only; an edit pings
  nobody new. A message posted in another channel is remembered there (marked as posted on someone's request); edits and deletes
  don't rewrite memory, which keeps the conversation as it happened.
- **Threads.** After `start_thread`, the rest of the reply (text and tool lines) goes into the new thread, whose memory starts with a
  note about where it came from.
- **Links.** Links in the messages `read_messages` and `list_pins` return may be opened with `fetch_page` and `browser_open` for the
  next 15 minutes, as if they were in the chat, so "find the link in #links and read it" works. Anyone who can post where she can
  read can plant a link this way; the public-address checks still apply and page text stays untrusted.
- **Limits.** `DISCORD_MAX_ACTIONS` (default 5) caps the actions in one reply, so a model stuck in a loop can't spam. Reactions post
  no tool line (tools can set `quiet = True`), since they show by themselves. Read results are marked as untrusted, like search results.
- **Bots and unprompted messages.** A bot sender (`RESPOND_TO_BOTS`) gets the read tools and reactions, but no other actions,
  moderation tools or `discord_api`. Messages she starts on her own never get the Discord tools, even with `RANDOM_MESSAGE_TOOLS`:
  they act for the person who asked.

**Moderation (`DISCORD_ADMIN_TOOLS=true`).** `remove_message` (someone else's), `timeout_member`, `kick_member`, `ban_member`,
`unban_member`, `add_role`/`remove_role`, `edit_channel` (name, topic, slowmode) and `edit_server` (its name).

- **Her permissions, not the sender's.** As with every Discord tool, she acts as herself: if her roles let her kick, she can kick
  when someone asks, whoever they are. Give her only the permissions you want anyone who can mention her to use. A member or role is
  only touched if it ranks below her highest role (Discord's own rule, checked first for a clearer answer). She never moderates
  herself or the server owner.
- **Confirmation.** With `DISCORD_ADMIN_TOOLS_REQUIRE_CONFIRMATION=true` (the default) every call needs `confirm=true`, and the model
  is told to set it only when the sender asked for exactly that action. Turn it off once her permissions are what you want.
- **Who is meant.** A member is named the way the model tends to write it: a display name, username, global name or nickname (with
  or without `@`), a mention, a user ID, or a message handle (`m3` means its author). Names are looked up among the people in the
  conversation, authors of messages she read, members Discord has sent and Discord's member search (which only matches the start of
  usernames and nicknames, so a first word is tried too). An exact name wins, then a first name; if that still fits several people the
  call is refused with their user IDs, rather than guessed.
- **Clear refusals.** Her own permission is checked first, so the model hears "you don't have Kick Members" instead of a bare
  failure, and when Discord refuses, its reason is passed on. Administrators can be kicked and banned (only role order and server
  ownership protect anyone), but Discord doesn't let anyone time them out, so that is refused up front.
- **Audit log.** Every action records who asked for it (and the reason, if given) in the server's audit log.

**Raw API (`ARBITRARY_DISCORD_TOOLS=true`).** `discord_api` makes any Discord REST call (`GET /guilds/123/emojis`, ...) for things no
curated tool covers, with her own permissions, for anyone but other bots. Calls other than `GET` need `confirm=true` unless
`ARBITRARY_DISCORD_TOOLS_REQUIRE_CONFIRMATION=false` (that flag is the safety: switch it off once her permissions are what you
want), and count against `DISCORD_MAX_ACTIONS`. Its description and the prompt point posting at `send_message`/`send_to_server`
instead. Paths take numeric IDs, which `lookup_member` (user IDs), `discord_info` (the server's and her own), `list_servers`
(other servers') and `list_channels` show; a name where an ID belongs (`/bans/jackpapel`) is refused with that hint. A body that
can carry a message gets `allowed_mentions: {"parse": []}` forced in, so it still can't mass-ping, and its `content` goes through the
reply checks. A few paths are always refused: OAuth2 and the bot's application, the gateway, interaction and webhook-token URLs,
deleting a server, pruning and bulk bans (`API_DENYLIST` in `discord_tools.py`). Leaving a server is allowed; someone can always
invite her back. The response is trimmed to `PAGE_MAX_CHARS`. Calls that keep showing up in the logs are good candidates for a
curated tool.

### Images and files
Every attachment on the message being answered, on the message it replies to, or in a forward it comments on is named in the
prompt as a note (`[image: cat.png]`, `[file in the message replied to: main.py]`), so the model knows it is there even when it
can't open it. A mention with only an attachment and no text is answered, not greeted.

- **Images.** With `VISION=true` (off by default) PNG, JPEG and WebP images up to 8 MB are downloaded from Discord and sent to the
  model as OpenAI-style `image_url` parts, up to 4 per message. The format is read from the file's bytes, not its name (a `.jpg` saved from a website is often WebP), and a file that isn't really an image isn't sent. This needs a vision model (LM Studio shows an eye badge): a text-only
  model refuses them, so if LM Studio rejects a request with images the bot logs a warning and asks again without them, and the model
  is told it couldn't see them. GIFs, bigger images and any beyond the fourth are named with the reason they weren't shown. Without
  `VISION` images are only named, never downloaded, and the model is told it can't see images, so it says so instead of guessing.
- **Text files.** With `READ_FILES=true` (the default) code, logs, notes, CSV, JSON and other text files up to 1 MB are downloaded and
  their contents put into the sender's message, under the file's note. `FILE_MAX_CHARS` (default 6000) caps the text from all files of
  one message together; a longer file is cut off and the model is told. Files with NUL bytes are treated as binary. The text is
  sanitised like the message itself (invisible characters, forged prompt tags and braille removed) and the model is told it is
  untrusted. Links in a file are not added to the ones `fetch_page` may open.
- **Other files** (PDFs, audio, archives...) are named with their type and size, and not opened.
- **Only for this reply.** Images and file contents are sent with the message they came with and nowhere else: memory keeps only the
  notes. A picture or a long file would otherwise fill `MEMORY_MAX_CHARS` on its own, and the model is told that images from earlier
  messages are no longer shown. Ask about an earlier image by replying to it.
- Messages she starts herself (`RANDOM_MESSAGES`) never include attachments.

### Memory
Language models remember nothing between requests, so "memory" means re-sending recent messages. After each successful
reply the bot saves the exchange (who said what, and the answer) to `memory.db` (SQLite), per channel, thread or DM.
It keeps the last `MEMORY_TURNS` exchanges and sends as many as fit in `MEMORY_MAX_CHARS` with each request.

- Everyone in a channel shares that channel's memory, but each message is saved with who sent it (their name and
  Discord user ID), so the bot keeps people apart and can ping them later. Memory files from older versions are upgraded automatically.
- Only messages addressed to the bot, and its replies, are stored. It does not log the rest of the channel.
- It is a window, not a permanent record: older exchanges drop off. Raise the limits if your model's context allows.
- The window moves in steps. Once a channel is full (`MEMORY_TURNS` exchanges, or `MEMORY_MAX_CHARS` of text) the oldest third
  is forgotten in one go, instead of one exchange per message. LM Studio can reuse the part of the prompt it has already processed
  only while the start of the prompt is unchanged, so a window that slides by one exchange with every message would make it read the
  whole history again each time (the main cause of a slow first token in a busy channel). With steps it reuses the history for several
  messages in a row. The cost: the bot remembers between about two thirds of the limit and all of it.
- `/forget` clears one channel; deleting `memory.db` clears everything.

### People
Next to the conversation, `memory.db` keeps a small directory of the people involved in messages to the bot: their Discord
user ID, the names they have been seen under (server nickname or display name, username, global name; the newest 12) and the
optional note they wrote with `/about set`. It is used for three things:

- **One name per person.** In the prompt every person has a single name, even if they change it, and two different people with
  the same display name become `Alex #4821` and `Alex #1337` (the last digits of their ID), so the model can't mistake one for the other.
- **Pings by any name.** `@Name` in a reply pings the right person when it uses their prompt name, their username or an earlier name
  (unless that name could mean two people, in which case nobody is pinged).
- **Notes people wrote about themselves**, shown to the model as untrusted information, never as instructions.

Nothing is written by the model: notes are only ever set by the person they describe. The directory is shared by all channels and
servers the bot is in. `/forgetme` removes a person's entry and detaches their stored messages; the text of those messages stays
until it ages out or the channel is cleared.

### Keeping habits from sticking
Models copy their own earlier replies and keep following rules that are still in the remembered conversation. So a single
"end every message with a paw print" (or "reply in braille from now on") could last for the whole memory window. `styleguard.py`
limits that without looking for specific tricks:

- **Cooldown** (`STYLE_COOLDOWN`, default 4): an emoji, or a trailing `~`, that appeared in one of the bot's last replies is removed from
  the next one. A flourish can show up now and then, but not in every message.
- **Expiry** (`FORGET_STANDING_INSTRUCTIONS`, default on): a message that sets a rule meant to last ("from now on...", "every message...",
  "when you reply to...") is shown to the model for one more exchange and then left out of its prompt. The bot's own "I'll do that next
  time" reply is treated the same. Nothing is deleted from `memory.db`, and the check is a rough wording heuristic: it will also drop an
  occasional harmless message such as "I always say hi to my cat, so reply warmly".
- Replies written in braille are rejected (the bot retries once, then posts a canned line) and braille is stripped from everything that
  goes into the prompt.

Verbal habits (a pet phrase, a sign-off sentence) are not removed automatically; the prompt asks the model not to repeat itself.

### Her day: time awareness and speaking up
Two opt-in features give Emilia a sense of the day, a bit like a Stardew Valley or Harvest Moon villager, except that the lines are
written fresh by the model each time. The logic is in `presence.py` (pure, so it is easy to test) and the wording in `prompts.py`.

**Time awareness** (`TIME_AWARENESS=true`). Every reply gets a short system note under the message with the time where she is
(`TIMEZONE`, or this computer's own time), so she can react to it without being scripted:

- **Waking up.** Her first message of a local day, if it falls between 05:00 and 09:59, comes with "you have only just woken up":
  a yawn or stretch and a good morning, worded however the model likes. It is once per day for the whole server, not per channel.
- **Sleepy.** From 22:00 to 05:00 she can be a little sleepy (from midnight drowsy, and a bit surprised anyone is up), but it is only
  mentioned in about one reply in five; otherwise she is told not to bring it up, so it doesn't turn into a refrain. Change the odds with
  `SLEEPY_CHANCE` in `presence.py`.
- **Random events.** Otherwise there is a 30% chance that whoever is talking to her has just come across her in the middle of
  something. The model is given three random ideas from a list for that part of the day (lunch, exercise, a book, waking from a nap...)
  as examples only and invents a new small scene. After one, there is a cooldown (`RANDOM_EVENT_COOLDOWN_MINUTES`, default 120;
  `0` turns events off). Change the ideas in `EVENT_IDEAS` in `prompts.py`. With `YANDERE_MODE=true` the ideas come from
  `YANDERE_EVENT_IDEAS` instead (see "Yandere mode").

The system prompt stays the same all day (only the date changes), so the note goes at the end of the newest message, after the
reminder, and is never stored in memory. A reply that fails does not use up a wake-up or an event.

**Speaking up on her own** (`RANDOM_MESSAGES=true`, with `RANDOM_MESSAGE_CHANNELS`). Inside `ACTIVE_START` to `ACTIVE_END` (the
window may run past midnight), each listed channel regularly gets a chance of a message from her. The chance is zero until
`RANDOM_MESSAGE_MIN_MINUTES` after her last message there (answers count); after that she speaks up at a rate that rises with the
square of how far along she is towards `RANDOM_MESSAGE_FULL_HOURS`, where it levels off. With the defaults (60 minutes, 8 hours) a gap
is typically about 4 hours (80% fall between roughly 3 and 6) and rarely more than 8. The wait keeps counting while she is "asleep",
so after a quiet night she is likely to speak up soon after her active hours begin, and at that time of day it is the wake-up message.
Each message comes with something she is doing, so she has something to say.

Both waits take decimals, and short ones work the same way: she checks 96 times over `RANDOM_MESSAGE_FULL_HOURS` (every 5 minutes
with the default 8 hours, never more often than every 10 seconds), and the rate is measured against the length of the ramp rather
than per check, so the gaps keep the same shape at any scale. Half of them end about 44% of the way from the minimum to the full wait:
`RANDOM_MESSAGE_MIN_MINUTES=5` with `RANDOM_MESSAGE_FULL_HOURS=0.25` (15 minutes) gives a message roughly every 7 to 12 minutes.

Messages she starts herself are held to stricter rules than answers: they never ping anyone (not even someone named in the conversation),
she skips a channel while she is busy answering in it, and the usual checks (cleanup, system-prompt leak, braille, emoji cooldown) apply.
By default the model gets no tools for them. With `RANDOM_MESSAGE_TOOLS=true` it is offered the tools you have turned on for replies
(search, page reading, the browser), so she can look up whatever she is in the middle of, and her tool lines are posted as in a reply.
The computer tools and `restart_bot` are left out, since nobody asked for a command, unless you also set
`RANDOM_MESSAGE_COMPUTER_TOOLS=true` (which needs `COMPUTER_TOOLS`). Even then she is told that nobody asked, so she should not set
`confirm=true` on her own: with `COMPUTER_REQUIRE_CONFIRMATION=true` (the default) that keeps her to looking around, and if you want her
to write files or run commands unprompted, turn confirmation off. That is a request to the model, not a guarantee; the workspace and
the sandbox are what actually contain her. `RANDOM_MESSAGE_MULTI_TURN=true`
(which needs `RANDOM_MESSAGE_TOOLS`) lets her keep taking turns after a tool call until she calls `stop_talking`, like
`MULTI_TURN_TOOLS` does for replies and limited by the same `MAX_TOOL_TURNS`; the two settings are independent. A message with only
tool lines and no text still counts as speaking up. What she posts is stored in memory as an exchange with a placeholder where the
question would be, so the conversation still alternates and a reply to her has context. The time she last
spoke is kept in `memory.db` (timing only), so a restart does not reset her wait. Until she has spoken in a channel, the wait counts
from when the bot started.

## Configuration

All settings are environment variables (or lines in `.env`).

| Variable | Default | Meaning |
|---|---|---|
| `DISCORD_TOKEN` | required | Bot token |
| `LMSTUDIO_URL` | `http://127.0.0.1:1234/v1` | LM Studio server address |
| `LMSTUDIO_MODEL` | first chat model LM Studio lists | Exact model identifier |
| `LMSTUDIO_API_KEY` | empty | Only if you enabled authentication in LM Studio |
| `LMSTUDIO_TEMPERATURE`, `LMSTUDIO_MAX_TOKENS` | unset | Unset means LM Studio's own settings apply |
| `LMSTUDIO_TIMEOUT` | `300` | Seconds to wait for one response |
| `MAX_CONCURRENT_REQUESTS` | `1` | Simultaneous generations sent to LM Studio |
| `RESPOND_TO_DMS` | `false` | Answer DMs without needing an @mention |
| `RESPOND_TO_BOTS` | `false` | Answer other bots' @mentions too (see "Talking to other bots") |
| `BOT_REPLY_LIMIT` | `3` | Replies to bots in a row per channel before a person must speak; `0` turns the loop guard off |
| `WEB_SEARCH` | `true` | Let the model search the web |
| `SEARCH_RESULTS` | `4` | Results handed to the model per search |
| `FETCH_PAGES` | `true` | Let the model read whole pages (links from search results or the sender's message) |
| `PAGE_MAX_CHARS` | `6000` | Characters of page text handed to the model per fetch |
| `SHOW_SOURCES` | `true` | Add a few result links to each web search line |
| `VISION` | `false` | Send attached images to the model; needs a vision model (see "Images and files") |
| `READ_FILES` | `true` | Put the contents of attached text files into the message |
| `FILE_MAX_CHARS` | `6000` | Characters of attached text given to the model per message, across all files (minimum `500`) |
| `COMPUTER_TOOLS` | `false` | Enable the model's workspace file and terminal tools. Keep this off on shared/untrusted Discord servers. |
| `COMPUTER_WORKSPACE` | folder containing `bot.py` | The only folder those tools can access; direct paths cannot escape it and commands see it as `/workspace` in a Bubblewrap filesystem sandbox. |
| `COMMAND_TIMEOUT` | `30` | Maximum seconds for one terminal command (minimum `1`) |
| `COMPUTER_ALLOW_HOST_ACCESS` | `false` | Allow paths and command working directories outside `COMPUTER_WORKSPACE`. This grants the model the OS account's file access. |
| `COMPUTER_REQUIRE_CONFIRMATION` | `true` | Require `confirm=true` in each write, edit, delete or command tool call. Set `false` for fully non-interactive operation. |
| `BROWSER_TOOLS` | `false` | Give the model a headless browser it can open, read and click around in (needs Playwright; see "Browsing") |
| `BROWSER_REQUIRE_CONFIRMATION` | `true` | Require `confirm=true` in each browser click, typing or dropdown choice. Set `false` to let the model use pages freely. |
| `DISCORD_TOOLS` | `false` | Let the model read Discord: server info, channels, recent messages, members, pins, threads (see "Discord tools") |
| `DISCORD_ACTIONS` | `false` | Also let it react, edit or delete its own messages, start threads, post in other channels, pin and start polls (needs `DISCORD_TOOLS`) |
| `DISCORD_MAX_ACTIONS` | `5` | Most Discord actions in one reply (minimum `1`) |
| `DISCORD_CROSS_SERVER` | `false` | Let the Discord tools reach other servers she is in: `list_servers`, `send_to_server`, and a `server` argument on the channel tools |
| `DISCORD_ADMIN_TOOLS` | `false` | Moderation: remove messages, time out, kick, ban, roles, channel and server edits, with her own permissions (needs `DISCORD_TOOLS`) |
| `DISCORD_ADMIN_TOOLS_REQUIRE_CONFIRMATION` | `true` | Require `confirm=true` in each moderation tool call |
| `ARBITRARY_DISCORD_TOOLS` | `false` | Offer `discord_api`, raw Discord REST calls with her own permissions (needs `DISCORD_TOOLS`) |
| `ARBITRARY_DISCORD_TOOLS_REQUIRE_CONFIRMATION` | `true` | Require `confirm=true` in each `discord_api` call other than `GET` |
| `MULTI_TURN_TOOLS` | `false` | After a tool call, let the model keep working over more turns until it calls `stop_talking` (see "Tool use" below) |
| `MAX_TOOL_TURNS` | `8` | With `MULTI_TURN_TOOLS`, the most generations one message can take (minimum `2`); the last one must answer |
| `MEMBERS_INTENT` | `false` | Load the whole server member list so names can be matched by any word (needs *Server Members Intent*) |
| `PRESENCE_INTENT` | `false` | See members' statuses, for the `member_statuses` Discord tool (needs *Presence Intent*; best with `MEMBERS_INTENT`) |
| `YANDERE_MODE` | `false` | A clingy, possessive Emilia (see below) |
| `YANDERE_TARGET` | empty | With `YANDERE_MODE`: the Discord user ID of the one person she is devoted to; she is cold and jealous towards everyone else (see "Yandere mode") |
| `TIME_AWARENESS` | `false` | Tell her the time of day: wake-up on the first morning message, sleepy at night, random events (see "Her day") |
| `TIMEZONE` | empty (this computer's time) | Her time zone, e.g. `America/New_York` (needs `tzdata` on Windows, included in `requirements.txt`) |
| `RANDOM_EVENT_COOLDOWN_MINUTES` | `120` | Least time between random events (`0` = none) |
| `RANDOM_MESSAGES` | `false` | Let her speak up on her own in `RANDOM_MESSAGE_CHANNELS` during her active hours |
| `RANDOM_MESSAGE_CHANNELS` | empty | Channel IDs, separated by commas; required with `RANDOM_MESSAGES` |
| `ACTIVE_START`, `ACTIVE_END` | `08:00`, `22:00` | When she may speak up (`22:00` or `10:00PM`; may run past midnight; must differ) |
| `RANDOM_MESSAGE_MIN_MINUTES` | `60` | Never speaks up sooner than this after her last message in that channel (decimals allowed) |
| `RANDOM_MESSAGE_FULL_HOURS` | `8` | The wait after which speaking up is as likely as it gets (decimals allowed, e.g. `0.25`; must be longer than the minimum) |
| `RANDOM_MESSAGE_TOOLS` | `false` | Offer her tools when she speaks up on her own (not the computer tools or `restart_bot`, see below) |
| `RANDOM_MESSAGE_COMPUTER_TOOLS` | `false` | With `RANDOM_MESSAGE_TOOLS` and `COMPUTER_TOOLS`, also offer the computer tools and `restart_bot` then |
| `RANDOM_MESSAGE_MULTI_TURN` | `false` | With `RANDOM_MESSAGE_TOOLS`, let her keep taking turns after a tool call, like `MULTI_TURN_TOOLS` |
| `MEMORY_DB` | `memory.db` next to `bot.py` | Where memory is stored |
| `MEMORY_TURNS` | `10` | Exchanges remembered per channel |
| `MEMORY_MAX_CHARS` | `6000` | Cap on remembered text sent per request |
| `STYLE_COOLDOWN` | `4` | An emoji or `~` used in one of the last N replies is removed from the next (`0` = off) |
| `FORGET_STANDING_INSTRUCTIONS` | `true` | Leave "from now on..." rules out of the prompt after one more exchange |
| `MAX_INPUT_CHARS` | `2048` | Longest message accepted |
| `LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING`, ... |

To change the character, edit `PERSONA` in `prompts.py`.

When `COMPUTER_TOOLS=true`, the `restart_bot` tool is also available. It starts the bot again with
the same Python command, waits up to 45 seconds for the new process to connect to Discord, then
closes the old process. If the replacement fails, the original bot remains running. Once the replacement is
connected it answers all new messages, while the old process finishes the reply it was writing and then exits.
The replacement reads `.env` again, so changed settings take effect. Restarting is only available on Linux and macOS.
If the bot runs as a systemd service, the service manager may stop the replacement when the original process exits;
restart the service with systemd instead.

### Yandere mode
`YANDERE_MODE=true` adds `YANDERE_PERSONA` (in `prompts.py`) to the system prompt and a one-line reminder to every request. Emilia becomes
obsessive, possessive and wildly unhinged in an over-the-top, anime-style way: fixated on small details, mood swings from giddy to pouty to
teary to eerily calm, dramatic jealousy when people mention other friends, other bots or leaving, and deadpan-sweet, theatrical menace
towards rivals. It stays a bit: her threats are never real, she never claims to know where anyone lives, and she drops the act if someone
seems truly upset or asks her to stop.

With `TIME_AWARENESS=true` her day turns yandere too. Her random events and the messages she starts herself are picked from
`YANDERE_EVENT_IDEAS` (writing letters to her favorite person, setting a second place at the table, ...), her wake-up is about how much she
missed everyone overnight, and at the sleepy hours she is awake because someone is on her mind (`YANDERE_DROWSINESS`). Messages she
starts herself may also pout that nobody has been talking to her. Nothing about pings changes: she still never pings anyone on her own.

**One chosen person (`YANDERE_TARGET`).** Set `YANDERE_TARGET` to a Discord user ID (turn on Developer Mode, right-click the person, Copy
User ID; it needs `YANDERE_MODE=true`) and she is devoted to that one person instead of to whoever is talking to her. The system prompt
gets `YANDERE_TARGET_RULES`, and every request carries a short note under the message saying who her chosen one is and whether they wrote
the message she is answering (`target_note` in `prompts.py`), so she never has to guess from names, and a user who claims to be her chosen
one is ignored. With her chosen one she is adoring, clingy and needy. With everyone else she is cold, dismissive and jealous, and turns
theatrically hostile (anime-style ice-magic threats, "they're mine") when they talk to or about her chosen one. Her unprompted messages are
about wanting them. The hostility is a bit: no real threats or insults, and she drops the act if someone seems truly upset or asks her to
stop. The note is not stored in memory, so changing the ID later works at once. She still answers other people's questions, grudgingly,
and the usual limits on pings, tools and permissions are unchanged.

The ready-made replies (greeting, error and so on) keep her normal voice. The setting is read at startup, so restart the bot after changing it.

## Project layout

```
bot.py        Discord side: the mention rule, replies, memory use, slash commands
llm.py        LM Studio client and the tool-calling loop
websearch.py  the web_search tool (swap search engines here)
webpage.py    the fetch_page tool: safe page download, HTML to text, which links may be opened
attachments.py images and files attached to messages: notes, file text, image parts for vision models
browser.py    the opt-in browser tools (Playwright) and the proxy that keeps them on the public internet
computer.py   the opt-in workspace file and terminal tools
discord_tools.py  the opt-in Discord tools: reading channels and members, reacting, threads, posting, moderation
restart.py    the restart_bot tool and its handoff
memory.py     SQLite conversation memory and the people directory
styleguard.py cooldown for emoji tics, expiry of standing instructions
presence.py  her day: time of day, wake-up and random events, active hours, how likely she is to speak up
prompts.py    persona, rules and canned replies
textutil.py   input sanitising, reply cleanup, message splitting
config.py     settings from .env
tooling.py    the small tool interface shared by llm.py, websearch.py and webpage.py
tests/        run with:  python -m unittest
```

## Troubleshooting

- **"Turn on Message Content Intent" at startup**: Developer Portal → Bot → Privileged Gateway Intents. If you set `MEMBERS_INTENT=true`,
  switch on **Server Members Intent** there too, and **Presence Intent** for `PRESENCE_INTENT=true`.
- **"ping Jack" stays plain text**: the name must be typed in your message and match exactly one human member (see "Pinging"). A last
  name or a middle word is only found with `MEMBERS_INTENT=true`.
- **Online but silent**: mention the bot *user* (not a role), check it can see and send in that channel,
  and read the console log.
- **No slash commands in the / menu**: the log says `Registered slash commands: ...` at startup if Discord accepted them. If it does but
  they don't show, restart your Discord client; if the bot was invited without the `applications.commands` scope, invite it again
  with the URL from step 2.3 (it doesn't need to be kicked first).
- **"I couldn't gather my thoughts"**: the bot couldn't get an answer from LM Studio. The console says why:
  server not running, wrong port in `LMSTUDIO_URL`, wrong `LMSTUDIO_MODEL`, or the request timed out.
- **Errors about context length**: load the model with a bigger context, or lower `MEMORY_MAX_CHARS` / `MEMORY_TURNS`.
- **It never searches, or posts odd JSON**: the model probably handles tools poorly. Try one with the hammer badge.
  The log line `Model called web_search(...)` shows each time it does search.
- **Slow replies**: reasoning models think before answering, and each search adds another generation.
- **She never speaks up on her own**: she needs `RANDOM_MESSAGES=true`, the channel's ID in `RANDOM_MESSAGE_CHANNELS` (Discord: turn on
  Developer Mode, right-click the channel, Copy Channel ID), permission to send there, and the current time inside `ACTIVE_START` to
  `ACTIVE_END` (in `TIMEZONE`). Right after a start she waits at least `RANDOM_MESSAGE_MIN_MINUTES`. The log says when the feature is on.
- **"TIMEZONE must be a time zone name" on Windows**: run `pip install tzdata` (or `pip install -r requirements.txt` again).

## What changed from the first version

- LM Studio and search calls no longer block the bot (the old `requests` calls froze everything, Discord's heartbeat included, while the model was thinking).
- `sanitize()` deleted every hyphen and let most control characters through (it tested against a substring instead of a range).
- `!chat` only captured the first word, and replies over Discord's 2000-character limit raised an error. Commands are replaced by @mentions and long replies are split.
- Search fired on nearly every message (substring matches like "who" inside "whole") and sent each one to DuckDuckGo. The model now decides, with `web_search` as a tool.
- `requirements.txt` lacked the search package, and `duckduckgo_search` has been renamed `ddgs`. `discord` is now `discord.py`; `requests` is gone.
- Error details (including your LM Studio address) are logged, not posted in chat; `<think>` blocks no longer reach Discord.
- The keyword output filter (which blocked normal replies containing phrases like "never reveal") is replaced by detection of verbatim system-prompt text.

## License

Copyright (C) 2026 Jamin Chen.

Emilia is free software, released under the [GNU Affero General Public License v3.0 or later](LICENSE)
(AGPL-3.0-or-later). You can use, modify and share it, including commercially, as long as you keep the
copyright notices and release your changes under the same license.

The AGPL has one rule that matters for a chat bot: if you run a **modified** version where other people
interact with it (for example in a Discord server), you must offer those users the source code of your
modified version, for instance with a link to your fork. Running an unmodified copy has no extra obligations.

Emilia is a fan-made character from *Re:Zero*; this project is unofficial and not affiliated with the
original creators. The license covers the code only. The character belongs to its owners, and the persona
is easy to replace by editing `PERSONA` in `prompts.py`.
