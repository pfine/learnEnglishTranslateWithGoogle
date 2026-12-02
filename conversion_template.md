# Template: vocabulary photo -> OCR text (org_N.txt) -> clean file (final_N.txt)

Derived from the conversion of `org_1.txt` into `final_1.txt`.

Workflow:
1. Photo of the vocabulary list -> OCR -> save raw text as `org_N.txt`.
2. Apply the rules below (manually or with the prompt in section 4) -> save as `final_N.txt`.

---

## 1. Target format of `final_N.txt`

```
<section id>

<headword>, <Polish translation> (<English definition>)
<headword>, ~ (<complement>) - <Polish translation> (<English definition>)
...

<next section id>

...
```

- One entry per line, UTF-8.
- Section id (e.g. `5a`, `5b`) on its own line, followed by one blank line.
- One blank line between the last entry of a section and the next section id.
- File ends with a single newline.

---

## 2. Conversion rules

| # | Rule | OCR input (org) | Output (final) |
|---|------|-----------------|----------------|
| 1 | Fix the section id | `Sa` | `5a` |
| 2 | Remove bullets `•` and stray empty bullet lines | `• atom ...` | `atom ...` |
| 3 | Remove the IPA pronunciation `/.../` completely | `atom /'at.am/ -atom` | `atom, atom` |
| 4 | Headword first, then a comma, then the translation. Replace the `-` / `—` separator after the pronunciation with `, ` | `bit /bit/ - bit` | `bit, bit` |
| 5 | Headword with a complement in brackets, e.g. `(sth)`: keep headword, then `, ~ (complement) - translation` | `associate (sth with sth else) /.../ - kojarzyć` | `associate, ~ (sth with sth else) - kojarzyć` |
| 6 | Several Polish synonyms: separate with ` / ` instead of `,` | `postęp, awans` | `postęp / awans` |
| 7 | Inside the English definition replace `;` or `,` between synonyms with ` / ` (keep `;` only if it separates two full alternatives, see `limitless`) | `(strange; odd)` | `(strange / odd)` |
| 8 | Join definitions wrapped onto the next line into one line | `(the actions` + `and skills ...)` | `(the actions and skills ...)` |
| 9 | Split lines where OCR glued several entries together (look for `word /ipa/ - ...` in the middle of a line) – one entry per line | `plate ... potential ... principle ...` | 3 separate lines |
| 10 | Close unclosed brackets `)` | `(... over time` | `(... over time)` |
| 11 | Complete definitions cut off by the page/photo (use dictionary knowledge) | `(to increase the variety` | `(to increase the variety or range of sth)` |
| 12 | Expand abbreviations in the headword when the Polish side is a phrase | `turn sth on its head` | `turn something on its head` |
| 13 | Fix OCR errors in Polish letters and obvious typos | `dzialać`, `prad`, `kojarzyé` | `działać`, `prąd`, `kojarzyć` |
| 14 | Fix OCR errors in English words and numbers | `leam sth new` | `learn sth new` |
| 15 | Keep abbreviations from the book as they are: `sth`, `sb`, `np.` | | |
| 16 | Keep the original order of entries | | |
| 17 | Remove page noise (page numbers, headings that are not section ids, stray characters such as `|`, `—`, `§`) | | |
| 18 | Each line may contain **at most one comma** (the headword separator after the headword). Any additional comma elsewhere on the line must be replaced with ` / ` | `bit, bitek, bajt (unit)` | `bit, bitek / bajt (unit)` |
| 19 | Expand `sb` → `somebody` and `sth` → `something` when they appear as a bare word in a **multi-word phrase headword** (before the first comma). Do **not** expand when inside `~ (...)` complement notation. Keep abbreviated everywhere after the comma. | `be attuned to sth, ...` → `be attuned to something, ...` | `facilitate, ~ (sth) - ...` stays as-is |

Optional, if the entry has an extra note in brackets in the Polish translation (e.g. `(bit kwantowy)`), keep it right after the translation, **before** the English definition, and wrap the definition in brackets as well:

