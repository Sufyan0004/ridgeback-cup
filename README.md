# The Ridgeback Cup

**SOFE 4850U User Experience Design, Fall 2026 · Group 6**
Salum Khatib · Viet Nguyen Bao · Sufyan Mohammed

A mobile-first website where an animated barista avatar, **Hunter**, takes a pickup coffee order
through **voice or typed text**. Hunter greets the user, asks only for what it still needs, shows
everything it has recorded on a live order ticket, and reads the full order back before placing it.

- **Live demo:** https://ridgeback-cup.vercel.app (best in **Chrome on Android**, or desktop Chrome)
- **Final report:** `The Ridgeback Cup Final UX Report.pdf` (in this folder)
- **Repository:** https://github.com/Sufyan0004/ridgeback-cup

---

## 1. Quick start

**Requirements:** [Node.js](https://nodejs.org) **22.12 or newer** (includes npm), and Google Chrome.

```bash
cd ridgeback-cup
npm install        # first time only
npm run dev        # starts the app at http://localhost:5173
```

Open **http://localhost:5173** in Chrome. Voice works on `localhost` because browsers treat it as a
secure origin. Click **Allow** when Chrome asks for the microphone.

| Command | What it does |
|---|---|
| `npm run dev` | Development server at http://localhost:5173 |
| `npm test` | Runs the 46 automated tests (all should pass) |
| `npm run build` | Type-checks and builds the production site into `dist/` |
| `npm run preview` | Serves the production build locally |
| `npm run lint` | Runs ESLint |

### Testing on a phone

Speech recognition only works over **HTTPS** (or `localhost`), so a phone opening your laptop's IP
address over plain HTTP will not get the microphone. To test on a phone, use the **live demo link**
above in Chrome on Android. Typing and buttons work everywhere.

### Browser support

| Browser | Typing and buttons | Voice input | Spoken replies |
|---|---|---|---|
| Chrome on Android (target platform) | Yes | Yes | Yes |
| Chrome on desktop | Yes | Yes | Can be unreliable |
| Safari on iPhone | Yes | Unreliable | Yes |
| Firefox | Yes | Not supported (mic button is disabled) | Yes |

The whole order can always be completed **without speaking**, using the quick-reply buttons and the
text box.

---

## 2. How to use it

1. Hunter greets you and asks for a drink. **Tap a quick-reply button, type an answer, or tap the
   microphone and speak.** Browsers block audio until the first tap, so the greeting is shown but
   not spoken; Hunter speaks every reply after that.
2. Answer naturally. One sentence can fill several details, e.g. *"two large iced oat lattes"*.
3. Watch the **order ticket** (bottom sheet on a phone, right-hand panel on desktop). It shows
   `x/8` details filled; **tap any filled detail to change it**.
4. Type your first name when asked. Names are typed, not spoken.
5. Review the summary card and tap **Confirm order**. Payment is at pickup only; no card details are
   ever requested.

**Controls:** microphone (tap again to stop) · text box + Send · **Repeat** (hear the last reply
again) · **Back** (undo the last answer) · **Start over** (asks first if the order is partly filled)
· **Mute** (silence Hunter).

**Menu:**

| | Options |
|---|---|
| Drinks | Coffee, Latte, Matcha latte, Hot chocolate, Ridgeback Roast (signature dark roast) |
| Size | Small, Medium, Large |
| Temperature | Hot or iced (hot chocolate is hot only, so it is not asked) |
| Milk | Oat, Almond, Whole; Coffee and Ridgeback Roast also allow No milk; not asked for hot chocolate |
| Extras | Extra espresso shot, Vanilla syrup, Caramel syrup, Whipped cream (any number, or none) |
| Quantity | 1 to 10 |
| Pickup | ASAP, In 15 minutes, In 30 minutes |

---

## 3. Testing the six required cases

Try these by typing or speaking. The automated versions are in `tests/required-cases.test.ts`, and a
fuller phone checklist is in [`docs/test-cases.md`](docs/test-cases.md).

| Test case | Try this | Expected behaviour |
|---|---|---|
| Normal completion | *latte → medium → hot → oat → no extras → 1 → ASAP → (type a name) → Confirm order* | Each answer fills the ticket; the summary lists all 8 details; the order is placed |
| Missing information | *"a latte"*, then on a fresh order *"a large iced oat latte"* | First: Hunter asks only for the size. Second: four details fill in one turn |
| Invalid answer | *"a cappuccino"*, *"iced hot chocolate"*, or *50* when asked how many | Hunter offers the closest drink and the menu; explains hot chocolate is hot only; refuses quantities over 10 |
| Correction | Mid-order say *"actually, make it almond milk"*; at the summary say *"no, make it large"*; or tap a ticket detail / **Back** | Only that detail changes; the rest of the order is kept |
| Voice recognition problem | Tap the mic and mumble, stay silent, or say something off-topic | "I heard: …" shows the transcript; **Retry voice**, **Type instead** and **Undo** are offered; a second miss suggests tapping or typing |
| Final confirmation | Complete all 8 details | Hunter reads back every detail and "pay at pickup"; nothing is placed until you confirm |

---

## 4. How it works

```
Typed text ───────────┐
                      ├─► UserEvent ─► engine.handle() ─► EngineOutput ─┬─► transcript + ticket + quick replies
Speech-to-text ───────┘   (src/engine/types.ts)                        ├─► text-to-speech (Hunter's voice)
                                                                         └─► Hunter's state
```

- **No backend.** Everything runs in the browser, using the built-in **Web Speech API** for both
  speech-to-text and text-to-speech. No API keys or accounts are needed.
- **One path for voice and text.** A spoken answer becomes a plain string and is handled exactly like
  typed text, so the engine never knows which one the user used.
- **Rule-based conversation engine** (`src/engine/`) following the conversation flowchart in
  [`docs/flowchart.md`](docs/flowchart.md). It reads every detail from one sentence, handles
  corrections, ambiguity ("oat or almond?") and off-menu items, and enforces each drink's rules.

**Stack:** React 19, TypeScript, Vite, Vitest; hosted on Vercel.

### Project structure

```
src/
  engine/        Conversation engine (Sufyan)
    types.ts       shared contract between the engine and the UI
    menu.ts        drinks, rules, keywords and aliases
    matcher.ts     reads every detail from one sentence
    engine.ts      phases (collecting → confirming → done), questions, replies
  components/    Interface (Salum) and Hunter avatar (Viet)
    Hunter.tsx     avatar with idle / listening / thinking / speaking states
    OrderTicket.tsx, Transcript.tsx, QuickReplies.tsx, Composer.tsx, VoicePanel.tsx, OrderCards.tsx
  lib/
    useSpeechRecognition.ts   speech-to-text (microphone)
    useSpeechSynthesis.ts     text-to-speech (Hunter's voice)
    engine.ts                 picks the engine the UI uses
    fakeEngine.ts             early stand-in used before the real engine was merged (not used)
  App.tsx        wires user actions → engine → transcript, ticket and Hunter
tests/           Automated tests: the six required cases + engine behaviour (46 tests)
docs/            Conversation flowchart and the manual test checklist
CONTEXT.md       Project plan, roles, menu and design decisions (working document)
```

---

## 5. Known limitations

- Voice input is unreliable in Safari on iPhone and unavailable in Firefox; spoken replies can be
  unreliable in desktop Chrome. Typing and buttons work in all of them.
- One drink type per order (quantity covers "two lattes"); no food; payment at pickup only.
- The café, menu and orders are fictional: nothing is sent anywhere or stored.

## 6. Team

| Role | Member |
|---|---|
| Conversation engine, flowchart | Sufyan Mohammed |
| Interface and voice integration | Salum Khatib |
| UX research, Hunter avatar, usability testing, report | Viet Nguyen Bao |
