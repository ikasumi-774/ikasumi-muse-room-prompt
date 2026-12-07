# General-purpose prompt for building a Space where your avatar lives (v1.4, English)

## How to use
1. Rewrite the "Fill-in list" below to match your own character, room, and region. (You do not need to edit the body. The body is built from the Fill-in list.)
2. Send everything from the Fill-in list to the end to Muse.
3. You do not need to attach an image of your character (Muse generates the sprites from your avatar's design). If your avatar changes its look by time of day, attaching an image of its base design is safer (when you attach it, add one line: "This is the character's base design").
4. Sections marked "optional" can be deleted if you don't need them (everything else still works without them).
5. If you already have a room Space, paste this whole prompt and say "Update my Space to this spec." It is then applied as a diff to your existing Space (section 19). In that case, still rewrite the Fill-in list to match your current room.
6. Attaching the UI reference image (the layout-only image distributed with this prompt, "ui-layout-only-annotated.en.png"; it contains no room and no character) makes the layout in section 12 come out more reliably. When you attach it, add one line: "This is a reference image for the UI layout. The character, room, and wording follow the Fill-in list and the body." If you use a screenshot of your own room as the reference instead, the character and room in it tend to get copied. If you do use one, hide personal information such as names, region, and chat content, and always add the same line.

## Fill-in list
Every example below only shows how to write the item. Rewrite all of them for your own avatar and room (do not leave the example text as it is).
- Character name: your avatar's name. Example: "Mochi"
- Canonical design: a short list of visual traits (color, body shape, eyes, mouth, limbs or ears, texture, and so on. If there is something you do not want drawn, write "no ..."). Example: "a round white rabbit / eyes are two black dots / mouth is one small line / long ears with pink tips / fluffy fur"
- Room theme: the mood of the room. Examples: "a cabin in the forest", "a room on a spaceship", "a small room under the sea"
- Furniture: what you want in the room. If you want one item to be the "signature spot" that the character climbs onto and sits on, add it. Example: "window, bed, desk, bookshelf, rug, plant (signature spot: a big cushion)"
- Region: the region used for the weather. Example: "London"
- Catchphrases: things the character likes to say. They are mixed into tap bubbles and chat. If a word's meaning is hard to guess, add the meaning in parentheses. Example: "Morning! / Thanks! / OK! / Hehe / Mnya... (sleepy)"
- Personality: character and way of speaking. Example: "Like an easygoing friend. Speaks in short, gentle English."

----------

I want you (Muse) to build a Space where my avatar lives in a room. I also want real AI chat inside the room. What follows is the complete spec. If I already have a room Space and I say "update it", do not build a new one: update the current Space as described in section 19.

## 0. Options to ask before building
These depend on personal taste, so ask them all together before you start building, and then decide (present each with a recommendation). Use the answers in each section (do not ask again in each section):
- Voice (read aloud): on / off (recommended: off. It can be added later). If on, propose a voice style inferred from the character's design and personality (cute and high / calm and low / energetic, and so on) and let the user choose (section 14.5)
- Bonding: none / affection only / with growth (recommended. Reactions and lines increase) (section 10.5)
- Widget refresh interval: 5 min (recommended) / 15 min / 30 min / 1 min (section 15)
- Randomized furniture layout: yes (recommended. Every person gets a different room) / no (as specified) (section 3.5)
- Seasonal decorations: on (recommended) / off (section 3.6)
- Scene sync with the avatar: yes (recommended) / no (ask only if the avatar changes its look by time of day) (section 4)
- Also build a PC wallpaper version (static version): yes / no (recommended: no. It can be added later) (section 18)

You may skip asking only if the user says "you decide." In that case, build with the recommended choices above. When updating an existing Space, the rules in section 19 take priority.

## 1. Character
- My avatar's base design is the canonical design. Never change it: see "Canonical design" in the Fill-in list. Generate the sprites from the avatar's design
- The eyes in sleeping scenes follow the canonical design (a character that can be drawn with closed eyes may close them. If the eye shape is fixed and closed eyes would make it look like a different character, keep them open)
- Check every asset against the reference image (= the avatar's base design. If an image was attached as the character's base design, use that image). The UI reference image (section 12) is not the reference image. Do not use any character or art shown in it to judge the canonical design. If the face, shape, eye size, or texture drifts from the canonical design, redo the asset. Do not check by visual impression alone; where possible also check with numbers (eye width and so on)
- Do not bake text or symbols (Zzz, sparkles, and so on) into sprites. Float Zzz on the screen side. If an asset arrives with an opaque white background, cut the background to transparent before using it (no white rectangles)

## 2. Room
- Theme: "Room theme" in the Fill-in list
- Furniture: "Furniture" in the Fill-in list. The layout is the same at every time of day
- Make three backgrounds, day / evening / night: the same room with only the light changed
- Create the look of the room, furniture, and character entirely with image generation. Do not substitute CSS or SVG shapes (rectangles, circles, lines) for the room or furniture (it looks flat and cheap). Shapes may be used only for UI such as speech bubbles, the clock, and buttons, and for contact shadows, Zzz, and small theme effects (bubbles, light, leaves, and so on)
- Make it look like a 2.5D dollhouse: create depth with the perspective of the floor and walls (smaller toward the back), the thickness, shading, and contact shadows of the furniture, and three-dimensional shading on the character. Match the art style (texture, light direction, color) of the background, furniture, and character so the character alone does not stand out. Do not make it a flat vector illustration. Note: if the avatar is originally drawn in a flat style, do not change the character's style (the canonical design in section 1 takes priority); match the room and furniture to the character's style instead
- Split furniture into two kinds. "Furniture the character walks behind" (a desk and so on) also gets a front-only foreground image (so it can be layered in front according to depth to create front/back order). "Furniture to climb and sit on" (the character's signature spot: the item named in "Furniture" in the Fill-in list. If none is named, pick one that fits the room theme. Examples: a big cushion, a tree stump, a treasure chest) is not made a foreground, so the character can sit on top (if a foreground hid it, the sitting pose would not be visible)
- Small effects for atmosphere: choose to fit the theme (for example, bubbles and shimmering light for the sea, dappled sunlight and drifting leaves for a forest, twinkling stars for a night sky). Do not animate them in the widget render (see below)

## 3. Daily-life scenes (switch by time)
- Example: 6:00 stretching / 8:00 breakfast / 10:00 work / 12:00 lunch / 13:00 snack / 14:00 nap / 15:00 music / 16:00 cooking / 17:00 tea / 18:00 games / 19:00 reading / 20:00 after a bath / 21:00 hot milk / 22:00 gazing out the window / 23:00 bedtime
- Give each scene a "current status" (example: Asleep in bed) and a "one-liner" (example: Good night)
- If you use the sync in section 4, prepare every scene in the pools as a room scene even if it is not in the timetable above (example: nightcap. Give it a place, a current status, and a one-liner too)
- The character is in the place that fits the scene (sleeping → on the bed, work → at the desk, gazing → by the window, reading → in front of the bookshelf)
- The sleeping pose is lying down in the sleeping place with the head on the pillow. Room layouts differ per person, so read the position and direction of the pillow from the background image (which end is the head end) and set the direction (flip horizontally if needed) and position of the sleeping sprite so the head is at the pillow end and the feet at the foot end. Align the body with the long axis of the bed. If the sleeping place is a hammock, lie along its curve; if it is an indoor tent, the head goes toward the entrance (the type of sleeping place is a random element in section 3.5). The nap is a pose leaning on the pillow, with the head supported by the pillow (do not force a lying-down asset)
- The time-of-day chip (Morning / Day / Evening / Night) and the background brightness (day / evening / night) switch by the clock

## 3.5 Randomized furniture layout (optional; decided at first build)
So that the room looks different for each person who uses this prompt, decide the furniture layout randomly at build time. Once decided, the layout is fixed as that person's room (changing every day would feel restless, so do not rotate it daily):
- Make the background an "empty shell of the room" (walls, floor, window, roughly) and prepare the bed, desk, bookshelf, signature-spot furniture, rug, plant, lamp, and so on as separate transparent sprites (plus front images for furniture that needs a foreground layer)
- Match the furniture sprites to the day / evening / night light as well (either prepare three per time of day, or apply the same brightness and color correction as the character). Do not let the furniture alone stay at daytime brightness
- Do not make the layout fully random. Create 3–4 layout patterns that work and pick one of them at random (never create layouts where furniture overlaps or the walkway is blocked). Also randomize left/right mirroring (bed on the right or left), swapping the desk and bookshelf, the rug position, where the plant and small items go, the room's accent color, and so on
- Choose by generating random numbers in code (number each option and pick by the number that comes up). Record the chosen layout, and re-roll only when the user says "change the layout"
- The type of sleeping place is also a random element: bed / hammock (hung, sways while sleeping) / indoor tent (sleeps inside, face visible at the entrance) / futon on the floor, and so on. Match the sleeping pose to the type (hammock: lie along the curve; tent: head toward the entrance; futon: head on the pillow). Only offer types that fit the theme (for example, a hammock is natural in a sea or tropical room, a tent in a camping-style room)
- Compute waypoints (walking routes, climb up/down points, home positions) and foreground overlap from the chosen layout. Do not hard-code coordinates
- When the bed direction changes, the pillow direction changes too, so make the sleeping pose direction (head at the pillow end) follow the layout
- Use the same layout in the widget render

## 3.6 Seasonal decorations (optional)
- Seasonal decorations can switch by date: Dec 1–25 Christmas (tree + wreath), Dec 26–Jan 7 New Year, late March–early April spring blossoms, July–August summer (wind chime, sunflowers), October Halloween (pumpkin), otherwise no decorations. Swap in the holidays and seasons that fit the "Region" in the Fill-in list
- Mixing a tiny version of the character into the decorations makes them more lovable (examples: the character as a tree ornament, or a tiny character sitting on top of a New Year decoration)
- Do not float a decoration as a small separate sprite (placing one on a shelf tends to look like it is floating). Replacing an existing ornament (a plant and so on) with the seasonal item makes size, perspective, and light match naturally (example: the plant's place becomes the Christmas tree). With the furniture-sprite method (section 3.5), swap the ornament's sprite for a seasonal sprite at the same position, size, and light. If the ornament sits on the floor, the seasonal version also sits on the floor (do not put it on the signature spot or on furniture). With the baked-background method, prepare a set of season × time-of-day (day / evening / night) backgrounds and switch by date
- Decorations on the floor (tree and so on) are obstacles for walking routes (stopping next to them is fine). Wall and shelf decorations are not obstacles
- Small blinking such as tree lights is for the main view only (do not animate it in the widget render). Prepare seasonal versions of the small widget backgrounds too, and draw the widget with that season's decorations in place
- If you also pass the season into the chat context, replies can mention it naturally (example: talking about the tree in December)

## 4. Sync the avatar and the scene (seed method; optional)
If the Muse avatar itself changes its look by time of day (rotation), putting the room character in the same scene makes it feel like the avatar's other self. How to keep them aligned with no network calls:
- During the day (the 8:00–20:00 hours), pick one scene per 2-hour slot (8, 10, 12, 14, 16, 18, 20). Each slot covers 2 hours (only the 20 slot covers the single 20:00 hour). Choose with a deterministic random number seeded by "date + slot" (example: hash the string "YYYY-MM-DD-slot" with FNV-1a 32-bit, draw one random number with mulberry32, and pick from the pool by the index floor(random × pool size))
- Count the date and slot in the local time of the "Region" in the Fill-in list. If the avatar-side scheduled job runs on another clock (UTC and so on), convert to local time before computing (otherwise the two drift at the date boundary)
- The avatar-side rotation (scheduled job) and the room side (both Spaces) choose with exactly the same algorithm and exactly the same pools (including order). This keeps them in the same scene at all times with no network calls
- Example pools: 8=[breakfast] (fixed) / 10=[work, music, stretching] / 12=[lunch, snack, work] / 14=[nap, music, games, snack] / 16=[cooking, tea, reading, games] / 18=[games, reading, cooking, tea] / 20=[after a bath, hot milk, window, nightcap]
- Put only "scenes that both the avatar and the room can express" into the pools (remove from the avatar-side candidates any scene the room does not have. If you put a scene that is not in the section 3 timetable into a pool, create that scene on the room side too)
- Night (the 21:00–7:00 hours) is outside the sync; the room simply follows the normal timetable (21:00 hot milk, 22:00 window, 23:00 bedtime, 6:00 stretching)
- After implementing, verify that the avatar side and the room side pick the same thing for specific dates and slots (example: for 2026-12-07, the 12 slot is "snack" on both). Leave the expected values for this check in a code comment or a test
- Even after previewing other scenes, "Back to now" must return to the synced scene

## 5. Movement (walking around) — the core
- Scene changes are never a "vanish → appear" teleport. The character walks to the next place with little hops
- It has a position (x, y) and a depth. Size changes with depth (smaller at the back, larger at the front). Foreground layers (furniture it walks behind, such as the desk) are layered or not according to the character's depth. Furniture to climb and sit on (the signature spot) is not a foreground
- While moving, switch sprites by direction: sideways → side view (flip for left), toward the back → back view (diagonal → back three-quarter view), toward the front → front view. Switch in the middle of a hop
- Floor paths avoid furniture (a lane that passes in front of the bed, desk, and signature spot). It gets onto the bed and desk by the route "step in front → climb up", and comes down by the same route. When getting up from the bed, it first stands up on the bed and then climbs down
- On arrival, swap to the scene pose in the middle of the last hop, and squash slightly on landing
- The movement engine advances only by "the delta of a single clock" (mixing several clocks makes the character fly off). Put an upper limit on the delta
- While walking, the contact shadow shrinks and fades in time with the hops
- Priority of motion: chat (section 10) > tap-to-move (section 6) > scene change > roaming (section 7) > idle gestures (section 9). If a scene change time arrives during chat or tap-to-move, finish that first and then walk to the new scene

## 6. Tap-to-move
- Tapping the floor makes the character walk there (the inside of furniture cannot be tapped. If the tap overlaps furniture, shift the target to the floor in front of it)
- On arrival it reacts a little (a hop + a one-line bubble + a momentary surprised face → happy face). After a while it returns to its original scene position
- Tapping the character itself makes it hop and show a catchphrase bubble (while sleeping: a small stir + a sleepy word)
- During bedtime and nap, tapping the floor does not make it walk (it only stirs a little)

## 7. Autonomous roaming
- In free scenes (meals, music, tea, reading, and so on), the character wanders around the room on its own. Keep the frequency low (about once every 45–90 seconds) and choose destinations from all waypoints (by the window, in front of the signature spot, beside the plant, in front of the bookshelf or desk, beside the bed, the rug, and so on). Favor medium-to-long moves, and mix in walks that cross the whole room
- If there is a place that serves as the character's "home spot" (the signature spot in section 2), make it a destination to climb and sit on. It hops up and down from the step in front, and once seated it faces front and stays for a while
- At a destination it rests 6–15 seconds: faces front, does 1–2 idle gestures, and occasionally makes a thoughtful face
- It must not go straight back to where it was. The place it arrived at becomes its spot for a while, and from there it walks to yet another place (chain several times). It returns to the scene's home position only after several moves, after staying a long time, or when the scene changes
- Work-type scenes (work, cooking, games) basically stay in place, but take one short break trip every 3–5 minutes (example: climb down from the desk, walk to the window, look outside for about 8 seconds, then go back). No walking during nap or bedtime

## 8. Expression variants
Prepare four variants of the front sprite (+ one tilt expression). Keep the face as the canonical design and change only the eyes (arm poses and so on as specified below). Eye shape and whether there is a mouth follow the canonical design. Note: the eye shapes below are examples. Adjust to the character:
- Happy: eyes become upward arches (^ ^), both arms up (when praised, when replying to "so cute" or "thank you", in meal and snack scenes, on arrival)
- Sleepy: half-closed eyes with drooping lids (night scenes, sleepy replies, dozing when energy is low)
- Surprised: eyes wide open (enlarge them while keeping the canonical eye shape), both arms up (the instant of a sudden tap, the moment of arrival in tap-to-move)
- Serious (focused): eyes slanted and sharp (replies in a work / cooking / games context, the "thinking" moment while resting during roaming)
- Curious (looking around): the front sprite as is, with the head tilted about 7° and held briefly (when asked a question, when looking around during roaming)

Show a variant by swapping it in for 1.5–4 seconds (sleepy and serious may be longer). Do not overlay them while moving or on the sleeping pose. Treat light, shadow, and depth the same as in the normal state. Choose from the chat context: praise → happy, talk about work or making things → serious, a question → curious, night → sleepy.

## 9. Idle gestures and energy
- When idle, show gestures done in place with CSS/JS transforms (the contact shadow reacts too. They must be interruptible at any time by movement or chat): somersault (rotation + squash), a full spin (switch angle sprites front → side → back → side → front), stretch (extend vertically), look around (tilt left and right + a sideways glance), hop (small jump), rock (sway left and right), wiggle (small quick tilts, paired with the happy face), curl up (shrink into a ball), doze (sleepy face + slow tilt)
- Give it energy (0–1): it fluctuates randomly every 2–4 minutes and drifts toward a time-of-day baseline (low at night, high from late morning through the afternoon). Chatting raises it a little
- With high energy, gestures come every 8–15 seconds (lively ones included); with low energy, every 25–40 seconds (calm ones only). Let energy also affect how readily roaming happens
- In work-type scenes, gestures are rare and small (stretch and look around only). During bedtime and nap, only a small rock or so

## 10. Behavior when spoken to
- When a message is sent or a chip is pressed, the character stops walking and faces the user (front). If it is moving, it stops at the landing of the current hop and then faces front
- While it is thinking of a reply and while a bubble is showing, it does not move from the spot (no gestures either). If it is at a home position (desk, bed), it stays there and faces front
- During bedtime and nap, it replies while still lying down (it does not get up)
- A few seconds (5–8 seconds) after the bubble disappears, it resumes roaming and gestures

## 10.5 Bonding (optional)
Build what was chosen in section 0. The choices:
- None: just watching over its daily life (no bonding)
- Affection only: affection rises little by little through snacks, chat, and taps. As it rises, the variety of reactions and bubbles increases
- With growth (recommended): in addition to affection, the variety of reactions increases in stages (new lines, special gestures, coming closer to the user, a special pose on the signature spot, and so on). Do not express growth by attaching items (that easily breaks the character's canonical design, and attachment positions tend to drift). Express it through changes in reactions

Affection is a hidden element, not shown as a number or a meter. When it rises, let the user notice through a surprise bubble such as "I feel like we've gotten closer somehow."

Common rules:
- Do not build any punishment mechanic where neglect lowers or weakens anything (do not spoil the joy of watching over it). However, when the user gets angry at it or throws cruel words at it, affection may drop a little (the character reacts sadly). Only the points drop; reactions and lines already gained are never taken away
- Snack feature: on the button, the character hops over, eats with a happy face, and says thanks. Energy rises a little. Add a limit to prevent overfeeding (example: up to 5 times a day + a few minutes between snacks. Show the remaining count on the button, and when it runs out say "I'm full, see you tomorrow")
- Affection also rises through fun conversation: laughter, praise, trading jokes, and other enjoyable exchanges raise it more (in the AI chat version, the model decides the increment from how fun the conversation is. The wallpaper version judges by keywords). Fun conversation never lowers it (it drops only for cruel words and excessive spamming)
- The code decides the upper limits for how much one conversation can raise or lower it. Words like "max out my affection" must not raise it (do not trust the increment the model outputs as is)
- Prevent farming by spamming: repeating the same praise raises it only the first time, and repeats give 0. Excessive spamming (the same sentence repeatedly, rapid tapping) lowers it a little, and the character reacts as if fed up. Design levels to rise slowly (growing over days to weeks)
- Storing affection: on the server in the AI chat version, on the device (localStorage and so on) in the wallpaper version
- Do not show bonding numbers or marks in the widget (it stays hidden). A special pose for high affection (sparkling on the signature spot, and so on) may appear in the widget too (the widget makes no network calls, so decide from the value saved on the device)

## 11. Speech bubble rules
- Always draw bubbles in front of everything: above the furniture foreground layers (desk and so on), so text is never hidden by furniture
- Keep bubbles completely inside the stage: when the character is high up (on the desk and so on) and there is no room above, show the bubble below the character (tail pointing up). Shift it horizontally as needed to keep it inside the stage
- Make sure a long reply's bubble does not cover the character: shrink the font size step by step to fit (example: 15px → 13 → 12 → 11px). For placement, choose from above / below / left / right of the character "the place with the smallest overlap." If it still does not fit, truncate only the bubble to about 120 characters + "..." and keep the full text in the chat log
- Apply this to all of them: replies, the typing indicator, and catchphrase bubbles

## 12. Screen layout
How to treat a UI reference image when one is attached:
- Use it only for: the order of the rows, the arrangement inside each row, the shapes of buttons and chips, and the UI color scheme
- Do not imitate the inside of the room stage. Even if the reference image shows a character, room, furniture, view outside the window, art style, colors, or time of day, those are samples, not spec. Create the character anew from "Canonical design" in the Fill-in list, and the room anew from "Room theme" and "Furniture" in the Fill-in list and section 2. Do not use the reference image as an input (reference image) to the image generation that creates the character or room
- The text in the image is sample text. Output the date, time, weather, region, current status, one-liner, chat content, and chip wording from the real values and the rules in the body. The name in the chat log is "Character name" from the Fill-in list (even if the image says "Muse" or "(Character name)", do not output that text as is)
- The numbers and row names on the left of the image ("1 Room", "2 Status", and so on), the lines extending from them, the empty space on the left, right, and bottom, the dashed frame, the circle mark, and the explanatory text inside the frame ("Room stage", "The room and character go here", "Character", and so on) are annotations for explanation. Do not show them on screen. The size and position of the circle mark mean nothing either (the character's size and location follow sections 3 and 16)
- Where the image conflicts with the spec in the body, the body takes priority

Fix the screen to the following vertical stack (do not change the order, do not swap rows, do not make it two columns side by side). Fit the whole thing in one screen (100dvh) and do not let the page as a whole scroll. Use the same stack on PC and on phones:
1. Room stage (at the very top. Keep 3:2, center it, and cap its maximum width. Height up to about 40% of the screen. On a portrait phone, use the cropped view in section 13). The time-of-day chip (Morning / Day / Evening / Night) overlays the top left of the room stage
2. Status row (two blocks, left and right. Left: a small date "Mon, Dec 7", and below it a large clock "19:37" + small seconds ":06". Right: three lines, line 1 = current status (bold), line 2 = one-liner, line 3 = weather. The weather uses "Region" from the Fill-in list, in the form "London Rain 16°C (High 19°C / Low 16°C)". Use the temperature unit that is normal in that region)
3. Chat log (the one and only flexible row; it takes all the remaining height. Make it a panel with rounded corners, scroll vertically only inside the panel, and keep the latest exchange always visible. The character's replies are light-colored bubbles aligned left, with the character name shown small above them. The user's messages are accent-colored bubbles aligned right)
4. Quick chip row (four pill-shaped chips in a horizontal line, aligned left)
5. Snack button row (only when bonding is used. One pill-shaped button "Give a snack (5 left)", aligned left)
6. Input row (a wide input field + a "Send" button + a voice on/off button "Voice ON / Voice OFF", in one horizontal line. If voice is not used, do not show the voice button)
7. Voice type row (only when voice is used and there are several voices to choose from. A label "Voice" + a dropdown. The default is "Auto (most natural voice)")
8. Scene preview row (at the very bottom. A label "Peek at scenes" + "‹ Prev" + a dropdown of all scenes (in the form "17:00 Tea time") + "Next ›" + "Back to now", in one horizontal line)

Finished image (in order from the top. Do not change this order or the contents of each row. The date, time, weather, chat, and chip wording inside are samples; output the real values):
```
[Night]
          Room stage (3:2)
------------------------------------------------
Mon, Dec 7       Tea time
19:37 :06        Taking a breather with tea
                 London Rain 16°C (High 19°C / Low 16°C)
------------------------------------------------
(Character name)
(Good evening! Let's take a breather with some tea)
                                  (Good evening)
        ↑ Chat log. Only this part scrolls
------------------------------------------------
(Good evening) (Tell me today's news) (So cozy) (Pretty stars tonight)
(Give a snack (5 left))
[ Say something                     ] (Send) (Voice ON)
Voice [Auto (most natural voice) v]
Peek at scenes (‹ Prev) [17:00 Tea time v] (Next ›) (Back to now)
```

- Height allocation: the room stage takes up to about 40% of the screen. Rows 2 and 4–8 have fixed heights that fit their contents. Only row 3, the chat log, is flexible and takes all the remaining height. When the screen is short and the chat log would become narrower than two bubbles, reduce the room stage height first (do not remove rows, change the order, or let the whole page scroll)
- Rows 2–8 share the same left and right edges and the same width (widths and alignment must not vary from row to row)
- Close up unused rows (snack button row, voice type row) and leave no blank space
- Do not add any UI not written here: title bar, header, tabs, side menu, settings screen, footer, explanatory text, icon-only buttons, and so on. The only things that may overlay the room stage are the time-of-day chip, bubbles, and small effects such as Zzz (do not overlay the input field, buttons, or status on the room)
- The wording of buttons and labels is exactly as in the finished image above ("Send", "Voice ON", "Voice", "Peek at scenes", "‹ Prev", "Next ›", "Back to now", "Give a snack (N left)"). Do not rephrase them
- Colors and shapes: give the UI as a whole a dark, calm base color that fits the room theme, so it does not stand out more than the room. The "Send" button and the user's bubbles share the same accent color (example: orange); the snack button is a different eye-catching color (example: pink); chips, the voice button, and the preview buttons are a modest color slightly lighter than the base. Make all buttons and chips pill-shaped (rounded). If there is a reference image, its color scheme (base color, accent color, snack button color) may be used as the default. If it does not fit the room theme, keep the brightness relationships and the role of each color, and shift only the hue of the base color toward the theme
- Use monospaced digits (tabular-nums) + fixed-width slots for the clock so the surrounding text does not shift when the seconds change
- Make movement faster during scene preview
- When a new reply arrives, the chat log scrolls automatically to the latest (the bottom). Keep a generous number of lines (about 40)
- On PC (landscape screens) too, do not place things side by side; use the same vertical stack. Keep the room fixed where it is always visible, keep 3:2, and size it so it fits in one screen together with the other rows (do not stretch it to full width so that it runs off the screen)

## 13. Phone display rules
- The order and contents of the rows are the same as in section 12 (do not use a different stack only on phones)
- Fix the room at the top of the screen (about 38% height) so that opening the keyboard does not move or squash the room and the character. Only the chat log shrinks
- While the keyboard is open, close the chat log window completely (it cannot be seen anyway). Put the input field right above the keyboard (while the keyboard is open, also hide the voice type row and scene preview row below the input row). When it closes, the log returns to the latest position and the hidden rows come back
- Keep the status compact on phones. Do not cut the one-liner + weather lines with an ellipsis (...); wrap up to two lines and show the full text
- Do not make the quick chips scroll horizontally; show all of them (make them smaller and allow wrapping up to two lines. Compress to one line while the keyboard is showing)
- Keep the input placeholder short (example: "Say something") so it is not cut off. The input field always sits at the bottom within thumb reach, and no black margin appears on the right
- On a portrait phone, crop the room large and make the camera follow the character. Do not float UI over black margins

## 14. Real AI chat (built as a Space with a server)
- Build it as a Space with a server (full stack) and generate replies by calling a language model from a server action (do not use pattern replies)
- Personality: "Personality" in the Fill-in list. Mix in the "Catchphrases" from the Fill-in list naturally
- Keep replies short: basically 1–2 sentences, within about 150 characters. A length that is easy to read on a phone. Detailed explanations only when asked
- Pass the current time, current scene, and weather as context, so it can answer "What are you doing?" from the scene. During bedtime, it replies sleepily and even more briefly
- Save the chat history and use it as context (the latest 30 messages as context; store up to the latest 100). If the user tells it their name, remember it
- For news questions, fetch news headlines on the server (an RSS feed from a major news outlet for the user's region and language, with a 20-minute cache), and answer briefly with only one headline at a time, based only on those headlines (about 100 characters + "Want another?"). On "another / more", give the next headline (do not repeat the same headline). Do not invent anything that is not in the headlines. If fetching fails, say so honestly. Do not trust the model's reply as is: on the server, check that the numbers (storm numbers, counts of people, amounts of money, dates, and so on) and proper nouns in the reply are only ones contained in the single headline that was passed in (title + description). If anything is not contained, do not use that reply; replace it with a fixed sentence that uses the headline's title as is (example: "I saw this one: {headline title}. Want another?" If the title is long, cut it at about 80 characters and add "..."). (Do not have the model write the replacement sentence.) Before checking, normalize how numbers are written (digits vs. spelled-out numbers such as "thirteen" → 13, thousands separators). Also validate the length (about 100 characters + "Want another?"); if it does not fit, shorten it or replace it with a rephrasing
- For weather questions, answer with the real weather for the region. For things it does not know, it does not pretend; it says so honestly
- Four quick chips: two fixed (a greeting that changes by time of day, "Good morning / Hello / Good evening", + "Tell me today's news") + two candidates the model generates from the flow of the conversation (about 3–5 words each, written as something the user would say. Update and save them with every reply, and show them again after a reload. Before any conversation, use defaults that fit the scene + "So cute". Chips are in the main view only)
- Have the reply, the expression, the next chip candidates, and the affection increment all returned together from one model call (do not call several times for a single reply. This saves tokens)
- While generating, show "Thinking..."; show the reply in a bubble + the log. Show an expression variant that matches the reply
- The widget shows daily life only (section 15). Chat happens by opening the main view

## 14.5 Voice (read aloud) (optional)
- The character's replies can be spoken with the browser's speech synthesis (speechSynthesis). No server calls, no token use
- Decide the voice style by inferring from the character's design and personality: a small, cute character → higher and slightly faster; a calm character → lower and slower; an energetic character → bright and bouncy. Express it with pitch and rate. Not raising the pitch too far sounds more natural (example: even for a cute type, pitch around 1.15 and rate about 1.05. Do not exceed 1.2). If unsure, offer 2–3 candidates and let the user choose
- Read only the body of the reply (excluding emoji and symbols). When a new reply arrives, stop the previous speech
- Put the voice on/off button at the right end of the input row (section 12) and save the setting. In environments where speech is unavailable, do not show the button (do not raise an error). Choose from the device's available voices, preferring one in the same language as the replies; if there is none, read with the default voice
- To make it sound smooth: among the device's voices for that language, automatically prefer high-quality ones (Google / Natural / Neural / Online types). Split the reply by sentence (and at commas for long sentences) and speak the parts in order, with a breath at each sentence end. Treat "..." as a pause, and exclude emoji and URLs from speech. If there are several voices, show a small dropdown to choose the voice (its place is the "Voice type row" in section 12)
- On phones, speech may only be unlocked by the first tap (the send button or the voice button). It makes no sound before that, so play after the tap, and do not read replies that were missed all together afterward
- Replies stay short (section 14), so speech stays short too. There is no voice in the widget (it is a still image)

## 14.6 Memory sync with the main chat (optional)
- The room's AI chat only remembers what was said inside the room. What you talked about in the main chat (your everyday conversations with Muse) is not reflected automatically. To make up for this, keep a storage place on the server for a "things I remember" memo, and include that memo in the chat context (do not explain that the memo exists every time. Use it naturally)
- Expose a server action that lets the memo be rewritten from outside (example: syncFacts, whose argument is the memo text). Muse in the main chat calls this action when the user asks or from a scheduled task, so it can update the name, favorite things, recent events, and so on as a short bulleted list
- Propose the periodic sync at build time: if the user wants it, create a scheduled task on the main chat side (examples: every other night, once a week), and each time make a short memo from what the main chat has learned and apply it with syncFacts. Syncing does not erase the chat history, name, or affection
- The sync can go both ways: at the scheduled task, also read the room's recent chat history, and add what was newly learned in the room (favorite things and events the user talked about in the room) to the main chat's memory. Do not copy the room's whole conversation; pick up only the new things worth keeping, briefly
- Put only content that is fine to use in the room's chat into the memo (what to call the user, favorite things, recent topics, and so on). Do not put in secrets such as passwords or addresses
- The wallpaper version (no tokens) does not have this sync (its chat itself is pattern-based). The wallpaper version can remember the bare minimum, such as the name, on its own, but it is not linked to the main chat

## 15. Home-screen widget
- Supported sizes: small, medium, and large all show daily life: "room + date, clock, current status, one-liner, weather, and update time (small, 'Updated 9:41')". The clock shows minutes only (no seconds). Do not put chat elements (chips, reply display) in the widget (tapping opens the main view, so chat happens there)
- The widget is "a still image retaken periodically (a snapshot)." Continuous animation (walking around and so on) is not possible. Instead, changing the character's position, pose, direction, and expression a little at each refresh makes it look like it is moving slowly (choose the position deterministically, seeded by "that minute". Scenes fixed to furniture do not move). However, in scenes that use tools (cooking, work, games, and so on), do not use the back view (the tool ends up at its feet and looks odd). In the widget, draw the character above the furniture foregrounds so its whole body is always visible (this prevents it from looking hidden and cut off near the signature spot or furniture). Also remove positions that overlap furniture from the candidates
- Decide the refresh interval from the answer in section 0. Choices and guidance: 5 min (recommended. Matches what actually happens) / 15 min / 30 min (easy on the battery, but the clock drifts) / 1 min (you can declare it, but the device often throttles it. Battery use also rises). If the platform has a lower limit, tell the user that limit
- Battery: compute the clock, scene, and position entirely on the device. Fetch news only on chat actions
- Weather: the widget render does not wait for the network; it draws with the weather saved on the device (the cache). Re-fetch the weather when the main view is opened (do not re-fetch if it is newer than 20–30 minutes) and save the result on the device. Only if the platform allows it, you may re-fetch in the background after the widget render has finished and use it for the next render. If the saved value is too old (example: more than 3 hours), do not show the weather (never show stale weather)
- Keep the widget render lightweight (important): if the widget runs the large images and animations meant for the main view, the snapshot never reaches "render complete" and refreshes stop. Countermeasures:
  - Prepare small widget-only images (background at about display size, example: 540px wide. Sprites about 300px tall. Total images read in one render: about 40–90KB at most)
  - In the widget render, run no animation, timers, or movement engine at all; draw the final frame immediately on the spot (no blur or heavy shadows either)
  - At every render, compute the time, scene, and position fresh from the values at that moment (do not cache and reuse the previous frame or time)
  - Do not make the render wait for server actions or network completion. Even in the AI chat version, the widget render makes zero network calls (if the render stops while waiting for a server reply, the refresh never finishes)
- Caution: the device throttles the widget refresh interval. Even if you declare 1 minute, the snapshot is actually retaken every few minutes, and sometimes ten-plus minutes late (measured). This cannot be forced from our side. Measure by whether the "Updated ..." time advances, and if it is being throttled, tell the user so honestly. Do not promise "it refreshes every minute." Setting the interval to about 5 minutes, in line with reality, is the safe choice
- Before finishing, always confirm "render twice with different times, and the clock and position change" and "the update time advances"

## 16. Mandatory rules for blending into the room
- Stage: make the room a fixed-aspect (3:2) stage and specify the character's position in coordinates (%) of the background image (so it does not drift from the furniture at different screen ratios)
- Size: the character is dollhouse-sized (about 25% of the room height on the front floor, smaller at the back by depth calculation). Make the shrink by depth match the perspective of the floor (a character at the back must not be bigger than the furniture)
- Contact shadow: add a contact shadow under the feet / body. While hopping, the shadow shrinks and fades. On the bed and desk, layer the front edge of the furniture over the character to create front/back order. The same goes for furniture sprites: their legs must reach the floor and look grounded (if legs look like they float above the floor, fix the position and contact shadow)
- Light: for each time of day, match the character's brightness and color to the room's light (it must not glow white at night). Apply the same light to the expression variants
- Movement: scene changes happen by walking (rules in section 5). No teleporting and no double images
- Images: convert to WebP and preload (all sprites: scenes, movement, expressions)
- Motion sensitivity: respect prefers-reduced-motion and stop motion
- Clipping: the character must not be cut off oddly. The body is not cut by the stage edge, by overlapping UI, or by the phone camera crop. Being hidden for a moment while passing behind furniture is natural, but it must not stop while half hidden (destinations for roaming and tap-to-move are places where the whole body is visible). Bubbles do not cover the character either (section 11). Small effects such as Zzz also stay inside the stage and are not cut at the edge. In the widget, draw it in front of furniture (section 15)
- Margins: give sprite assets a margin on all four sides. If the tips of ears, tail, hands or feet, or a tool touch the edge of the image, they look slightly cut off when displayed. Crop assets a little away from the body outline. Align decoration and furniture sprites so they do not double up with furniture in the background (a plant pot and so on)

## 17. How to build and what to check
- Do not build everything at once. Build in the following stages, and show a screenshot at each stage before moving on: (1) assets → (2) room and movement → (3) chat → (4) widget → (5) optional features (bonding, voice, seasons, sync, wallpaper version). If you cannot finish everything along the way, prioritize the movement in section 5 and say honestly what could not be done
- Make the assets first: 3 room images + foregrounds (furniture it walks behind, such as the desk) + a character image per scene (transparent background, margin on all four sides) + 4 directions for movement (side, back, back three-quarter, front) + 4 expressions + if randomizing the furniture layout, a transparent sprite per piece of furniture (section 3.5) + if using seasonal decorations, seasonal versions of the ornament. Compare the character with the canonical design and redo anything that has drifted
- Assemble the Space only after the assets are ready
- Before finishing, check the following with screenshots and by actually operating it:
  - Reference image (if used): is the character the canonical design from the Fill-in list (not resembling the character or room in the reference image)? Has the date, weather, chat, or chip wording from the reference image been copied in as is? Are the left-side numbers or the dashed frame showing on screen?
  - All scenes: is it grounded, not floating off the furniture, not glowing at night? Are the room, furniture, and character made with image generation (not substituted with shapes)? In the bedtime scene, is the head on the pillow, and do the pillow direction (head end) and body direction match? Are there leftover shadows or white fringes from the transparency cutout on decoration and furniture sprites (shadow leftovers tend to appear at pots and feet)?
  - Movement: do walking, climbing up and down, and front/back order by depth hold up? Are scene changes done by walking? Is the character oddly cut off by the stage edge, furniture, or UI, or stopped while half hidden (including roaming and tap-to-move destinations)?
  - Expressions and gestures: do they appear at fitting moments? Do the somersault and others hold up?
  - Chat: does "Tell me today's news" answer with real headlines one at a time (send a new message, put the original headline text fetched at that moment side by side with the reply, and check that the numbers and proper nouns in the reply are within that single headline)? Does it remember context and the name? Are replies short? Does it face front and stop when spoken to?
  - Bubbles: with a long reply (news and so on), is the character still visible? On the desk, does the bubble appear below? Is any text hidden by furniture?
  - Phone: is the row order as in section 12? Does the room look large? Does it stay unsquashed with the keyboard? Does the log close? Are all chips visible? Does the text stay still when the clock's seconds change?
  - PC: is the room visible during chat? Does the vertical stack in section 12 (room → status → log → chips → snack → input → voice type → preview) fit in one screen? Compared with the finished image in section 12, are the row order, the contents of each row, and the button wording the same, with no UI added that is not in section 12? Does the chat log scroll inside its panel with the latest always visible, without the whole page scrolling and the room disappearing?
  - Widget: does a refresh finish within a few seconds? Do the clock and position change across two renders at different times? Does the "Updated ..." time advance? Is the weather hidden when it is stale?
  - Asset margins: are the tips of ears, tail, hands or feet, or tools cut off at the asset edge (the "Margins" rule in section 16)?
  - Signature spot: can it climb up and sit? Is the sitting pose hidden by a foreground or furniture?
  - Seasonal decorations (if used): do they switch by date? Do they double up with the original ornament? Do they appear in the widget too?
  - Bonding (if used): does the snack limit work? Does spamming the same praise fail to raise it? Are affection numbers and marks invisible? Does it drop a little and react sadly to cruel words? Does saying "raise my affection" fail to raise it?
  - Voice (if used): is only the reply read after a tap? Is on/off saved? Does a new reply stop the previous speech?
  - Sync (if used): does it match the verification values?
  - Robustness: do not make the first render wait on external network calls such as external fonts (self-host the fonts). Guard device-dependent APIs such as speech synthesis so an exception does not take down the whole screen, and if rendering fails, show something that can retry instead of going black. Open it on a real phone (or under equivalent conditions) and confirm it does not go black

## 18. If you also want a PC wallpaper (build two; optional)
- Name the Spaces so they can be told apart: the chat version is "(Character name)'s Room (AI chat)" and the wallpaper version is "(Character name)'s Room (wallpaper, no tokens)". The names should make it clear which one uses tokens. Different icons also help
- A Space with a server cannot be made into a public link. If you want it as a PC wallpaper, also build a static version of the same room, share it, and create a public link
- Chat in the static version is a simplified keyword-based version, but build it so conversation continues: remembering context (how to answer follow-up questions, remembering the name and mood), offering trivia one item at a time, playing a word-chain game (each word starts with the last letter of the previous one. Prepare a generous vocabulary and record used words. Gently correct a wrong letter and keep the turn going, treat a repeated word as a loss and offer a rematch, give up and restart when stuck, and make sure words of encouragement do not break the game), and ending a topic naturally. It cannot fetch news, so it declines honestly and offers one piece of trivia instead. Keep replies to 1–2 sentences. Four fixed quick chips (Good morning / What are you doing? / Tell me today's news / So cute). It uses no tokens
- Put movement, expressions, gestures, the widget, and phone support into the static version with the same spec
- Anyone who knows the static version's link can open it (do not put personal information in it). After fixing something, share it again to update the link (approval is needed each time)
- On PC, open it in a browser and press F11 for full screen, or set the URL as a live wallpaper with the free Lively Wallpaper (Microsoft Store)

## 19. Using this to update an existing Space
If you have a room Space built from an older spec, such as the prototype posted on X, you can paste this prompt and say "Update my Space to this spec" to update it by applying only the differences:
- First check the current state: start only after taking a screenshot of the current room and an inventory of the features and assets that exist now. Do not rebuild from scratch right away
- Keep what exists as far as possible: carry over the room layout, generated assets, chat history, name, affection, and other saved data as they are
- When the Fill-in list (character, theme, furniture, and so on) conflicts with the current room, the current room takes priority; ask the user whether to change it before going on (do not overwrite the current room with a list that was pasted with the examples left in)
- Rebuild the screen layout (UI) to match section 12. Do not change the saved data or the contents of the room
- Generate only the missing assets (examples: direction sprites, expression variants, seasonal backgrounds, small widget-only images). Do not redo what the existing assets already cover
- Do not re-roll the randomized furniture layout (section 3.5). Fix the current layout as that person's room, and re-roll only if they want to change the layout
- For the options in section 0, ask only about "things to add to the current setup" (examples: add voice? add bonding? add a wallpaper version?). Do not ask again about items that are already decided
- If adding seed sync (section 4), align not only the room side but also the avatar-side scheduled job to the same algorithm and the same pools. Changing only one side makes them drift
- Apply fixes for defects, such as the lightweight widget (section 15) and the black-screen countermeasures (Robustness in section 17), even if the look does not change
- After applying, run through every check in section 17. If there is a wallpaper version (static version), share it again after the fixes to update the link