```
qubit, kubit (bit kwantowy) (the most basic unit of data in a quantum computer)
```

---

## 3. Known OCR traps (check after conversion)

Issues which were left in `final_1.txt` and should be corrected next time:

| Line in final_1.txt | Problem | Should be |
|---|---|---|
| `kojarzyé (cos z czymś)` | OCR diacritics | `kojarzyć (coś z czymś)` |
| `nieskończonyc / bezkresny` | cut-off letter | `nieskończony / bezkresny` |
| `prad elektryczny` | missing `ą` | `prąd elektryczny` |
| `mieograniczone możliwości / opcje` | lost `n` | `nieograniczone możliwości / opcje` |
| `dzialać`, `dzialać / obsługiwać` | `ł` -> `l` | `działać / obsługiwać` |
| `wszechświat równolegly` | `ł` -> `l` | `wszechświat równoległy` |
| `urzadzenie peryferyjne` | missing `ą` | `urządzenie peryferyjne` |
| `potencjal` | `ł` -> `l` | `potencjał` |
| `zasada / regula` | `ł` -> `l` | `zasada / reguła` |
| `reprezentować / predstawiać` | typo | `reprezentować / przedstawiać` |
| `to leam sth new` | `rn` read as `m`/`a` | `to learn sth new` |
| `transistor, translator` | wrong OCR of `tranzystor` | `transistor, tranzystor` |
| `process, ~ (sth) — przetwarzać` | `—` instead of `-` | use `-` |
| `simulate`, `stimulate` lines | `—` instead of `-` | use `-` |
| `qubit ... the most basic unit ...` | definition without brackets | `(the most basic unit of data in a quantum computer)` |
| Trailing spaces on lines 36-48 | OCR leftovers | remove |

Always use plain `-` (hyphen) as separator after `~ (...)`.

---

## 4. Prompt to reuse (for an AI assistant)

```
Below is raw OCR text of a vocabulary list (English headword, IPA, Polish
translation, English definition). Convert it to the format:

  <section id>
  <blank line>
  headword, translation (definition)
  headword, ~ (complement) - translation (definition)

Rules:
- fix the section id (e.g. "Sa" -> "5a"), blank line after id and between sections
- remove bullets, IPA pronunciation, page noise
- join wrapped lines, split lines where several entries were glued together
- replace synonym separators (",", ";") in translation and definition with " / "
- each line has at most one comma (the headword separator); replace any further comma with " / "
- expand `sb`/`sth` to `somebody`/`something` when they are bare words in a multi-word phrase headword (e.g. `be attuned to sth` → `be attuned to something`); do NOT expand when inside `~ (...)` complement notation (e.g. `facilitate, ~ (sth)` stays as-is); keep abbreviated everywhere after the comma
- keep "(sth ...)" complements as "headword, ~ (sth ...) - translation"
- close unclosed brackets, complete cut-off definitions
- fix OCR errors in Polish diacritics and English words
- use "-" (hyphen) only, no trailing spaces, keep original order
- output only the converted text

OCR TEXT:
<paste content of org_N.txt here>
```

---

## 5. Blank skeleton for a new file

`org_N.txt` (raw OCR, paste here):

```
<raw OCR text>
```

`final_N.txt` (expected result):

```
<section id>

headword, translation (definition)
headword, ~ (sth) - translation (definition)

<next section id>

headword, translation (definition)
```

---

## 6. Example (from org_1 -> final_1)

Input:
```
• associate (sth with sth else) /o'sou.si.ert/ - kojarzyć (coś z czymś) (to think of sth
together with sth else)
• bizarre /bi'za:/ - dziwaczny (strange; odd)
• advancement/ød'va:ns.mont/ - postęp, awans (a development in sth)
```

Output:
```
associate, ~ (sth with sth else) - kojarzyć (coś z czymś) (to think of sth together with sth else)
bizarre, dziwaczny (strange / odd)
advancement, postęp / awans (a development in sth)
```
