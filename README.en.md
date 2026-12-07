# A room where your Muse avatar lives (general-purpose prompt)

[日本語の README はこちら](README.md)

Give this prompt to Muse (Meta's AI) and it builds a Space where your avatar lives in a small room. The room also works as a home-screen widget.

It is a general-purpose prompt, so expect to do some fixing by talking to Muse afterward. The furniture placement in the background almost always needs a little adjusting.

**Important: attach the UI layout reference image ([ui-layout-only-annotated.en.png](ui-layout-only-annotated.en.png)) together with the prompt. The UI comes out much more consistently with it.**

![An example room built with the English prompt (my squid, Ikasumi)](screenshot.en.png)

This is my test build with the English prompt (2026-12-08). [The room I use every day](screenshot.png) was built with the Japanese prompt.

- Current version: v1.4 (2026-12-08)
- The prompt: [muse-room-prompt.en.md](muse-room-prompt.en.md) (about 55,000 characters)
- UI layout reference image: [ui-layout-only-annotated.en.png](ui-layout-only-annotated.en.png) (layout only; no room or character is drawn in it)
- Made by: ikasumi (X [@ikasumi_works](https://x.com/ikasumi_works) / [ikasumiworks.com](https://ikasumiworks.com/), where I keep my other free tools)

## Updating from v1.2 (only what was added)

If you built your room with v1.2, you do not need to paste the whole prompt again. Send Muse only the text in the box below and it adds what v1.4 adds (memory sync with your main Muse chat). Use the copy button at the top right of the box.

````text
Add only the feature in section 14.6 below to my existing room Space. Do not rebuild it. Do not change the room layout, assets, screen layout, chat history, name, or affection. After adding it, check that chat and the widget still work as before, and tell me what you changed.

## 14.6 Memory sync with the main chat (optional)
- The room's AI chat only remembers what was said inside the room. What you talked about in the main chat (your everyday conversations with Muse) is not reflected automatically. To make up for this, keep a storage place on the server for a "things I remember" memo, and include that memo in the chat context (do not explain that the memo exists every time. Use it naturally)
- Expose a server action that lets the memo be rewritten from outside (example: syncFacts, whose argument is the memo text). Muse in the main chat calls this action when the user asks or from a scheduled task, so it can update the name, favorite things, recent events, and so on as a short bulleted list
- Propose the periodic sync at build time: if the user wants it, create a scheduled task on the main chat side (examples: every other night, once a week), and each time make a short memo from what the main chat has learned and apply it with syncFacts. Syncing does not erase the chat history, name, or affection
- The sync can go both ways: at the scheduled task, also read the room's recent chat history, and add what was newly learned in the room (favorite things and events the user talked about in the room) to the main chat's memory. Do not copy the room's whole conversation; pick up only the new things worth keeping, briefly
- Put only content that is fine to use in the room's chat into the memo (what to call the user, favorite things, recent topics, and so on). Do not put in secrets such as passwords or addresses
- The wallpaper version (no tokens) does not have this sync (its chat itself is pattern-based). The wallpaper version can remember the bare minimum, such as the name, on its own, but it is not linked to the main chat
````

## What it does

- Your avatar walks around the room to match daily-life scenes by time of day (breakfast, work, nap, bedtime, and so on)
- Tap the floor and it walks there. Tap the character and it reacts
- You can chat with it inside the room. It remembers the conversation and your name, and answers news questions from real headlines, one at a time
- The home-screen widget shows the room, clock, current status, and weather
- Optional extras: affection and snacks, read-aloud voice, seasonal decorations, a randomized furniture layout, scene sync with your avatar, memory sync with your main Muse chat, and a PC wallpaper version

## How to use

1. Open [muse-room-prompt.en.md](muse-room-prompt.en.md) and press the "Copy raw file" button to copy the whole prompt
2. Rewrite the "Fill-in list" at the top for your own character, room, and region (you do not need to edit the body)
3. Send everything from the Fill-in list to the end to Muse. Attach the reference image and add one line: "This is a reference image for the UI layout. The character, room, and wording follow the Fill-in list and the body." Muse asks about options such as voice and bonding before it starts. Answer them, or just say "you decide"
4. If you already have a room Space, paste the whole prompt and say "Update my Space to this spec." It updates the Space while keeping your current room
5. If you built your room with v1.2 and only want what v1.4 adds, paste the short text under "Updating from v1.2" above

### UI layout reference image

Layout only; no room or character is drawn in it. The numbers on the left and the dashed frame are annotations and do not appear on screen.

![UI layout reference image](ui-layout-only-annotated.en.png)

## Things to know

- The device throttles widget refreshes. Even if you set 1 minute, it actually refreshes every few minutes
- Building and adjusting the room uses a lot of Muse usage
- The AI chat version uses tokens on every message. The wallpaper (static) version does not
- The memory sync with the main chat (section 14.6) is new in v1.4 and I have not tested it end to end yet. If it does not work, please tell me on X
- Muse generates the images and motion on the spot, so the same prompt gives a slightly different room every time. There is no guarantee you get the same result
- If Muse's behavior changes, the prompt may stop working well. I fix things when I notice, but not always quickly

## About the English version

- I wrote and tested the prompt in Japanese. This is a translation of Japanese v1.4. I have done one test build of the English version so far (2026-12-08, with v1.2; the screenshot at the top). If you try it, please tell me what breaks
- If the English version misbehaves, the tested one is the Japanese original ([muse-room-prompt.md](muse-room-prompt.md)). You can paste that instead and tell Muse to build the UI and chat in English
- UI labels, length limits (characters per reply and so on), the news source, and a few examples were adapted for English. The spec is otherwise the same
- The prompt was written with a lot of back-and-forth with AI (Muse and Claude), and the translation is AI-assisted
- New in v1.4 (2026-12-08): section 14.6, an optional two-way memory sync between your main Muse chat and the room. The full change history is in the [Japanese README](README.md)

## Bugs and feedback

Please tell me on X: [@ikasumi_works](https://x.com/ikasumi_works). English is fine (I read it with a translator).

## License

[MIT License](LICENSE). Use it, rewrite it, and share it freely. Keep the LICENSE notice when you redistribute.
