# Unbound — roadmap

> A bird's-eye plan from the first usable version to the full addon. It names stages,
> their deliverables and the in-game gate that closes each one. It's deliberately not a
> spec: details are settled when a stage starts, and new findings may reorder, cut or
> add stages. Facts about the client live in [forever-api.md](forever-api.md), the
> in-game checks in [client-checks.md](client-checks.md), and the project rules in
> [copilot-instructions.md](../.github/copilot-instructions.md).

## How we work through it

- **One feature per stage.** Build it (tests first for pure logic), then someone uses
  it in game. A manual gate confirms it, written as a new section in client-checks.md
  when the stage is built. Then we decide: next stage, adjust, cut or add.
- **Gates come before stages that rely on them.** A stage that needs in-game
  confirmation doesn't start until the gate before it has passed or been explicitly
  deferred.
- **The order after 1.0 is a proposal.** What daily use shows decides it.
- **Bookkeeping.** A shipped stage gets a `> ✅ **Completed <date>.** Divergences from
the text above:` note. A stage shipped with parts left over gets a `⏳ Partial` block
  that lists the deferred parts and where they land. No test counts or other live
  status here.
- **Versions** follow the TOC `## Version`. The 0.x stages lead to the first release,
  1.0; each 1.x stage adds one feature. Numbers may shift as stages are cut or added.

## Promises that hold in every stage

From the first version that sends anything:

- **No lost text.** A post Unbound can't send in full stays recoverable. Refused or
  unconfirmed chunks are reported, never silently dropped.
- **No automatic resends.** A missing echo doesn't prove a chunk failed: whispers have
  arrived about 10 s late. Unbound reports; the player decides.
