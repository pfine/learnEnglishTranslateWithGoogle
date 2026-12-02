# Template (German): vocabulary photo -> OCR text (org_de_N.txt) -> clean file (final_de_N.txt)

Derived from the conversion of `org_de_1.txt` into `final_de_1.txt`.
Counterpart of `conversion_template.md` (English), adapted for German -> Polish lists.

Workflow:
1. Photo of the vocabulary list -> OCR -> save raw text as `org_de_N.txt`.
2. Apply the rules below (manually or with the prompt in section 4) -> save as `final_de_N.txt`.
3. Copy the result to `source-de.txt` and run `conv2mp3de.py` (generates MP3 files into `output/`).

Why the format is strict: `conv2mp3de.py` takes **only the text before the first comma** of each line
and reads it with gTTS (`lang="de"`). Lines starting with `#` are skipped. The text before the comma is also
used as the MP3 file name (`/` and `\` are removed from it).

---

## 1. Target format of `final_de_N.txt`

```
# <section title>
<German headword>, <Polish translation>
<German headword>, <Polish translation>

# <next section title>
<German headword>, <Polish translation>
...
```

- One entry per line, UTF-8.
- Section title on its own line, prefixed with `# ` (the script skips it).
- **No** blank line between the section title and its first entry.
- One blank line between the last entry of a section and the next `# title` (no blank line before the first title).
- File ends with a single newline, no trailing spaces.

---

## 2. Conversion rules

| # | Rule | OCR input (org) | Output (final) |
|---|------|-----------------|----------------|
| 1 | A line without the ` – ` separator that is a category name (Polish) is a section title -> `# Title` | `Nabiał` | `# Nabiał` |
| 2 | Replace the separator ` – ` (en dash / `-` / `—`) between German and Polish with `, ` | `das Brot – chleb` | `das Brot, chleb` |
| 3 | Several Polish synonyms: separate with ` / ` instead of `,` | `pieczywo, drobne wypieki` | `pieczywo / drobne wypieki` |
| 4 | Each line contains **exactly one comma** (headword separator). The German part must contain no comma (gTTS would read only the part before it) – rewrite or split such an entry | `die Wurst – wędlina, kiełbasa` | `die Wurst, wędlina / kiełbasa` |
| 5 | Keep the article (`der` / `die` / `das`) in the German part of nouns, do not change the gender or the word form | `die Nudel` | `die Nudel` |
| 6 | Gender variants of one noun (`der / das X`): one line, slash **without spaces** | `der / das Joghurt – jogurt` | `der/das Joghurt, jogurt` |
| 7 | Singular and plural given in one entry (`der X / die Xs`): split into **two lines**; mark the plural in Polish with `(l. mn.)` | `der Bioladen / die Bioläden – sklep ze zdrową żywnością` | `der Bioladen, sklep ze zdrową żywnością` + `die Bioläden, sklep ze zdrową żywnością (l. mn.)` |
| 8 | Two different phrases separated by ` / ` in a German phrase (`Was / Wie viel kostet ...?`, `Das wär's. / Das wäre alles.`): split into **separate lines**, write each variant in full | `Was / Wie viel kostet ...? – Ile kosztuje ...?` | `Was kostet ...?, Ile kosztuje ...?` + `Wie viel kostet ...?, Ile kosztuje ...?` |
| 9 | If after splitting two lines have the same Polish text, add a short hint in brackets at the end of the Polish part so they can be told apart (e.g. `(kurz)` / `(lang)`) | `Das wär's. / Das wäre alles. – To wszystko.` | `Das wär's, To wszystko. (kurz)` + `Das wäre alles, To wszystko. (lang)` |
| 10 | Two synonyms joined by ` / ` that are different words (e.g. `die Lieblingsspeise / das Lieblingsgericht`): prefer two separate lines, one word each (the `/` would otherwise be heard/removed in the file name) | `die Lieblingsspeise / das Lieblingsgericht – ulubiona potrawa` | `die Lieblingsspeise, ulubiona potrawa` + `das Lieblingsgericht, ulubiona potrawa` |
| 11 | Remove the final `.` of a German sentence (it ends up in the file name); **keep** `?`, `!` and `...` | `Ist das alles?` / `Ich hätte gern ...` / `Sonst noch etwas?` / `Wir haben heute Orangen im Angebot.` | `Ist das alles?` / `Ich hätte gern ...` / `Sonst noch etwas?` / `Wir haben heute Orangen im Angebot` |
| 12 | Keep the final `.` in the **Polish** part of full sentences | `... – Dzisiaj pomarańcze są w promocji.` | `..., Dzisiaj pomarańcze są w promocji.` |
| 13 | Polish forms with a slash (`panu/pani/państwu`, `pan/pani`) stay unchanged (no spaces around `/`) | `Czy mogę panu/pani/państwu pomóc?` | same |
| 14 | Fix OCR errors in German letters (`ä ö ü ß`) and words | `Brotchen`, `suß`, `Soße` | `Brötchen`, `süß`, `Soße` |
| 15 | Fix OCR errors in Polish letters and obvious typos | `zólty`, `sniadanie` | `żółty`, `śniadanie` |
| 16 | Join entries wrapped onto the next line into one line | `die Lieblingsspeise –` + `ulubiona potrawa` | one line |
| 17 | Split lines where OCR glued several entries together (look for `– ` in the middle of a line) – one entry per line | | |
| 18 | Remove page noise (page numbers, bullets `•`, stray characters such as `|`, `§`) | | |
| 19 | Keep the original order of entries and sections; do not translate, add or drop entries | | |
| 20 | Entries that appear twice (e.g. `die Zitrone`) are kept as in the original – mention them in a note after conversion | | |

---

## 3. Known traps (issues left in `final_de_1.txt`, check them after conversion)

| Line in final_de_1.txt | Problem | Should be |
|---|---|---|
| `Was viel kostet ...?, Ile kosztuje ...? (Was)` | lost word, wrong variant hint | `Was kostet ...?, Ile kosztuje ...?` |
| `Wie viel kostet ...?, Ile kosztuje ...? (Wie)` | hint not needed once both variants are written in full | `Wie viel kostet ...?, Ile kosztuje ...?` |
| `Das wär's, To wszystko. (kurtz)` | typo | `... (kurz)` |
| `der Bioladen, ... (der)` / `die Bioläden, ... (die)` | article as hint is unclear | `die Bioläden, sklep ze zdrową żywnością (l. mn.)` |
| `die Lieblingsspeise / das Lieblingsgericht, ulubiona potrawa` | two words + `/` in one line | two separate lines (rule 10) |
| `die Zitrone` in `Warzywa i owoce` and in `Rzeczowniki` | duplicate (same MP3 generated twice) | keep or remove consciously |
| `Wir haben heute Orangen im Angebot, ...` | final `.` removed in German part - correct | keep this behaviour (rule 11) |

Always use `, ` (comma + space) as the only separator between German and Polish part.

---

## 4. Prompt to reuse (for an AI assistant)

```
Below is raw OCR text of a German vocabulary list (German headword – Polish
translation, section titles in Polish). Convert it to the format:

  # <section title>
  German headword, Polish translation
  German headword, Polish translation

  # <next section title>
  ...

Rules:
- section titles (lines without " – " separator) -> "# Title"; no blank line after the title,
  one blank line before every next title
- replace the separator " – " between German and Polish with ", "
- every line has exactly one comma (the separator); no comma in the German part;
  Polish synonyms separated with " / " instead of ","
- keep articles (der/die/das) of nouns; `der / das X` -> `der/das X` (no spaces around "/")
- singular/plural in one entry -> two lines, plural gets "(l. mn.)" in the Polish part
- German phrase with alternatives separated by " / " (e.g. "Was / Wie viel kostet ...?") ->
  separate lines with full phrases; if the Polish text is identical, add a short hint in brackets
  at the end of the Polish part (e.g. "(kurz)" / "(lang)")
- remove the final "." from the German part of sentences, keep "?", "!" and "..."
- keep "." at the end of Polish sentences; keep "panu/pani/państwu" style slashes unchanged
- join wrapped lines, split lines where several entries were glued together
- fix OCR errors in German (ä ö ü ß) and Polish diacritics
- remove bullets and page noise, keep original order, do not translate or drop entries
- no trailing spaces, file ends with a single newline
- output only the converted text

OCR TEXT:
<paste content of org_de_N.txt here>
```

---

## 5. Blank skeleton for a new file

`org_de_N.txt` (raw OCR, paste here):

```
<raw OCR text>
```

`final_de_N.txt` (expected result):

```
# <section title>
der/die/das headword, Polish translation
phrase?, Polish translation

# <next section title>
headword, Polish translation / synonym
```

---

## 6. Example (from org_de_1 -> final_de_1)

Input:
```
Nabiał
die Butter – masło
der / das Joghurt – jogurt
Sklepy
der Bioladen / die Bioläden – sklep ze zdrową żywnością
Zakupy
Was / Wie viel kostet ...? – Ile kosztuje ...?
Wir haben heute Orangen im Angebot. – Dzisiaj pomarańcze są w promocji.
Das wär's. / Das wäre alles. – To wszystko.
Przymiotniki
deftig – pożywny
```

Output:
```
# Nabiał
die Butter, masło
der/das Joghurt, jogurt

# Sklepy
der Bioladen, sklep ze zdrową żywnością
die Bioläden, sklep ze zdrową żywnością (l. mn.)

# Zakupy
Was kostet ...?, Ile kosztuje ...?
Wie viel kostet ...?, Ile kosztuje ...?
Wir haben heute Orangen im Angebot, Dzisiaj pomarańcze są w promocji.
Das wär's, To wszystko. (kurz)
Das wäre alles, To wszystko. (lang)

# Przymiotniki
deftig, pożywny
```
