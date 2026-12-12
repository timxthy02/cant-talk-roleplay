# Specification: I Can't Talk Right Now — Phone Role-Play

**Production File:** `cant-talk-roleplay-v3.html`  
**Title:** I Can't Talk Right Now — Phone Role-Play (Four Corners 1 · Unit 9B)

---

## 1. Navigation & Layout
* **Header:** Title (`I Can't Talk Right Now`) and dynamic status badge (`#topStat`: `Reference`, `Step 1 of 2`, or `Step 2 of 2`).
* **3-Tab Navigation (`.steps-nav`, 3 equal columns):**
  1. `Reference` (`#tabRef`)
  2. `1. Build Script` (`#tabScript`, default active view)
  3. `2. Role-Play` (`#tabRoleplay`, disabled until both scripts are complete)
* **Microphone Warning Banner (`#micWarn`):** Shown if `navigator.mediaDevices.getUserMedia` is unavailable (e.g., LINE in-app browser) or denied.

---

## 2. Reference Page (`#viewRef`)
Dedicated native UI view (no image/zoom modal) with three colour-coded sections inside `.card` and a full-width `#bRefToScript` (`Go to Build Script →`) button underneath.

* **Grid Alignment:** `.ref-grid` uses `align-items: stretch` with 1 column below `520px` and `repeat(3, minmax(0, 1fr))` (`.cols-3`) or `repeat(2, minmax(0, 1fr))` (`.cols-2`) at `>= 520px`. All `.ref-chip` items are left-aligned flex containers.
* **Section 1 — Asking if someone can talk now (`.ref-sec.r-red`, `.cols-3`):**
  * `Is this a good time to talk?`
  * `Can you talk right now?`
  * `Do you have a minute?`
* **Section 2 — Explaining that you can't talk now (`.ref-sec.r-green`, `.cols-3`):**
  * `I can't talk right now.`
  * `I'm busy right now.`
  * `This isn't a good time.`
* **Section 3 — Reasons (What you are doing) (`.ref-sec.r-orange`, `.cols-2`, stacked `.ref-base` over sentence):**
  * `clean` → `I'm cleaning.`
  * `do my homework` → `I'm doing my homework.`
  * `watch a movie` → `I'm watching a movie.`
  * `wait for the doctor` → `I'm waiting for the doctor.`
  * `cook dinner` → `I'm cooking dinner.`
  * `study` → `I'm studying.`

---

## 3. Step 1: Build Script (`#viewScript`)
*No hint box is shown; a colour legend (`.key`) sits at the bottom of the card.*

### Dialogue Templates
* **Part 1 · Answering a Call (`.part-pill`):**
  1. **You:** `Hello?`
  2. **T. Tim:** `Hi, it's Teacher Tim. Can you talk right now?`
  3. **You:** `Oh, sorry Teacher Tim. [cant] [reason]. Can I call you back?`
  4. **T. Tim:** `OK, sure. Talk to you later.`
  5. **You:** `Thanks. Bye.`
* **Part 2 · Making a Call (`.part-pill.p2`):**
  1. **Friend:** `Hello?`
  2. **You:** `Hi, it's [myNameIn]. [ask]`
  3. **Friend:** `Oh, sorry. I can't talk right now. I am having dinner.`
  4. **You:** `I see. Talk to you later.`
  5. **Friend:** `Call me back in an hour.`

### Interactive Slots & Inputs (`DATA` / `SLOT_META`)

| Slot / Input | Element / Class | Options / Constraints |
| :--- | :--- | :--- |
| `cant` | `button.blank.b-green` | `"I can't talk right now."`, `"I'm busy right now."`, `"This isn't a good time."` |
| `reason` | `button.blank.b-orange` | `"I'm cleaning"`, `"I'm doing my homework"`, `"I'm watching a movie"`, `"I'm waiting for the doctor"`, `"I'm cooking dinner"`, `"I'm studying"` |
| `myNameIn` | `input#myNameIn` | Free text (`placeholder="your name"`, `maxlength="24"`, `user-select: text`). Editing resets Part 2 recordings (`S.p2`). |
| `ask` | `button.blank.b-red` | `"Is this a good time to talk?"`, `"Can you talk right now?"`, `"Do you have a minute?"` |