- **Blizzard's send stays Blizzard's.** Unbound only uses Blizzard's pre-send event and
  never replaces a Blizzard function (see [Prior art](forever-api.md#prior-art) for why).
- **Off in instances and during chat lockdown** until the dungeon stage: no hooks and no
  lifted limits, so chat there is pure Blizzard.
- **Limits are estimates.** The 15-message say/emote limit and the roughly 10 s recovery
  are observations, not guarantees. Keep margins.

The chat rules behind these (bytes, hardware events, languages, two-part names) are in
the [project rules](../.github/copilot-instructions.md), under Chat & Forever Rules.

## What we know so far

| Topic                                                              | Where                                                                              |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------------- |
| What's confirmed and what's still open                             | [forever-api.md → Checked in game](forever-api.md#checked-in-game)                 |
| Hardware events, 255 bytes, chat box limits, pre-send hook, echoes | [forever-api.md → Sending chat](forever-api.md#sending-chat)                       |
| Throttling: 15 say/emote, party apart, ~10 s recovery, whispers    | [forever-api.md → Sending chat](forever-api.md#sending-chat) (Throttling)          |
| Lockdown and secret chat payloads                                  | [forever-api.md → Chat messaging lockdown](forever-api.md#chat-messaging-lockdown) |
| Why earlier splitters broke chat in instances                      | [forever-api.md → Prior art](forever-api.md#prior-art)                             |
| Bursts from one key press                                          | [client-checks 8](client-checks.md#8-many-full-length-chunks-from-one-key-press)   |
| Limit and recovery measurements                                    | [client-checks 9](client-checks.md#9-how-fast-the-chat-limit-recovers)             |
| Say recovery gaps and the whisper limit                            | [client-checks 10](client-checks.md#10-say-recovery-and-whisper-limit)             |
| Party limits and mixed-channel probes                              | [client-checks 14](client-checks.md#14-party-limits)                               |

Unknowns that shape later stages: dungeons and boss fights, party chat's own limit and
recovery, the exact say/emote recovery, where whisper delays and occasional reordering
come from, Battle.net whispers' limits, how the server counts hyperlink markup, and
chat lockdown.

## Stages at a glance

| Version | Stage               | Gist                                           | Gate                           |
| ------- | ------------------- | ---------------------------------------------- | ------------------------------ |
| 0.1     | Groundwork          | Scaffold, API notes, in-game checks            | Checks 1–10 (outdoors)         |
| 0.2     | Splitter            | Cut text into safe chunks; pure Lua            | Unit tests, sample review      |
| 0.3     | Say and emote       | Long say/emote on one Enter, outdoors          | Outdoor acceptance             |
| 0.4     | Whispers            | Long whispers, usually 2–3 chunks              | Self and another player        |
| 0.5     | Party               | Long party messages                            | In a group, both roles         |
| 0.6     | Battle.net whispers | Long whispers to Battle.net friends            | With a Battle.net friend       |
| **1.0** | **First release**   | 0.2–0.6 polished by daily use                  | Ordinary RP sessions           |
| 1.1     | Send budget         | Count recent sends; don't hit the limit        | Mixed typed and split bursts   |
| 1.2     | Long posts          | Tail waits for the next Enter; "wait N s" hint | 20–30 chunk post               |
| 1.3     | Delivery tracking   | Know which chunks arrived; return the rest     | Forced refusals, late whispers |
| 1.4     | Settings            | `/ub` options in `UnboundDB`                   | Survive reload and restart     |
| 1.5     | Dungeons            | Work in instances or stay off, proven clean    | Dungeon run and boss fight     |

Pending quickfix: [whisper cadence](#follow-up-quickfix-whisper-cadence), after a
report of out-of-order pieces in ordinary use. It is not implemented yet.

**Fully featured** means 1.1–1.5 are done. Stages under "Later, if wanted" are extras.

## 0.1 Groundwork

Scaffold (TOC, SavedVariables, `/ub` help, test runner, CI), the AddOns link, the
icon, the Forever API notes and checks 1–10 outdoors.

> ✅ **Completed 2026-11-05.** Divergences from the text above: none (written after the
> fact). Dungeon checks (3.7, 4.3, 5.4, 6) and party limits move to stages 1.5 and 0.5.

## 0.2 Splitter

Cut a long text into chunks that each fit one message, without breaking anything. No
change in game yet.

- A pure-Lua module in `Util/`, written test-first.
- Chunks of at most 255 bytes, cut at the last whitespace that fits. Split a word
  only when it cannot fit on its own, at a UTF-8 boundary. No sentence preference.
  Never cut inside a UTF-8 sequence, a hyperlink, a colour escape or another `|` escape.
- Link markup counts in full until the server's counting is checked (conservative).
- Preserve colour across chunk boundaries by closing and reopening the active colour
  stack, including nested colours. Count all added markup in the 255-byte limit.
- Trim leading/trailing whitespace, including at chunk boundaries, without rewriting
  whitespace inside a chunk or the contents of links and escapes.
- No continuation markers. Custom markers and their byte budgeting are a much later
  discussion, not part of the initial splitter or settings stage.
- Malformed input or an indivisible unit that exceeds the byte limit returns an
  explicit failure, not truncated text or partial chunks. The caller keeps the
  original post; there is no automatic fallback send.

**Gate:** unit tests, plus we review where two or three lorem-ipsum posts get cut.
Include UTF-8 punctuation and link cases, not just ASCII filler. Use lorem-ipsum
posts for later client checks too, with actual client-inserted links where relevant.

The supported escape forms and failure contract are in
[README → Splitter contract](../README.md#splitter-contract). Unknown forms fail
explicitly rather than being split speculatively.

> ✅ **Completed 2026-11-05.** Divergences from the text above: none.
> The gate was unit tests and offline sample review, not an in-game send check.
> Chat integration, outgoing hyperlink/colour acceptance and markup byte counting
> belong to 0.3; no arbitrary outgoing colour support is assumed.

## 0.3 Say and emote, outdoors

Type a long say or emote, press Enter once, and all chunks arrive in order. This is
option 1 from the checks; option 2 (one Enter per chunk) stays the fallback.

- The chat box takes long text outdoors, in every chat window's box, whisper windows
  included. Blizzard's limits come back in instances and during lockdown.
- On Enter, Blizzard's pre-send event hands the text to Unbound. It sends every chunk
  itself in the same key press, in the chat box's language, then empties the box so
  Blizzard sends nothing. A chunk put back in the box would go through Blizzard's slash
  parsing again: one starting with `/2 ` would go to General (see
  [Sending chat](forever-api.md#sending-chat)). Short messages pass untouched.
- **Kept** means in the chat box history. Every split or unsent post goes there in
  Blizzard's own form (`/say …`, `/emote …`); Alt+Up brings it back. No Blizzard Lua
  state is written. The history doesn't survive `/reload` (check 11); a saved copy is
  1.2's question.
- A fixed cap of **8 chunks** per Enter (about 1,950 characters). It leaves 7 of the
  15 for typed lines until the budget in 1.1. A longer post isn't sent: Unbound says so
  and keeps the text.
- If the server refuses chunks right after a burst (`ERR_CHAT_THROTTLED`), Unbound
  reports how many and points to the history. No resend.
- Long text in other chat types (party, whispers, yell, channels) isn't split yet. It
  isn't sent either: Unbound says so and keeps it. Left alone, Blizzard's send would
  raise a Lua error.

**Before building:** [check 11](client-checks.md#11-sending-from-the-pre-send-event).
It tests sending from the pre-send event, emptying the box and a long post in the
history. If sends from the event are blocked, 0.3 switches to option 2 first.
Passed 2026-11-05: sends from the event work for say and emote, in order and in the
picked language, and an emptied box sends nothing. Alt+Up brings back a 731-byte say
or emote whole, with its chat type.

**Gate** ([check 12](client-checks.md#12-long-say-and-emote), `taintLog` on, BugSack
watched, Total RP 3 loaded as usual):

- 2, 5 and cap-sized says and emotes arrive in order, in the right language;
- review emote readability with the character's name repeated before each chunk;
- a post with typographic characters and an actual item link; check hyperlink/colour
  acceptance and markup byte counting, without assuming arbitrary colours can be sent;
- an over-cap post: nothing sent, text back with Alt+Up. It's over 1280 bytes, so this
  also shows whether the history keeps such a line whole;
- a forced refusal (14 says first, then a 3-chunk post): reported, text back with
  Alt+Up;
- a long party message or whisper: not sent, text back with Alt+Up, no Lua error;
- slash commands, an empty box and `/reload` cause no errors;
- optional: a long say in combat outdoors, and Blizzard's limits back in a dungeon.

Settled 2026-11-05: text is kept in the chat box history; the cap is 8.

Built 2026-11-05 as version 0.3.0 (`Util/Post.lua`, `ChatBox.lua`). Choices made while
building:

- The limits are lifted when a chat box gains focus, so whisper windows are covered,
  and restored when Unbound turns off.
- Unbound turns off in instances, during chat lockdown, and while any addon
  restriction other than Combat is on (`ADDON_RESTRICTION_STATE_CHANGED`). Combat
  stays on: check 5 sent a say from the hook in combat. The gate's combat step checks
  that Unbound's own sends get through too.
- Refusals are counted for 3 s after the last burst; a burst sent within that time
  joins the same report.

Gate run 2026-11-05; links, the forced refusal and Alt+Up on a whisper were rerun on
2026-11-06. **Passed:**

- says and emotes of 2, 5 and 8 chunks, in order and in the picked language; emotes
  read fine;
- typographic characters, and three item links in a 3-chunk say, each whole and
  coloured;
- the over-cap post (the history kept all 2,306 bytes);
- the forced refusal: Unbound reported 2 of 3 refused, and Alt+Up brought the post
  back;
- a long whisper refused with no error, back on Alt+Up as a whisper to the same name;
- everyday chat and `/reload`;
- a whisper window's box;
- a long say in combat outdoors.

BugGrabber recorded nothing from Unbound and no blocked action, and no `taint.log`
was written.

> ✅ **Completed 2026-11-06.** Divergences from the text above: Unbound also turns off
> while any addon restriction other than Combat is on (see the building choices). The
> optional dungeon step didn't run, because no dungeon was available. It lands in the
> instance smoke test and 1.5. The links showed that chunks counting link markup in
> full get through, not whether the server counts less. That stays open in
> forever-api.md. No group was available, so the party half of the refused-text step
> waits for 0.5. Resending a kept post sends the chunks that arrived again. Returning
> only the rest is 1.3's job.

## 0.4 Whispers

Long whispers, expected at 2–3 chunks, to Forever's two-part names.

- Chunks go to the chat box's whisper target on the same Enter, with a small cap
  (check 10 delivered only 10 of 20 promptly).
- Delivery is read from `CHAT_MSG_WHISPER_INFORM`. Late chunks are waited for, never
  resent.

**Gate:** 2, 3 and cap-sized whispers to yourself and to another player. A whisper to
an offline or misspelled name is reported, and the text is kept.

Open: the cap's value? Battle.net whispers are a separate type (see
[0.6](#06-battlenet-whispers)).

Settled 2026-11-06: the cap is **4** (about 970 characters). Unbound watches a whisper
burst for up to 30 s and prints only on a problem, in one line: pieces refused, pieces
to a player who isn't online, and pieces not yet echoed (they may still arrive).
Battle.net whispers stay unsplit.

Built 2026-11-06 as version 0.4.0. Choices made while building:

- Echoes are matched to pieces by text, so whispers typed meanwhile don't count. The
  watch ends as soon as every piece is echoed, refused or answered with "No player
  named …", and after 30 s at the latest. A late echo after that is ignored.
- A throttle line names no piece. It counts for a say/emote burst while that burst's
  3 s window is open, otherwise for the oldest open whisper burst.
- The "No player named …" line is matched with Blizzard's own
  `ERR_CHAT_PLAYER_NOT_FOUND_S`, and its name is compared with each burst's target,
  ignoring case and `-` versus space.

The gate is [check 13](client-checks.md#13-long-whispers).

Gate run 2026-11-06. **Passed:**

- whispers of 2, 3 and 4 pieces to yourself and to another player, whole and in order,
  the name typed as `First-Surname` included. Unbound stayed quiet, and Alt+Up brought
  each post back as a whisper to the same name;
- the over-cap post (5 pieces): nothing sent, Unbound named the cap of 4, and Alt+Up
  brought it back;
- a name that isn't online: one Unbound line, "2 of 2 whispers didn't arrive", printed
  at once rather than after 30 s, and the post kept;
- everyday whispers and `/reload`;
- the optional crowded burst: 10 short self-whispers, then a 4-piece whisper about a
  second later. All 14 arrived promptly, and Unbound stayed quiet.

> ✅ **Completed 2026-11-06.** Divergences from the text above: none. Refusals and the
> "may still arrive" report weren't exercised in game, because the crowded burst got
> everything through. Forced whisper refusals and late whispers are 1.3's gate.
> Unbound's line about a missing player printed above Blizzard's last "No player
> named …" line (see [forever-api.md](forever-api.md#sending-chat)). That's cosmetic,
> and it's left as is for now.

### Follow-up quickfix: whisper cadence

**Pending, reported 2026-11-07:** after hours of use, a whisper's second piece arrived
before its first on one occasion. The 0.4 gate passed, but that does not establish
reliable ordering in daily use. The cause is not yet known.

- Try a tiny interval between Unbound's whisper chunks instead of sending the whole
  post in one loop. Keep the cap of 4 and one Enter per post. Choose the interval by
  testing; a delay is a proposed mitigation, not a guarantee of ordering.
- Keep Unbound's whisper chunks in sequence across consecutive posts too. Retain each
  post's original target and language, history copy and delivery reporting; unsent
  pieces must not be reported as if they were already awaiting echoes.
- Recheck Unbound's off conditions before each delayed send. If an instance, lockdown
  or another blocking restriction interrupts the post, stop, report it and keep the
  text recoverable. Never resend an already submitted piece automatically.
- Whisper only for now. Timer spacing cannot be applied to outdoor say/emote, which
  need the original hardware event; party cadence depends on its own measurements.

**Gate:** repeated 2-, 3- and 4-piece whispers to yourself and another player, comparing
sender and receiver order and gaps. Also check consecutive posts, changing target or
language while pieces wait, interruption by an off condition, and refusal/late-echo
reporting. If reordering recurs, revisit the scheduling approach rather than calling
the delay a proven fix.

## 0.5 Party

Long party messages, same flow as 0.3. Party needs no key press, but uses the same
path.

- Use the same cap of **8 chunks per Enter**, subject to the party probes. A larger
  server allowance is not a reason to raise it; a smaller one needs a lower cap.
- This is a per-post cap, as in 0.3, not a rolling budget. Counting recent sends,
  typed ones included, stays in 1.1. Until measurements show otherwise, that budget
  will treat party as sharing say/emote's allowance (a conservative assumption).
- A party leader's own messages echo as `CHAT_MSG_PARTY_LEADER`.

**Before building:** [check 14](client-checks.md#14-party-limits), the deferred party
part of check 10: both leadership roles, party-only and mixed bursts, and observed
ordering, delays and recovery.
Passed 2026-11-07, as a party member unless noted (results in
[forever-api.md](forever-api.md#sending-chat)):

- on 0.4, a long party post wasn't sent, and Unbound said so;
- 2 party messages arrived in order as leader (`CHAT_MSG_PARTY_LEADER`) and as member
  (`CHAT_MSG_PARTY`); the other player saw the party messages in order too;
- 8 full-length pieces arrived in order, 255 bytes each;
- a rested burst of 20 arrived whole, with no throttle line;
- mixed bursts of 10 + 10 with say or emote, in both orders, arrived whole: party isn't
  counted in say/emote's 15. Across chat types the sender's echoes came back in a
  different order from the send order; each type kept its own order. The other player
  was out of say range and saw only the party messages.

Not run: Alt+Up after 14.1's refused post (check 15 covers it), the full-length burst
as leader, and 14.6's second burst (recovery between cap-sized posts).

**Gate:** acceptance in a group after the probes: 2-, 5- and cap-sized posts in order,
in the picked language, both leadership roles, over-cap preservation, Alt+Up and
ordinary chat. If no group is possible before 1.0, 1.0 ships with the conservative
cap and this stage is marked `⏳ Partial` until the gate runs.

Settled 2026-11-07: the cap is 8, and party takes say and emote's path: sent on the
Enter, throttle lines reported the same way. Party isn't counted in say/emote's 15, so
1.1 won't treat the two as one budget.

Built 2026-11-07 as version 0.5.0 (`Util/Post.lua`, `ChatBox.lua`). Choices made while
building:

- Party chunks go out on the Enter, though party needs no key press. A throttle line
  in the 3 s after a party burst counts for that burst, as after a say or emote.
- There's no check that the player is in a group. Blizzard's box leaves Party mode
  outside a group when it closes or reopens, but a typed `/p` stays Party. The gate's
  last step shows what the client does with a long one.
- Raid and instance chat stay unsplit. In an instance group, Blizzard switches the box
  from Party to instance chat.

The gate is [check 15](client-checks.md#15-long-party-messages).

Gate run 2026-12-23, client `1.60.1.71619`. **Passed:**

- as leader, posts of 2, 5 and 8 pieces; as a member, 2 and 8. Both players saw them
  whole and in order, and the watcher showed `PARTY_LEADER` and `PARTY`. Unbound
  stayed quiet, and Alt+Up brought each post back in Party mode;
- a 2-piece post in the other language arrived in that language;
- the over-cap post (9 pieces): nothing sent, Unbound named the cap of 8, and Alt+Up
  brought it back;
- everyday party chat, Enter on an empty box, and `/reload`;
- the optional post outside a group: no Lua error, and Alt+Up brought it back in Party
  mode.

BugGrabber recorded nothing that session, and no `taint.log` was written.

> ⏳ **Partial, 2026-12-23.** Shipped as 0.5.0, and the gate passed. Deferred: what the
> client prints for a long party post outside a group, and how many times. Step 7 ran
> with no error, but the message wasn't noted. It lands in a rerun of check 15.7
> before 1.0, and the result decides whether Unbound should keep such a post unsent.
> Divergences from the text above: none.

## 0.6 Battle.net whispers

Long whispers to Battle.net friends. Forever treats them as a chat type of their own,
`BN_WHISPER`, not as whispers, so 0.4 doesn't cover them. Until this stage, Unbound
keeps a long one unsent, as in other chat types it doesn't split.

What Blizzard's UI code shows (`ChatFrameEditBox.lua`, `AccountUtil.lua`), still to be
confirmed in game:

- The target is the friend's account name (a Real ID name, or a BattleTag without the
  number), not a character. Blizzard resolves it with `BNet_GetBNetIDAccount` and sends
  with `C_BattleNet.SendWhisper(accountID, text)`, with no language. A name that doesn't
  resolve prints `BN_UNABLE_TO_RESOLVE_NAME`.
- Echoes arrive as `CHAT_MSG_BN_WHISPER_INFORM`. An offline friend gives
  `CHAT_MSG_BN_WHISPER_PLAYER_OFFLINE`; there's also a `BN_CHAT_WHISPER_UNDELIVERABLE`
  event.
- Blizzard's history line for a Battle.net whisper has no slash command and no name,
  and Unbound's copy is the same. Alt+Up in that friend's whisper window goes back to
  the friend; in any other box the text returns without its recipient.

The plan; details are settled when the stage starts:

- 0.4's flow: chunks go out on the Enter with a small cap per post, set after the
  probes, and delivery is read from the echoes. Late chunks are waited for, never
  resent. A rolling budget stays in 1.1.
- A kept post keeps its recipient, or Unbound says plainly how to get it back.
- Chunks go out through `C_BattleNet.SendWhisper`, as Blizzard's do. The project rules
  name `C_ChatInfo.SendChatMessage` as the send, so they gain a Battle.net line when
  this stage is built.
- If the [whisper cadence](#follow-up-quickfix-whisper-cadence) fix lands first,
  decide whether Battle.net whispers need it too.

**Before building:** a probe check with a Battle.net friend online; a Battle.net
whisper can't go to yourself. Bytes per message, several sends from one key press, a
bounded burst for the limit and its refusal message, whether Battle.net whispers count
against character whispers' limit, echo timing and order on both sides, readable echo
text, and how an offline friend is reported. Optional: a friend in another game or the
Battle.net app, to see how links and colours arrive.

**Gate:** 2-, 3- and cap-sized posts to a Battle.net friend, whole and in order; an
over-cap post and an offline friend, with nothing lost and the text recoverable with
its recipient; everyday Battle.net whispers and `/reload`.

## 1.0 First release

What we actually use for roleplay: say, emote, party, whispers and Battle.net whispers
outdoors, at lengths that fit one burst.

- 0.2–0.6, polished from daily use. README usage section, version 1.0.0. We tag
  the release.

**Gate:** a few ordinary RP sessions with no lost text, no Lua errors and no chat
trouble afterwards. Notes from these sessions decide the order of the 1.x stages.

## 1.1 Send budget

Don't hit the limit in the first place.

- Unbound counts say and emote messages over the last ~12 s, typed ones included, and
  sends only what fits. Party isn't counted in say/emote's 15 (check 14); its own
  budget waits for its limit and recovery to be measured. Whispers get their own
  budget; Battle.net whispers' budget waits for 0.6's probes.
- The fixed cap stays as an upper bound, for etiquette.
- A post that doesn't fit right now is handled as an over-cap post in 1.0 (until 1.2).

**Gate:** typed and split messages mixed near the limit: no refusals.

## 1.2 Long posts: the tail

Posts longer than one burst.

- Unbound sends what fits; the rest (the tail) waits for the next Enter.
- A local "wait N s" hint, shown only to the player, when the budget hasn't recovered
  yet.
- One chunk per Enter is the same mechanism, so option 2 comes almost free if
  instances or a patch need it.

**Gate:** a 20–30 chunk post. Enter too early shows the hint and nothing is refused;
after the wait, Enter sends the next part.

Open: where the tail lives (box reopened, held until the next Enter, or the history as
in 0.3)? A saved copy that survives `/reload`? Changing chat type or target with a tail
pending? Cancelling a tail?

## 1.3 Delivery tracking

Know exactly which chunks arrived.

- Each chunk is unsent, awaiting its echo, or confirmed. Echoes are matched to chunks;
  refusals are counted.
- After a refusal or a timeout, unconfirmed chunks go back to the tail (1.2) for the
  player to send. Nothing is resent automatically, and late whispers are waited for.

**Gate:** forced refusals in say and whisper, and a late whisper: no duplicates, no lost
chunks.

## 1.4 Settings

Tune behaviour without editing code.

- `/ub` options stored in `UnboundDB`. Candidates: the cap per Enter, what to do with
  very long posts, the hint, chat types on or off.
- Maybe a `/ub status` line (budget left, time to recovery). Low priority while
  recovery is about 10 s.
- An options panel only if slash options feel clumsy.
- A stage that clearly needs an option ships it itself; this stage collects the rest.

**Gate:** settings survive a reload and a restart; defaults behave as before.

## 1.5 Dungeons

Decide Unbound's place in instances. Needs a levelled character, not the earlier 1.x
stages, so it can move earlier.

- Run the deferred checks: 3.7, 4.3, 5.4 and 6 in a dungeon and during a boss fight.
- Then either Unbound works where the checks show it's safe (maybe out of combat and
  lockdown only), or it stays off and we show that outdoor use leaves no taint behind.
- Entering or leaving an instance with a tail pending or the chat box open.

**Gate:** a dungeon run with `taintLog` on. Typed chat works in every type, before,
during and after a boss; BugSack stays empty.

## Later, if wanted

- **After 1.0: deliberate newlines and paragraphs for RP.** Discuss multiline input
  (for example Ctrl+Enter), pasted newlines, and how paragraph breaks map to chat
  messages. No new input binding or paragraph behaviour in 0.2.
- **Much later: custom continuation markers.** Discuss user-configured prefixes or
  suffixes and update the splitter to include their bytes in every chunk's limit.
- **Post-release: optional colour authoring.** If client checks establish that outgoing
  colours work, discuss helping the player colour input text. The initial splitter
  only preserves existing markup; it does not introduce a colour-input feature.
- **Manual bypass after a splitter failure.** Consider a quick "use Blizzard chat
  as-is" switch, since a rejection may expose a parser bug rather than bad user
  input. Restore Blizzard's normal limits; bypass cannot make an oversized message
  valid and must not automatically resend anything.
- Other chat types: yell, raid, instance, guild, officer, channels. Each needs its own
  limit and key-press check first.
- Whatever daily use suggests.

## Gates outside the stages

- **Instance smoke test**, as soon as any dungeon is reachable, whatever the stage.
  After using Unbound outdoors, without a reload, enter a dungeon and type a say, an
  emote and a party message. Chat must work. This guards the reason Unbound exists;
  if it fails, stop and investigate before any new feature.
- **After each Forever patch:** update the TOC interface number if needed, and re-run
  the checks for chat box limits (2), bursts (8) and the say limit (9.3).

## Fallbacks

- **Several sends per key press get blocked:** option 2, one chunk per Enter (see 1.2).
- **Hooking Blizzard's chat box taints instance chat:** keep Unbound off in instances
  (the current rule). As a last resort, an Unbound-owned input box that leaves
  Blizzard's alone (an idea only).

## Not planned

- Replacing `C_ChatInfo.SendChatMessage` or any other Blizzard function.
- Libraries such as ChatThrottleLib.
- Automatic resends.
