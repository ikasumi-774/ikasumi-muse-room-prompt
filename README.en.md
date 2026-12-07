# A room where your Muse avatar lives (general-purpose prompt)

[日本語の README はこちら](README.md)

Give this prompt to Muse (Meta's AI) and it builds a Space where your avatar lives in a small room. The room also works as a home-screen widget.

It is a general-purpose prompt, so expect to do some fixing by talking to Muse afterward. The furniture placement in the background almost always needs a little adjusting.

**Important: attach the UI layout reference image ([ui-layout-only-annotated.en.png](ui-layout-only-annotated.en.png)) together with the prompt. The UI comes out much more consistently with it.**

![An example room (my squid, Ikasumi)](screenshot.png)

The screenshot is from my own room, which was built with the Japanese prompt, so its UI text is in Japanese.

- Current version: v1.2 (2026-12-07)
- The prompt: [muse-room-prompt.en.md](muse-room-prompt.en.md) (about 53,000 characters)
- UI layout reference image: [ui-layout-only-annotated.en.png](ui-layout-only-annotated.en.png) (layout only; no room or character is drawn in it)
- Made by: ikasumi (X [@ikasumi_works](https://x.com/ikasumi_works) / [ikasumiworks.com](https://ikasumiworks.com/), where I keep my other free tools)

## What it does

- Your avatar walks around the room to match daily-life scenes by time of day (breakfast, work, nap, bedtime, and so on)
- Tap the floor and it walks there. Tap the character and it reacts
- You can chat with it inside the room. It remembers the conversation and your name, and answers news questions from real headlines, one at a time
- The home-screen widget shows the room, clock, current status, and weather
- Optional extras: affection and snacks, read-aloud voice, seasonal decorations, a randomized furniture layout, scene sync with your avatar, and a PC wallpaper version

## How to use

1. Open [muse-room-prompt.en.md](muse-room-prompt.en.md) and press the "Copy raw file" button to copy the whole prompt
2. Rewrite the "Fill-in list" at the top for your own character, room, and region (you do not need to edit the body)
3. Send everything from the Fill-in list to the end to Muse. Attach the reference image and add one line: "This is a reference image for the UI layout. The character, room, and wording follow the Fill-in list and the body." Muse asks about options such as voice and bonding before it starts. Answer them, or just say "you decide"
4. If you already have a room Space, paste the whole prompt and say "Update my Space to this spec." It updates the Space while keeping your current room

### UI layout reference image

Layout only; no room or character is drawn in it. The numbers on the left and the dashed frame are annotations and do not appear on screen.

![UI layout reference image](ui-layout-only-annotated.en.png)

## Things to know

- The device throttles widget refreshes. Even if you set 1 minute, it actually refreshes every few minutes
- Building and adjusting the room uses a lot of Muse usage. I ran out of my weekly limit while working on this
- The AI chat version uses tokens on every message. The wallpaper (static) version does not
- Muse generates the images and motion on the spot, so the same prompt gives a slightly different room every time. There is no guarantee you get the same result
- If Muse's behavior changes, the prompt may stop working well. I fix things when I notice, but not always quickly

## About the English version

- I wrote and tested the prompt in Japanese. This is a translation of Japanese v1.2. I have not been able to test the English version myself yet, because I ran out of my weekly Muse usage while working on the original. If you try it, please tell me what breaks
- If the English version misbehaves, the tested one is the Japanese original ([muse-room-prompt.md](muse-room-prompt.md)). You can paste that instead and tell Muse to build the UI and chat in English
- UI labels, length limits (characters per reply and so on), the news source, and a few examples were adapted for English. The spec is otherwise the same
- The prompt was written with a lot of back-and-forth with AI (Muse and Claude), and the translation is AI-assisted
- The change history is in the [Japanese README](README.md)

## Bugs and feedback

Please tell me on X: [@ikasumi_works](https://x.com/ikasumi_works). English is fine (I read it with a translator).

## License

[MIT License](LICENSE). Use it, rewrite it, and share it freely. Keep the LICENSE notice when you redistribute.
