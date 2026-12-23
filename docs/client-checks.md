# In-game checks

> Manual checks for the Forever client. They confirm the facts marked **verify** in
> [forever-api.md](forever-api.md) and test what Unbound will rely on. Run them once the
> client is playable, and again after a Forever patch. Results go into forever-api.md;
> this file only holds the steps.

## Before you start

- Type or paste each line into the chat box and press Enter. Every line fits the
  255-byte chat limit.
- If the client asks whether to allow scripts, allow it.
- Show Lua errors on screen: `/console scriptErrors 1`.
- Log taint to `_forever_\Logs\taint.log`: `/console taintLog 1`. If
  `/dump GetCVar("taintLog")` prints `nil`, the setting no longer exists; skip it. It
  isn't saved, so set it again after every restart.
- Optional: BugGrabber + BugSack. They keep every error in their SavedVariables, which
  can be read from disk after you log out. BugGrabber shows only the **first** blocked
  action per session, so `/reload` before each check that might be blocked.
- Screenshots (Print Screen) land in `_forever_\Screenshots\`. That's the easiest way
  to hand over `/dump` output.
- Some checks post to `/say`, `/emote` or `/party`; use a quiet spot. Whispers go to
  yourself, by full name: Forever names have two parts, so type `/w First Surname`.
  The `/run` lines use `NameUtil.GetUnmodifiedUnitFullName("player")`.

## 1. Client and loading

1. `/dump GetBuildInfo()`: version `1.60.x`. The 4th value is the interface number,
   expected `16001`.
2. `/dump _VERSION`: `"Lua 5.1"`.
3. `/ub`: Unbound prints its help. The AddOns list doesn't mark it out of date.
4. SavedVariables survive a reload and a restart:
   - `/run UnboundDB.probe=date("%H:%M:%S")`, `/reload`, then `/dump UnboundDB.probe`
     shows the same time.
   - Quit the game, start it again: `/dump UnboundDB.probe` still shows that time.
   - Clean up: `/run UnboundDB.probe=nil`.

## 2. Chat box limits

1. Current limits. Blizzard's XML says 1280 bytes in total, 255 of them visible:

   ```
   /dump ChatFrame1EditBox:GetMaxBytes(),ChatFrame1EditBox:GetMaxLetters(),ChatFrame1EditBox:GetVisibleTextByteLimit()
   ```

2. Lift the limits, then paste about 600 characters into the chat box. Does it take all
   of them? **Press Escape; don't send.** `/reload` restores the limits.

   ```
   /run local e=ChatFrame1EditBox e:SetMaxBytes(0)e:SetMaxLetters(0)e:SetVisibleTextByteLimit(0)
   ```

3. Message limit: bytes or characters? Each line says one message straight from your
   key press. Note what happens: the message in chat, or the error
   `Chat message limits exceeded`.
   - 255 × `x` (255 bytes), then the same with `256`:

     ```
     /run C_ChatInfo.SendChatMessage(("x"):rep(255),"SAY")
     ```

   - 85 em dashes (255 bytes), then the same with `86` (258 bytes, but only 86
     characters). If 86 arrives, the limit counts characters, not bytes.

     ```
     /run C_ChatInfo.SendChatMessage(("\226\128\148"):rep(85),"SAY")
     ```

## 3. Sending from code, without a key press

Each line sends one second later from a timer, so no key press is involved.

1. Whisper to yourself. First check your full name as the client builds it:
   `/dump NameUtil.GetUnmodifiedUnitFullName("player")`. Note the character between the
   two names. Then, does this arrive?

   ```
   /run local t=NameUtil.GetUnmodifiedUnitFullName("player")C_Timer.After(1,function()C_ChatInfo.SendChatMessage("ub timer","WHISPER",nil,t)end)
   ```

2. Emote. Does it arrive?

   ```
   /run C_Timer.After(1,function()C_ChatInfo.SendChatMessage("ub timer","EMOTE")end)
   ```

3. Say, outdoors. Expected to be blocked. Note what happens: nothing, an error, or a
   message in chat.

   ```
   /run C_Timer.After(1,function()C_ChatInfo.SendChatMessage("ub timer","SAY")end)
   ```

4. Party, in a group. Does it arrive?

   ```
   /run C_Timer.After(1,function()C_ChatInfo.SendChatMessage("ub timer","PARTY")end)
   ```

5. One emote straight from your key press, no timer. `/reload` first. Does it arrive?

   ```
   /run C_ChatInfo.SendChatMessage("ub key","EMOTE")
   ```

6. Several messages from one key press, outdoors. Do all three arrive, in order? Then
   `/reload` and repeat with `"EMOTE"` in place of `"SAY"`.

   ```
   /run for i=1,3 do C_ChatInfo.SendChatMessage("ub multi "..i,"SAY")end
   ```

7. Repeat 1–4 inside a dungeon, out of combat.

Answers: which chat types Unbound can send automatically, and whether one key press can
send several chunks.

## 4. Echo of your own messages

1. Start a watcher; it runs until `/reload`. It prints the event and the text, or
   `SECRET` when the text is hidden from addons:

   ```
   /run local f=CreateFrame"Frame"for _,e in ipairs{"SAY","EMOTE","PARTY","PARTY_LEADER","WHISPER_INFORM"}do f:RegisterEvent("CHAT_MSG_"..e)end f:SetScript("OnEvent",function(_,e,t)print(e,issecretvalue(t)and"SECRET"or t)end)
   ```

2. Send a `/s`, `/e`, `/p` and a whisper to yourself by hand. Expect one printed line
   per message, showing your text.
3. Repeat in a dungeon out of combat and, if convenient, during a boss fight.

Answers: whether Unbound can see that a chunk arrived before sending the next one, and
where secret values start.

## 5. Blizzard's pre-send hook

Blizzard's chat box fires `ChatFrame.OnEditBoxPreSendText` just before it sends, so
addons can edit the text. This test adds ` [ub]` to every message you type.

1. Register the test:

   ```
   /run EventRegistry:RegisterCallback("ChatFrame.OnEditBoxPreSendText",function(_,e)local t=e:GetText()if t:find("%S")then e:SetText(t.." [ub]")end end,"UBTEST")
   ```

2. Whisper yourself: `/w First Surname hello`. It arrives as `hello [ub]`.
3. `/e`, `/s` outdoors, `/p` in a group: each gets ` [ub]`, with no error and no
   "Interface action failed" message. `/reload` and register again before `/e`, so a
   block would be recorded.
4. Repeat 2–3 in a dungeon out of combat and, if convenient, during a boss fight.
5. Remove the test (or `/reload`):

   ```
   /run EventRegistry:UnregisterCallback("ChatFrame.OnEditBoxPreSendText","UBTEST")
   ```

Answers: whether Unbound can work inside Blizzard's own chat box without the taint that
broke UnlimitedChatMessage (see forever-api.md → Prior art).

## 6. Chat lockdown

1. `/dump IsInInstance(),C_ChatInfo.InChatMessagingLockdown()` in the open world, in a
   dungeon out of combat and during a boss fight.

Answers: where Unbound has to step aside.

## 7. Reopening the chat box from code

If each chunk needs its own Enter, Unbound would put the next chunk back into the chat
box after each send. This checks whether that works and whether it harms later sends.
`/reload` before each step.

1. Say mode. Send any `/s` by hand first, so the box is in Say mode. Then:

   ```
   /run C_Timer.After(1,function()ChatFrameUtil.OpenChat("ub reopened")end)
   ```

   The box opens in Say mode with `ub reopened`. Press Enter: does it arrive, with no
   error?

2. Emote mode. The box doesn't stay in Emote mode after a send, so the text starts with
   `/e`:

   ```
   /run C_Timer.After(1,function()ChatFrameUtil.OpenChat("/e ub reopened")end)
   ```

   Does the box switch to Emote with `ub reopened`? Press Enter: does it arrive, or is
   it blocked?

3. Right after 2, without a reload: type `/e ub after` and send it, then `/s ub after`.
   Both should arrive with no error. A block here means reopening left taint in the chat
   box.

Answers: whether Unbound can hand you the next chunk in the chat box, and for which chat
types.

## 8. Many full-length chunks from one key press

Unbound's plan is to send every chunk of a message on the same Enter. This checks
whether the server takes several 255-byte messages in a row without dropping or
reordering them. Party and whisper can also be sent from a timer, so Unbound can space
those out; this check is about say and emote. It posts long filler text, so pick a
quiet spot.

1. `/reload`, then start the watcher, once. For each of your own test messages it prints
   the chat type, the chunk number, its length in bytes and the time it came back:

   ```
   /run local f=CreateFrame"Frame"f:RegisterEvent"CHAT_MSG_SAY"f:RegisterEvent"CHAT_MSG_EMOTE"f:SetScript("OnEvent",function(_,e,t)local i=t:match"^ub(%d+)/"if i then print(e:sub(10),i,#t,GetTime())end end)
   ```

2. Six chunks in Say, each 255 bytes and numbered (`ub1/6`, `ub2/6`, …):

   ```
   /run local n,c=6,"SAY"for i=1,n do C_ChatInfo.SendChatMessage(("ub"..i.."/"..n.." "..("lorem ipsum dolor "):rep(15)):sub(1,255),c)end
   ```

   Do all six appear in chat, in order? Does the watcher print 1 to 6, each `255`? Note
   any system message or red error text, and how far apart the times are.

3. Wait about a minute, then the same line with `n,c=10,"SAY"`.
4. Wait again, then repeat 2–3 with `"EMOTE"` in place of `"SAY"`.
5. Optional, only if both runs of 10 arrived complete: wait, then `n,c=15,"SAY"`, to see
   where the limit is. Stop at the first run that loses or reorders a message.

Answers: how many full-length chunks one Enter can send in say and emote, and whether
the server slows them down.

## 9. How fast the chat limit recovers

In check 8, 15 of 20 say messages from one key press arrived. The server refused the
other five: "The number of messages that can be sent is limited, please wait to send
another message." This check measures that limit:

- how many messages it allows after a rest, and how fast it recovers;
- whether refused messages count against you;
- which chat types share it, and whether it counts messages or bytes.

Unbound needs these numbers to cap how many chunks one Enter sends, and to tell you how
long to wait for the rest. The check posts a lot of filler text in say and emote, so
pick a quiet spot and stay out of a group. If the server says you're silenced or
disconnects you, stop there.

**Rest** means sending no chat at all, typed or from code, for 3 minutes; after a burst,
the clock below shows it as `ub +180 s`. `/run`, `/dump` and other slash commands don't
count: they never reach the server. If step 4 shows the limit takes longer than 3
minutes to recover, rest that long instead.

1. `/dump ERR_CHAT_THROTTLED`. Does it print the limit message? `nil` means Forever
   names it differently.
2. `/reload` (it stops the watcher from check 8), then paste these five lines, in order.
   They're separate from Unbound. Paste them once per session, and again after any
   `/reload`; pasted twice in one session, the watcher counts everything twice.

   A watcher that counts your test messages as they come back, and the limit messages:

   ```
   /run local u={p=0,d=0}UBT=u u.w=NameUtil.GetUnmodifiedUnitFullName"player"u.f=CreateFrame"Frame"u.f:SetScript("OnEvent",function(_,e,m)if m:find"^ub%d+/"then u.p=u.p+1 elseif m:find"is limited"then u.d=u.d+1 u.e=e end end)
   ```

   The chat events it listens to, and the test message (numbered, then filler):

   ```
   /run local u=UBT for e in("SAY EMOTE WHISPER_INFORM SYSTEM"):gmatch"%S+"do u.f:RegisterEvent("CHAT_MSG_"..e)end u.m=function(i,n,L)return(("ub%d/%d"):format(i,n)..(" lorem ipsum dolor"):rep(15*L)):sub(1,255)end
   ```

   The sender:

   ```
   /run local u=UBT u.go=function(n,L,a,b)local t=GetTime()u.g=u.t and floor(t-u.t+.5).." s"or"-"u.t,u.p,u.d,u.e=t,0,0 for i=1,n do local c=b and i>n/2 and b or a C_ChatInfo.SendChatMessage(u.m(i,n,L),c,nil,c=="WHISPER"and u.w or nil)end u.r(n,a,b,t)end
   ```

   The summary, and a clock that counts from the last burst:

   ```
   /run local u=UBT u.r=function(n,a,b,t)C_Timer.After(3,function()if u.t~=t then return end print(("ub %d %s%s: %d ok, %d limited, gap %s %s"):format(n,a,b and"+"..b or"",u.p,u.d,u.g,u.e or""))end)u.k(t)end
   ```

   ```
   /run local u=UBT u.k=function(t)for _,s in ipairs{5,10,20,30,60,90,120,180}do C_Timer.After(s,function()if u.t==t then print("ub +"..s.." s")end end)end end
   ```

   From then on, `/run UBT.go(20,1,"SAY")` sends 20 numbered messages (`ub1/20`,
   `ub2/20`, …) on one key press. The second number sets the length: `1` for 255 bytes,
   `0` for the number alone. A second chat type splits the burst in half:
   `/run UBT.go(20,1,"SAY","EMOTE")` sends 10 says, then 10 emotes. Whispers go to
   yourself.

   Three seconds after each burst a snapshot appears, for example
   `ub 20 SAY: 15 ok, 5 limited, gap 12 s CHAT_MSG_SYSTEM`:
   - **ok**: messages that came back;
   - **limited**: limit messages. If ok and limited don't add up to the number sent,
     messages may still be pending or an outcome may be missing; don't assume refusal.
   - **gap**: time since the previous burst (`-` for the first);
   - the last word: the event that carried the limit message.

   Then the clock prints `ub +5 s`, `ub +10 s`, … up to `ub +180 s`. A new burst restarts
   it and suppresses an older scheduled snapshot. Don't start another burst while
   messages remain unaccounted for: delayed events could be counted against the new
   burst. Check 10 provides a manual snapshot for following delayed outcomes.

3. After a rest: `/run UBT.go(20,1,"SAY")`. Is it 15 ok again? If all 20 arrived, rest
   and send 30 instead.
4. Recovery. Don't rest after 3. When the clock shows `ub +10 s`, send
   `/run UBT.go(20,1,"SAY")` again. Send the same line at the next `ub +30 s`, then
   `ub +60 s`, then `ub +120 s`. If the last one still got fewer through than step 3,
   send it once more at `ub +180 s`.
5. Do refused messages count? Rest, then send exactly as many as got through in step 3,
   for example `/run UBT.go(15,1,"SAY")`. All should arrive, none limited. At
   `ub +10 s`, send `/run UBT.go(20,1,"SAY")`. Step 4's first burst had the same gap
   but came after refused messages. Compare the two.
6. Say and emote together. Rest, then `/run UBT.go(20,1,"SAY","EMOTE")`. 15 ok in total
   means they share one limit; 20 means each has its own.
7. Short messages. Rest, then `/run UBT.go(20,0,"SAY")`. 15 ok means the limit counts
   messages, whatever their length. If all 20 arrived, rest and send 40.
8. Optional, whispers. Rest, then `/run UBT.go(20,1,"SAY","WHISPER")`: 10 says, then 10
   whispers to yourself. Compare completed outcomes with say alone; neither 15 nor 20
   arrivals by itself establishes how the limits interact over time.

Answers: how many messages Unbound may send at once, how long the rest has to wait, and
whether Unbound can work out that wait from the messages it sees.

## 10. Say recovery and whisper limit

This round checks say recovery and whisper throttling. It does not need a group.
Results are recorded in [forever-api.md](forever-api.md#sending-chat). Party-chat testing
is deferred until a group is available.

**Helper correction:** the original immediate totals ran before chat events arrived.
Those `0 ok, 0 limited` lines are not results. The helpers below now announce submission
and report outcomes only when requested. A snapshot can still be incomplete.

Use the `UBT` setup from 9.2. If you have reloaded since then, paste its five setup
lines again. Then paste these three overrides. The first records the burst size and
type, announces submission and starts the clock; it does not claim delivery:

```
/run local u=UBT u.r=function(n,a,b,t)u.n=n u.a=a u.b=b print("ub",n,a,b or"","submitted; gap",u.g)u.k(t)end
```

The manual snapshot, including elapsed time and unaccounted messages:

```
/run local u=UBT u.report=function()print(("ub +%.1f s %s%s: %d ok, %d limited, %d unaccounted %s"):format(GetTime()-u.t,u.a,u.b and"+"..u.b or"",u.p,u.d,u.n-u.p-u.d,u.e or""))end
```

The clock prints through `ub +11 s`:

```
/run local u=UBT u.k=function(t)for s=1,11 do C_Timer.After(s,function()if u.t==t then print("ub +"..s.." s")end end)end end
```

### Say recovery

For each trial, rest for 30 seconds with no chat, then send 15 says as a baseline.
Confirm all 15 numbered echoes arrive before the trial's target. If they don't, stop
that trial rather than overlap unresolved bursts. At the target, send 15 more says.
Use a separate rested trial for each target: `+2 s`, `+5 s`, `+8 s`, and `+10 s`.

For example:

```
/run UBT.go(15,0,"SAY")
```

Then at `ub +2 s`:

```
/run UBT.go(15,0,"SAY")
```

After the echoes or limit messages appear, take a snapshot:

```
/run UBT.report()
```

Repeat from a fresh 30-second rest for the other targets, only once the previous burst
is accounted for. `/run` itself does not count as chat. Note the reported gap and any
delay before you could press Enter: the timing is approximate. Stop if the client
reports an error or unexpected delayed messages; keep the screenshots.

### Self-whisper limit

After another 30-second rest, send 20 short whispers to yourself:

```
/run UBT.go(20,0,"WHISPER")
```

Take snapshots at roughly 3, 12 and 30 seconds, without sending another burst:

```
/run UBT.report()
```

`unaccounted` means neither an outgoing echo nor a refusal has been counted yet.
Don't resend that text: it might still arrive. Each self-whisper shows both received
and sent lines, but the watcher counts only the outgoing echo. Save the numbered
messages, snapshot lines and any throttle messages. If all 20 are accounted for, no
later snapshot is needed. If any remain unaccounted for at 30 s, report that rather
than treating them as refused. Do not escalate to a larger burst.

### Deferred: party chat

The party probes are in [check 14](#14-party-limits), run with another player. Use
that check's separate watcher: `UBT` does not register party echo events. No group
testing is needed for round 10 itself.

Answers: recovery at the sampled SAY intervals, and the observed delivery and refusal
timing of one self-whisper burst. These checks do not prove an exact reset mechanism
or which component delays whispers.

## 11. Sending from the pre-send event

Stage 0.3 sends every chunk from inside Blizzard's pre-send event (check 5), on the
Enter that sends the post. Then it empties the box, so Blizzard sends nothing. A post
that isn't sent in full goes into the chat box history, and Alt+Up brings it back.
This check tests those steps outdoors before any code relies on them. Pick a quiet
spot, and `/reload` first so a block would be recorded.

1. Register the test. Any message starting with `ubh` is sent three times from the
   event (`ubh 1`, `ubh 2`, `ubh 3`), in the box's chat type and language. Then the box
   is emptied:

   ```
   /run EventRegistry:RegisterCallback("ChatFrame.OnEditBoxPreSendText",function(_,e)local t=e:GetText()if t:find"^ubh"then for i=1,3 do C_ChatInfo.SendChatMessage(t.." "..i,e:GetChatType(),e.languageID)end e:SetText""end end,"UBTEST")
   ```

2. `/s ubh`. Do `ubh 1`, `ubh 2` and `ubh 3` arrive, in order, and nothing else (no
   plain `ubh`)? Any error or "Interface action failed"? Then `/reload`, register again
   and send `/e ubh`.
3. Language. Pick your other language in the chat box's language menu, then `/s ubh`.
   Do all three show that language? Switch back afterwards.
4. History. Open the box and press Alt+Up. Expect the `/run` line from step 1, not
   `/s ubh`: an emptied box adds nothing to the history. Press Escape.
5. Remove the test (or `/reload`):

   ```
   /run EventRegistry:UnregisterCallback("ChatFrame.OnEditBoxPreSendText","UBTEST")
   ```

6. A long post in the history. Lift the limits as in 2.2, then add a say of about 730
   characters to the history. The line is added one frame later, from a timer. Added
   straight from `/run`, it would sit behind the `/run` line, because Blizzard adds a
   typed command to the history after running it (that's how the first round of this
   step went wrong).

   ```
   /run local e=ChatFrame1EditBox e:SetMaxBytes(0)e:SetMaxLetters(0)e:SetVisibleTextByteLimit(0)
   ```

   ```
   /run C_Timer.After(0,function()ChatFrame1EditBox:AddHistoryLine("/s ub kept "..("lorem ipsum dolor "):rep(40))end)
   ```

   Open the box and press Alt+Up once. Is the box in Say mode, with the text starting
   `ub kept` and ending in `dolor`? **Press Escape; don't send.** Repeat with `/e` in
   place of `/s`: does the box switch to Emote? Then `/reload`, which restores the
   limits, and lift them again with the first line. Press Alt+Up a few times (the lift
   line and `/reload` come first, if the history survived): does the `/e ub kept` line
   come back, whole? Escape again.

Answers: whether one Enter can send every chunk from the pre-send event, and whether
the history can keep a post Unbound didn't send, and for how long. If step 2 is
blocked, 0.3 falls back to one chunk per Enter.

## 12. Long say and emote

The gate for stage 0.3: Unbound 0.3.0 sends a long say or emote on one Enter,
outdoors. Play as usual: Total RP 3 loaded, BugSack on, `taintLog` on (see "Before you
start"). Pick a quiet spot outdoors, out of combat. Wait about 15 s between posts: say
and emote share a limit of 15 messages in about 12 s, and the posts below add up.

The posts come from this line. It builds `n` numbered pieces of exactly 255 bytes
(`ub1/5 lorem ipsum …`), so the post splits into exactly `n` messages. A second later
it opens the chat box with the post. `c` is the chat command in front of it:

```
/run local n,c=2,"/s "local t={}for i=1,n do t[i]=("ub"..i.."/"..n.." "..("lorem ipsum dolor "):rep(15)):sub(1,255)end C_Timer.After(1,function()ChatFrameUtil.OpenChat(c..table.concat(t," "))end)
```

To change the post, edit only the values after `local n,c=`. `n=5` means
`local n,c=5,"/s "`, and `c="/e "` means `local n,c=2,"/e "`. Keep the comma and the
quotes.

1. `/reload`. `/ub` shows `v0.3.0`. Start the watcher from 8.1: it prints the chat type,
   the piece number and the bytes of every `ub…` message that comes back. Then open the
   box and `/dump` its limits with the line from 2.1: expect `0`, `0`, `0`.
2. Say. Run the line above (`n,c=2,"/s "`). The box opens in Say mode with the post.
   Press Enter. Do `ub1/2` and `ub2/2` arrive, in order? Does the watcher print `SAY`,
   `1`, `255` and then `2`? Unbound itself prints nothing. Open the box and press Alt+Up:
   is the post back, in Say mode? Press Escape. Then the same with `n=5` and `n=8` (the
   cap, 2,047 bytes).
3. Emote. The same with `c="/e "`: `n=2`, `5` and `8`. How do the emotes read with
   your name before each piece? Good enough for roleplay?
4. Language. Pick your other language in the box's language menu, then a say with
   `n=2`. Do both pieces show that language? Switch back afterwards.
5. Typographic characters and links. This opens a say of about 400 bytes with em
   dashes, curly quotes and ellipses:

   ```
   /run C_Timer.After(1,function()ChatFrameUtil.OpenChat("/s "..("ub \226\128\148 \226\128\156typographic\226\128\157 lorem\226\128\166 "):rep(12))end)
   ```

   The links come from your bags. **Open your bags first** (the bag button, or B
   before you open the chat box: with the box open, B types a letter). Then run the
   line. When the box opens with the post, hold Shift and click an item in your bags,
   such as your Hearthstone: its link appears in the text where the cursor is (at the
   end). Click inside the text to move the cursor, then Shift-click another item. Two
   or three links in different places, then Enter. Do the dashes, quotes and ellipses
   arrive intact? Are the links whole, coloured and clickable? Any error?

6. Over the cap: `n=9` (2,303 bytes). Press Enter. Nothing is sent, and Unbound says
   the post needs 9 messages. Open the box and press Alt+Up, then Enter: does Unbound
   say 9 again? If it sends anything, the history cut the line at 1,280 bytes.
7. A refusal. Run this line **once**, after a 15 s rest. It sends 14 short says
   (`ub fill 1` to `14`), and a second later opens the box with a 3-piece say. It
   replaces the post line for this step:

   ```
   /run for i=1,14 do C_ChatInfo.SendChatMessage("ub fill "..i,"SAY")end local t={}for i=1,3 do t[i]=("ub"..i.."/3 "..("lorem ipsum dolor "):rep(15)):sub(1,255)end C_Timer.After(1,function()ChatFrameUtil.OpenChat("/s "..table.concat(t," "))end)
   ```

   Press Enter as soon as the box opens. 14 + 3 is over 15, so expect `ub1/3` to arrive
   and two yellow system lines. About 3 s later, does Unbound say `The server refused 2
of 3 messages`? Does the watcher print only piece `1`? Alt+Up brings the whole post
   back. Escape.

   If Unbound says nothing, wait 15 s and run this probe. It sends 17 says and prints
   one line per system message: `during` or `after` the sends, whether the text
   equals `ERR_CHAT_THROTTLED`, and both lengths in bytes. `/reload` afterwards to
   remove it.

   ```
   /run local f,s=CreateFrame"Frame",1 f:RegisterEvent"CHAT_MSG_SYSTEM"f:SetScript("OnEvent",function(_,_,m)print(s and"during"or"after",m==ERR_CHAT_THROTTLED,#m,#ERR_CHAT_THROTTLED)end)for i=1,17 do C_ChatInfo.SendChatMessage("ub p"..i,"SAY")end s=nil
   ```

8. Other chat types. Whisper yourself: the post line with `n,c=2,"/w First Surname "`
   (your full name). Press Enter: nothing is sent, Unbound says long text is only split
   in say and emote, and there's no Lua error. Alt+Up: does it come back whole, as a
   whisper to you? Escape. If you're in a group, the same with `c="/p "`.
9. Everyday chat. `/s ub short` arrives as usual. Open the box and press Enter on
   nothing. `/ub`, and a mistyped command such as `/ubx`. Then `/reload` and post
   `n=2` in say once more. No errors anywhere.
10. Optional, other windows. If whispers open in their own chat window, click into
    its box and paste about 600 characters. Does it take all of them? Escape.
11. Optional, combat. During a fight with a low-level mob, post `n=2` in say. Does it
    arrive, or is it blocked ("Interface action failed", an error)? Either way, Alt+Up
    has the post.
12. Optional, a dungeon, out of combat. Open the box and `/dump` its limits: expect
    `1280`, `0`, `255`. Unbound stays off there: `/s ub short` goes out as usual.

Check BugSack. Then quit the game: the client writes `_forever_\Logs\taint.log` at
logout. Search it for `Unbound`. If there's no file, nothing was logged: level 1
records only blocked actions.

Answers: whether 0.3 passes its gate, whether the history keeps a line over 1,280
bytes, and whether Unbound can send in combat outdoors.

## 13. Long whispers

The gate for stage 0.4: Unbound 0.4.0 sends a long whisper on one Enter, at most 4
messages, and reports any problem with it. Same setup as check 12: Total RP 3 loaded,
BugSack on, `taintLog` on, outdoors and out of combat. Wait about 15 s between posts.
A second player helps with step 5; if no one is around, run the rest and mark 5
deferred.

The posts come from check 12's line, with `c` set to a whisper. For yourself that's
`n,c=2,"/w First Surname "` (your full name, as in check 3.1).

After a whisper burst Unbound waits up to 30 s for every piece's echo. It stays quiet
if they all come back. Otherwise it reports pieces refused, pieces to a player who
isn't online, and pieces that haven't shown up yet (they may still arrive).

1. `/reload`. `/ub` shows `v0.4.0`. Start this watcher, once. For every outgoing `ub…`
   whisper it prints the piece number, its bytes, the name the echo carries and the
   time:

   ```
   /run local f=CreateFrame"Frame"f:RegisterEvent"CHAT_MSG_WHISPER_INFORM"f:SetScript("OnEvent",function(_,_,t,n)local i=t:match"^ub(%d+)/"if i then print("INFORM",i,#t,n,GetTime())end end)
   ```

2. Yourself, `n=2`. Press Enter. Do both pieces arrive, in order? Each shows twice
   (received and sent). Does the watcher print `1` and `2`, each `255`? Note the name
   it prints. Wait 30 s: Unbound prints nothing. Alt+Up brings the post back as a
   whisper to you. Escape. Then the same with `n=3` and `n=4` (the cap, 1,023 bytes).
3. Over the cap: `n=5`. Nothing is sent, and Unbound says the post needs 5 messages
   and it sends at most 4. Alt+Up brings it back. Escape.
4. A name that isn't online: `n,c=2,"/w Nobody Nowhere "` (or any misspelled name).
   How many "No player named …" lines does the client print? Does Unbound print one
   line saying that player isn't online and 2 of 2 whispers didn't arrive? If it says
   instead, after 30 s, that 2 whispers haven't shown up yet, the name in the system
   line didn't match: keep a screenshot. Alt+Up brings the post back.
5. Another player: `n=2`, `3` and `4` to their full name. Do they get every piece,
   whole and in order? Unbound prints nothing. Once, type the name as
   `First-Surname`: same result?
6. Everyday chat. A short `/w First Surname ub short` goes out as usual, and Unbound
   says nothing. `/reload`, then `n=2` to yourself once more. No errors anywhere.
7. Optional, a crowded burst. After a 30 s rest, this sends 10 short self-whispers and
   a second later opens the box with a 4-piece whisper to you. It replaces the post line:

   ```
   /run local w=NameUtil.GetUnmodifiedUnitFullName("player")for i=1,10 do C_ChatInfo.SendChatMessage("ub fill "..i,"WHISPER",nil,w)end local t={}for i=1,4 do t[i]=("ub"..i.."/4 "..("lorem ipsum dolor "):rep(15)):sub(1,255)end C_Timer.After(1,function()ChatFrameUtil.OpenChat("/w "..w.." "..table.concat(t," "))end)
   ```

   Press Enter as soon as the box opens. Note which pieces arrive and when, any yellow
   system lines, and what Unbound says within 30 s. Don't resend anything.

Check BugSack and `taint.log` as in check 12.

Answers: whether 0.4 passes its gate, the name format in whisper echoes and in the
"No player named" line, and how a 4-piece whisper behaves after other whispers.

## 14. Party limits

The deferred party part of check 10, before building stage 0.5. These probes send
directly through the API; they do not enable long party posts in Unbound. Use a
quiet spot outdoors, out of combat, in a normal party with one willing player.
Stay nearby and use characters who understand the sender's default language, so both
can read the say, emote and party messages. Keep Total RP 3 and your usual addons loaded.

Only one player runs the sender below. The other watches the received messages and
notes their order, missing numbers and delays; they don't need Unbound or the helper.
Don't send unrelated chat during a trial, including whispers. A throttle line has no
message ID, so other sends would make its count ambiguous.

### Setup

`/reload`, then enable `taintLog` and check BugSack as in "Before you start". Paste
these ten lines in order, once per reload. They are temporary test helpers, separate
from the addon. If any line raises an error, stop and keep it rather than running
an incomplete setup. The watcher handles both party echo events, matches your GUID
and exact test text, and counts each piece only once.

The frame, followed by its events (an unavailable event reports an error):

```
/run local u={id=0,me=UnitGUID("player")}UBP=u u.f=CreateFrame("Frame")
```

```
/run local u=UBP for e in("SAY EMOTE PARTY PARTY_LEADER SYSTEM"):gmatch("%S+")do local ok,err=pcall(u.f.RegisterEvent,u.f,"CHAT_MSG_"..e)assert(ok,err)end
```

The echo handler prints the event, piece number, bytes and elapsed seconds. Repeated
echoes are printed again, but don't increase the total:

```
/run local u=UBP u.echo=function(e,m,g)if issecretvalue(g)or g~=u.me then return end local i=u.want[m]if not i then return end print("ubp echo",e,i,#m,GetTime()-u.t)if not u.seen[i]then u.seen[i]=true u.p=u.p+1 end end
```

The event handler ignores secret text and counts the exact throttle system line:

```
/run local u=UBP u.f:SetScript("OnEvent",function(_,e,m,...)if not u.t or issecretvalue(m)then return end if e=="CHAT_MSG_SYSTEM"then if m==ERR_CHAT_THROTTLED then u.d=u.d+1 end else u.echo(e,m,select(11,...))end end)
```

The numbered message includes a trial ID. Length `0` is just the label; `1` fills it
to exactly 255 bytes. A new trial resets the counts and ignores older echoes:

```
/run local u=UBP u.m=function(i,n,L)return(("ubp%d:%d/%d"):format(u.id,i,n)..(" lorem ipsum dolor"):rep(15*L)):sub(1,255)end
```

```
/run local u=UBP u.start=function(n)local t=GetTime()u.g=u.t and t-u.t or"-"u.id=u.id+1 u.t=t u.n=n u.p=0 u.d=0 u.want={}u.seen={}end
```

The send guard and single-piece sender:

```
/run UBP.check=function(n)assert(n>=1 and n<=20 and n%1==0,"Use 1-20 messages")assert(IsInGroup()and not IsInInstance()and not C_ChatInfo.InChatMessagingLockdown(),"Need a party outdoors, without lockdown")end
```

```
/run local u=UBP u.send=function(i,n,L,c)local m=u.m(i,n,L)u.want[m]=i C_ChatInfo.SendChatMessage(m,c)end
```

The burst sender. A second chat type puts the second half of the messages in that
type. It prints the gap in seconds since the previous burst (`-` for the first).
All calls run on this Enter, never on a timer:

```
/run local u=UBP u.go=function(n,L,a,b)u.check(n)u.start(n)for i=1,n do u.send(i,n,L,b and i>n/2 and b or a)end print("ubp",u.id,n,a,b or"","submitted; gap",u.g)end
```

The manual snapshot, not a delivery guarantee:

```
/run local u=UBP u.report=function()assert(u.t,"Run a trial first")print("ubp",u.id,"elapsed",GetTime()-u.t,"echoes",u.p,"throttle lines",u.d,"no echo",u.n-u.p)end
```

### Trials

**Rest** for at least 30 s with no outgoing chat before each independent trial.
After a burst, take a snapshot at roughly 3 s, then at 12 and 30 s if anything has
not echoed:

```
/run UBP.report()
```

Save the numbered messages and snapshots on the sender's side and the order on the
receiver's side. `no echo` includes any refused pieces: it means no echo was observed,
not proof that a message failed. If the echoes plus throttle lines still don't
account for the burst at 30 s, or exceed its size, stop and keep the evidence.
Don't overlap unresolved trials or resend missing text. Unexpected delays, reordering,
errors, a silence warning or a disconnect also mean stop; don't try larger bursts.

1. **Current-build safety.** Before the API probes, finish the deferred party part of
   check 12.8: use check 12's post-opening line with `n,c=2,"/p "`. On the current
   0.4 build, Enter sends nothing, Unbound explains that party isn't supported yet,
   and Alt+Up brings the whole post back in Party mode. Press Escape.
2. **Both roles.** After a rest, run:

   ```
   /run UBP.go(2,0,"PARTY")
   ```

   As leader, expect `CHAT_MSG_PARTY_LEADER`; as a member,
   `CHAT_MSG_PARTY`. Swap leadership, rest and repeat. Both players should see
   pieces 1 and 2, in order. Only the original sender runs the helper.
3. **Proposed cap, full-length pieces.** After a rest:

   ```
   /run UBP.go(8,1,"PARTY")
   ```

   Both players should see all eight in order; each echo should show 255 bytes.
   Rest, swap leadership and repeat. This checks an API burst, not Unbound's
   splitter or pre-send hook.
4. **Party-only limit.** After another rest, one bounded burst:

   ```
   /run UBP.go(20,0,"PARTY")
   ```

   Record prompt echoes, any later echoes, and throttle lines through the snapshots.
   If all 20 arrive, don't escalate: that is enough to rule out a simple rested
   15-message cap for this trial, not to call party unlimited.
5. **Interaction with say/emote.** Each row is a separate rested trial of 20 short
   messages: ten of the first type, then ten of the second.

   | Command | Sends |
   | ------- | ----- |
   | `/run UBP.go(20,0,"SAY","PARTY")` | 10 say, then 10 party |
   | `/run UBP.go(20,0,"PARTY","SAY")` | 10 party, then 10 say |
   | `/run UBP.go(20,0,"EMOTE","PARTY")` | 10 emote, then 10 party |
   | `/run UBP.go(20,0,"PARTY","EMOTE")` | 10 party, then 10 emote |

   Keep the event names and piece numbers, not just totals. Fifteen echoes would
   be consistent with a shared cap; twenty would rule out a simple shared cap of
   fifteen for that burst. Neither establishes the complete throttle mechanism.
6. **Two cap-sized posts close together.** Only if the earlier trials had no delayed
   or unresolved outcomes. Rest, then send eight short party messages:

   ```
   /run UBP.go(8,0,"PARTY")
   ```

   If all eight echo before 2 s, run that line again at roughly 2 s. Otherwise skip
   this trial; don't overlap outstanding sends. Record the second burst's outcome
   as above. From a fresh rest, repeat the pair at roughly 12 s instead. Use
   `UBP.report()` to check elapsed time if needed, and keep the actual gap printed
   by the second burst. This tests the proposed eight-piece cadence, not an exact
   reset boundary.

Check BugSack and `taint.log` as in check 12. `/reload` removes `UBP` and its watcher.
Keep the client build, sender's role, trial ID, gap, sender's echoes and receiver's
order with the results.

Answers: whether an eight-piece party burst is a reasonable cap; observed ordering,
delays, refusals and interaction with say/emote; both party echo event names. Stage
0.5's gate is [check 15](#15-long-party-messages). Step 1 expects Unbound 0.4: from 0.5
on, the post is sent.

## 15. Long party messages

The gate for stage 0.5: Unbound 0.5.0 sends a long party message on one Enter, at
most 8 messages, like a say. Same setup as check 12: Total RP 3 loaded, BugSack on,
`taintLog` on, outdoors and out of combat. Form a normal party with one other player
nearby, someone whose character reads your default language. They watch what arrives
and in what order; they don't need Unbound. Wait about 15 s between posts. Party's own
limit is unmeasured beyond a rested burst of 20.

The posts come from check 12's line, with `c="/p "`: `n,c=2,"/p "`. Only the sender
posts `ub…` text.

1. `/reload`. `/ub` shows `v0.5.0`. Start this watcher, once. For every `ub…` party
   message it prints the event (`PARTY` or `PARTY_LEADER`), the piece number, its bytes
   and the time:

   ```
   /run local f=CreateFrame"Frame"f:RegisterEvent"CHAT_MSG_PARTY"f:RegisterEvent"CHAT_MSG_PARTY_LEADER"f:SetScript("OnEvent",function(_,e,t)local i=t:match"^ub(%d+)/"if i then print(e:sub(10),i,#t,GetTime())end end)
   ```

2. As leader, `n=2`. The box opens in Party mode with the post. Press Enter. Do both
   players see `ub1/2` and `ub2/2`, in order? Does the watcher print `PARTY_LEADER`,
   `1`, `255` and then `2`? Unbound itself prints nothing. Open the box and press
   Alt+Up: is the post back, in Party mode? Escape. Then the same with `n=5` and `n=8`
   (the cap, 2,047 bytes).
3. Swap leadership. As a member, `n=2` and `n=8`. The watcher prints `PARTY`. Same
   questions as step 2.
4. Language. Pick your other language in the box's language menu, then `n=2`. Do both
   pieces show that language? Switch back afterwards.
5. Over the cap: `n=9` (2,303 bytes). Press Enter. Nothing is sent, and Unbound says
   the post needs 9 messages and it sends at most 8. Open the box, Alt+Up: the post is
   back in Party mode. Escape.
6. Everyday chat. `/p ub short` goes out as usual, and Unbound says nothing. Open the
   box and press Enter on nothing. Then `/reload` and post `n=2` once more. No errors
   anywhere.
7. Optional, outside a group. After the party disbands, `n=2` once more. The box opens
   in Party mode. Press Enter: what does the client print, and how many times? Any Lua
   error? Alt+Up has the post. Escape.

Check BugSack and `taint.log` as in check 12.

Answers: whether 0.5 passes its gate, both party echo event names under Unbound, and
what a long party post does outside a group.

## Afterwards

- Note the client build from `/dump GetBuildInfo()` next to the results.
- Quit the game, which writes `taint.log` and BugGrabber's file to disk. `taintLog`
  isn't saved, so it's off next time. To keep playing instead: `/console taintLog 0`,
  then `/reload`.
