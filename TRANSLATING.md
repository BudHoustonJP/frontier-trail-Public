# Translating Frontier Trail

Read this whole page before you start. It takes 10 minutes and saves days of rework.

---

## 1. How translations are organized

- The English game, `index.html` at the top of the repository, is the **source of truth**.
- Each translation is a full copy of the game in its own folder, named with a lowercase language code:

| Language | Folder | Published address (example) |
|---|---|---|
| Spanish | `es/` | 4thenations.com/frontier-trail/es/ |
| Brazilian Portuguese | `pt-br/` | 4thenations.com/frontier-trail/pt-br/ |
| French | `fr/` | 4thenations.com/frontier-trail/fr/ |
| Arabic | `ar/` | 4thenations.com/frontier-trail/ar/ |

Each language folder holds two files:

- `index.html`: the translated game
- `GLOSSARY.md`: the term list for that language (copy `GLOSSARY-TEMPLATE.md`)

---

## 2. Workflow

1. **Tell Bud** which language you are starting, so two people do not translate the same one.
2. **Fork** this repository on GitHub, then create a branch in your fork named `translate/<code>` (example: `translate/es`).
3. **Copy** `index.html` into your language folder: `es/index.html`.
4. **Stamp the source version.** On the first line inside `<head>`, add:
   `<!-- Translated from English version: YYYY-MM-DD, commit XXXXXXX -->`
   Use the date and short commit ID of the English file you copied. This is how we know what to update when the English game changes.
5. **Set the language** on the `<html>` tag: `<html lang="es">`. For right-to-left languages (Arabic, Persian, Urdu, Hebrew) also add `dir="rtl"`.
6. **Build the glossary first** (Section 4), then translate.
7. **Translate** (Section 3).
8. **Test** (Section 6).
9. **Open a pull request** from your fork into `main` titled `Translation: Spanish (es)`. Bud reviews and merges.
10. **Name approval.** A merged translation is published as "Frontier Trail (Language)." See `TRADEMARK.md`.

Commit often. Small commits make review easier.

---

## 3. What to translate and what to leave alone

### Translate

- Every word a player sees: titles, intro text, role descriptions, decision text, choices, feedback, barrier events, people group cards, glossary entries, checkpoint questions, debrief, discussion guide, facilitator screens, buttons, menus, tooltips, and alerts
- The `<title>` tag and any `alt` text on images
- The game name, written as `Frontier Trail (<language name>)` on the title screen, for example `Frontier Trail (Español)`

### Do not change

- JavaScript variable names, function names, object keys, IDs, and CSS class names
- Any value the code compares against (example: `if (role === 'mobilizer')`). Translate the label shown to the player, never the internal value.
- Numbers, scores, and scoring logic
- URLs, unless Bud approves a localized link
- The facilitator mode trigger and passphrase. Ask Bud.
- The credit line: "Frontier Trail by Bud Houston, CC BY-SA 4.0"

### The number one way translations break the game

Text inside JavaScript sits between quote marks. A quote mark inside the translated text ends the string early and the whole game stops loading.

| Broken | Fixed |
|---|---|
| `'L'église grandit'` | `'L\'église grandit'` or `'L’église grandit'` |
| `"Il a dit "oui""` | `"Il a dit \"oui\""` or `"Il a dit « oui »"` |

Rule: inside single-quoted strings, write `\'` or use the curly apostrophe `’`. Inside double-quoted strings, write `\"` or use the language's own quote marks. Inside backtick strings, avoid `${` in text.

---

## 4. Terms and meaning

Consistency matters more than elegance. Fill in `GLOSSARY.md` before translating, and use those exact terms everywhere.

1. **Use official translations where they exist.** If Joshua Project publishes a term or definition in your language, use it word for word.
2. **Phase of Engagement is not JPScale.** Phases of Engagement run from 0 to 7 (eight phases). JPScale runs from 0 to 5. They are different measures. Never merge, swap, or blend them.
3. **Keep definitions exact.** The in-game glossary uses approved definitions. Translate them faithfully. Do not simplify, expand, or reword their meaning.
4. **Flag uncertainty.** If a term has no clean equivalent, choose the closest one, mark it `REVIEW` in `GLOSSARY.md`, and explain the choice in one line.

---

## 5. Content rules

1. **Do not name the hidden win condition.** The game teaches a way of working without ever labeling it, including in the debrief, discussion guide, and facilitator screens. Translate what is there. Do not add a name, label, heading, or explanation for it. If unsure, ask Bud.
2. **Keep the people groups fictional.** Do not rename a fictional group after a real one, and do not add real group names to the story.
3. **Keep real data exact.** Population figures, percentages, and statistics labeled as real data stay as they are.
4. **Keep quotations faithful.** "Voices of the people" and Scripture quotes must keep their meaning. For Scripture, use an established translation in your language and note which one in `GLOSSARY.md`.
5. **Adapt idioms, not outcomes.** You may change an example or phrase so it lands in your culture. You may not change which choice is stronger, what a barrier does, or how scoring works. That is a game change: open a separate pull request and describe it.
6. **Keep the calls to action.** Prayer, people group adoption, and the Joshua Project footer links stay in place.

---

## 6. Test before you submit

Open your `index.html` in a browser and check:

- [ ] The game loads with no blank screen (if blank, look for a broken quote mark, Section 3)
- [ ] Played start to finish at least once in each role: mobilizer, missionary, pastor, org leader
- [ ] Played at least once on each difficulty level
- [ ] No English left on any screen (search the file for common English words such as `the `, ` and `, `You `)
- [ ] Text fits on a phone screen, with no buttons cut off
- [ ] Right-to-left layout reads correctly (RTL languages only)
- [ ] Glossary, debrief, discussion guide, and facilitator mode all display translated text
- [ ] All links open
- [ ] Credit line is present on the title or credits screen
- [ ] Browser console shows no red errors (right-click, Inspect, Console)

---

## 7. When the English game changes

When `index.html` changes after your translation is merged:

1. The pull request or commit message for the English change lists what changed.
2. Compare your stamped commit to the current one: `git diff <your-commit> HEAD -- index.html`
3. Apply the same changes to your translation on a new branch, update the stamp, and open a pull request.