### Validation & Controls
* **Ready State (`validateScript()`):** True when `cant`, `reason`, `ask`, and `S.myName.trim()` are all non-empty. Displays `#verdict` (`"✓ Both phone scripts are ready! Tap Start Role-Play."`) and enables `#bToRoleplay` and `#tabRoleplay`.
* **Picker Modal (`#pickBack` / `#pickCard`):** Selecting an option updates `S.picks[slot]`, closes the modal, calls `resetRecordings()`, and re-renders.
* **Clear Button (`#bClear`):** Resets all picks, clears `#myNameIn`, resets recordings, and disables Step 2.

---

## 4. Step 2: Role-Play & Dual Audio Export (`#viewRoleplay`)

### Part 1 · With Teacher Tim (`#rpList1`, `#p1Stat`: `0 / 3 recorded`)
Student records first on each turn; finishing a recording auto-plays Teacher Tim's reply (`partnerAfter`) and unlocks the next turn.

| Turn | Student Line (`You`) | Partner Reply (`partnerAfter`) | Voice Key |
| :--- | :--- | :--- | :--- |
| 1 | `Hello?` | `Hi, it's Teacher Tim. Can you talk right now?` | `p1_t1` |
| 2 | `Oh, sorry Teacher Tim. {cant} {reason}. Can I call you back?` | `OK, sure. Talk to you later.` | `p1_t2` |
| 3 | `Thanks. Bye.` | *(None)* | — |

### Part 2 · With Your Friend (`#rpList2`, `#p2Stat`: `0 / 2 recorded`)
Friend speaks first (`partnerBefore`); the student must play the Friend's prompt to unlock the Record button for that turn.

| Turn | Partner Prompt (`partnerBefore`) | Student Line (`You`) | Partner Reply (`partnerAfter`) | Voice Keys |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `Hello?` | `Hi, it's {myName}. {ask}` | *(None)* | `p2_t1` |
| 2 | `Oh, sorry. I can't talk right now. I am having dinner.` | `I see. Talk to you later.` | `Call me back in an hour.` | `p2_t2`, `p2_t3` |

### Recording, Dual Stitching & Two Separate Extract Cards
* **Recording Engine:** `ScriptProcessorNode(4096, 1, 1)` captures mono PCM chunks (20s cap) with a live `AnalyserNode` volume meter (`[data-meter]`) and timer (`[data-rectime]`).
* **Stitching (`buildPartWav()`):** Resamples all clips to mono **`22050 Hz`** via `OfflineAudioContext`, inserts a **`0.42s`** silence gap between turns, and encodes 16-bit PCM `.WAV`.
* **Part 1 Export Card (`#exportCard1`):** Unlocks when all 3 Part 1 student turns are recorded.
  * Order: `You[0] → p1_t1 → You[1] → p1_t2 → You[2]`
  * Controls: `#bPlayFull1`, `#exportAudio1`, `#bShareWav1` (`📤 Share Part 1 Audio`), `#bDownloadWav1` (`⬇ Extract Part 1 (.WAV)` → `cant-talk-part1.wav`).
* **Part 2 Export Card (`#exportCard2.p2-card`):** Unlocks when both Part 2 student turns are recorded.
  * Order: `p2_t1 → You[0] → p2_t2 → You[1] → p2_t3`
  * Controls: `#bPlayFull2`, `#exportAudio2`, `#bShareWav2` (`📤 Share Part 2 Audio`), `#bDownloadWav2` (`⬇ Extract Part 2 (.WAV)` → `cant-talk-part2.wav`).

---

## 5. Optional Teacher Voice Setup (`#tvCard`)
* Collapsed by default (`#tvTog`). Lists all 5 partner lines (`PARTNER_LINES`): `p1_t1`, `p1_t2`, `p2_t1`, `p2_t2`, `p2_t3`.
* Recording replaces `EMBEDDED_VOICE[key]` with a base64 WAV data URI.
* `#bSaveVoicedHtml` writes `EMBEDDED_VOICE` into `#embeddedVoiceData` and downloads `cant-talk-roleplay-voiced.html`.
