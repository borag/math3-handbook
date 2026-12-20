# Turkish style guide

The rules for the Turkish edition of Math 3.0. They follow the spirit of [writing.md](../../docs/writing.md) and the
principles of [languages.md](../../docs/languages.md): a translation never adds, removes or reorders content, and the
structure check (I001) must pass.

## 1. Voice

- The book speaks to the reader as **siz**, from the first volume to the last: "Bu bölümde kutuyu bir harfle yazmayı
  öğreneceksiniz."
- Instructions use the short polite imperative in **-In**: "İfadenin değerini bulun.", "Tabloyu tamamlayın." Not
  "-InIz" ("bulunuz"), and never the bare "sen" form ("bul").
- Where English says "we" in a proof or a computation, Turkish uses the first person plural: "Şimdi gösterelim",
  "buluruz".
- Short sentences, one idea in each. Split an English sentence when Turkish word order makes it long. Do not merge
  sentences.
- Plain words. No filler ("şunu belirtmek gerekir ki", "aslında", "oldukça").

## 2. Terms

- The terms are the `tr` terms of the concept registry (`concepts/*.yaml`). A translator uses them and does not choose
  others. A new term goes into the registry first, in its own change.
- Sources, in this order: the MEB textbooks of the level of the volume, the spelling of TDK (Türk Dil Kurumu), and
  TÜBA Türkçe Bilim Terimleri Sözlüğü for university and later levels.
- One term for each concept in the whole book. Do not vary a term for style.
- The bold term at the home of a concept is exactly the registry term, in the form that the registry gives, with Turkish
  suffixes outside the bold where the sentence needs them: `**değişken**ler`.

## 3. Numbers and mathematics

- Mathematics is shared with English and stays as it is: formulas, labels, numbers in `$...$`.
- The decimal separator is the **point** in the whole book, in formulas and in prose, so that a number reads the same
  in a sentence and in the formula beside it. The front matter of each volume says so once.
- Numbers in prose are written as in English, with no thousands separator inside formulas.
- Words inside `\text{...}` are translated; the formula around them is not changed.

## 3a. Everyday words

The same English word gets the same Turkish word in every chapter. These come from the reviewed pilot.

| English | Turkish | not |
| --- | --- | --- |
| story | hikâye | öykü |
| marble | bilye | misket |
| check (a result) | kontrol edin; the noun is “kontrol” | sınayın, sınama |
| test with a number | bir sayıyla deneyin | |
| call the number $n$ | sayıya $n$ deyin | diyelim (the book speaks to the reader) |
| A has 3 times as many as B | A'nın …ı B'ninkinin üç katı | A, B'nin üç katı …a sahip |
| have (things) | A'nın … var | sahip olmak, except where no other wording works |
| equal parts | eşit parçalar | eş parçalar |
| a quarter, a third | dörtte bir, üçte bir | çeyrek |
| learner | öğrenci | |
| euro, cent | avro, sent | |

Sentences follow Turkish order, not English order: “Ben'in bilye sayısı Ana'nınkinin üç katı”, not
“Ben, Ana'nın üç katı kadar bilyeye sahip”.

## 4. Typography

- Quotation marks are “ and ” (and ‘ ’ inside them).
- The dashes and the ellipsis character are not used, as in English (W001).
- Text is in Unicode NFC (I005). Use the letters ç, ğ, ı, İ, ö, ş, ü, never their look-alikes.
- Capitals follow Turkish: i → İ, ı → I.
- Suffixes after a number or a symbol take an apostrophe: `$n$'nin değeri`, `3'ü`. Choose the suffix by how the symbol
  is read aloud ("n" is read "ne": `$n$'nin`; "3" is read "üç": `3'ün`).
- A reference (`@fig:…`, `@sec:…`, `@exr:…`, `@eq:…`) never takes a suffix, because the reader prints it as a word and a
  number that the suffix cannot follow. Write around it: "@fig:let-border içindeki", "@fig:let-opening ile gösterilen",
  "@exr:let-diophantus ile deneyebilirsiniz".

## 4a. Figures

- Each figure with English labels has a file `i18n/tr/figs/<volume>/<figure>.yaml` that maps each English label to its
  Turkish label, one line each. `mhb figs --lang tr` draws the Turkish picture from it.
- A Turkish label is never longer than the English one. The pictures are drawn for the English lengths, and longer
  labels overlap (the pilot found this in s11-let-opening). Prefer short forms: "2 ile çarpın" for "double",
  "2'ye bölün" for "halve", "$n$ tutun" for "think of $n$".
- After drawing, look at each picture before the file is committed.

## 4b. Words and forms decided in the school volumes

Decided while fixing S1 to S6 (with S10 and S11), approved 2026-12-20. Use them in every volume.

- **Box names** exactly as `strings.yaml` prints them: "Kendinizi sınayın", "Dikkat", "Biliyor musunuz?", "Aileler
  için". The parents' note is "Aileler ve öğretmenler için bir not"; its help list starts "Nasıl yardım edebilirsiniz:".
  ("Kendinizi sınayın" is the box name; for checking a result the verb is still "kontrol edin".)
- **Headings and references.** "Why it works" is "Neden işe yarar". Chapter goals: "Bu bölümde şunları
  öğreneceksiniz:" then "-mak/-mek" items. A chapter of the book: "Bölüm 4'te", "(Bölüm 4)", "Bölüm 4 ve 5'te",
  never "4. bölümde". A figure: "@fig:x içindeki resme bakın", never "@fig:x şekline bakın". Game names are noun
  phrases ("Toplamı kapatma"), not imperatives.
- **Names.** Ann is Ana. Where the character Kim appears, do not use "kim/kimin" as a question word: "hangi çocuk",
  "hangisi". Do not put the pronoun "ben" next to the name Ben.
- **Place value.** Places: "birler / onlar / yüzler / binler basamağı", "onda birler / yüzde birler / binde birler
  basamağı". Units: "birlik / onluk / yüzlük / binlik", "on binlik / yüz binlik". Thousand as a plain number is "bin".
  Base ten blocks: küçük küp, çubuk, plaka (büyük plaka). Sticks: deste (a bundle of ten), tek çubuk, lastik.
- **Numbers.** Whole number is "doğal sayı"; "tam sayı" is only integer; the whole part of a mixed number or a decimal
  is "tam kısım". "Exact" is "kesin" (kesin sayı, kesin toplam). Thousands in prose have no separator: 2300.
  Number words have no commas: "üç milyon kırk bin beş yüz". Decimals are read with "nokta": "iki nokta sıfır beş".
- **Suffixes after mathematics** follow the last spoken word: $\frac{3}{4}$'ü (dörtte üçü), $\frac{1}{4}$'i,
  $\frac{2}{3}$'si, $46 \times 25$'i, 1 kg'ın, 600 g'ı. "2 sevenths" is "2 tane yedide bir"; a decimal count needs
  no "tane": "35 yüzde bir".
- **Percent** is written with the sign first, as Turkish does: $\%35$, read "yüzde 35", suffix by the reading:
  $\%35$'i, $\%20$'si. "Hundredth" (yüzde bir) is the place or the fraction; where it could be read as 1 percent,
  write "yüzde birlik" or rephrase.
- **Operations.** Remainder: `\text{ kalan }`, read "14 bölü 4 eşittir 3, kalan 2"; in long division the rest after
  each step is "artan", only the last one is "kalan". Carrying: "4 yazın, 1 elde var", "1'i elde olarak aktarın";
  borrowing: "onluk bozmak" (for adults "komşudan onluk almak"). Double: "iki katı"; "ikiz toplama" only for sums
  like 7 + 7. "In columns" is "alt alta".
- **Everyday words.** sayma pulu / pul (counter), boya kalemi (crayon), ataş, pipet, torba (bag), kek (cake and
  muffin), turta (pie), madenî para, kâğıt para, "10'luk madenî para" with no currency unless the English names one,
  satıcı, kese, tabaka (sheet of paper), ızgara (grid), terazi, sürahi, ölçü kabı.
- **Rows and bars.** Rows of an array, a grid or a table: "satır"; columns "sütun"; rows of counters in a ten frame
  and of chairs: "sıra". A bar in a bar graph: "sütun"; a bar model: "şerit"; a ribbon: "kurdele". Shaded "boyalı",
  hatched "taralı". A cell of a hundred square: "hücre".
- **Time.** "saat tam 3", "3 buçuk", "3'ü çeyrek geçe", "4'e çeyrek kala", "saat başı"; never "üç buçuk saat" for a
  clock reading. Day names are lowercase in a sentence.
- **English words.** Where the English is about English words (fourteen and forty, tenths, improper), keep the point
  and mark it: "İngilizcede “fourteen” (on dört) …". Do not rewrite it for Turkish; reviewers may propose
  adaptations.
- **Figure labels.** Place-value headings (birler, onlar, onda birler …) may be longer than the English when the
  picture has room; look at the drawn picture.

## 5. Front matter

```yaml
---
title: <the title in Turkish>
source: content/<path of the English file>
source_hash: "<from mhb i18n status --lang tr --files>"
translator: agent:tr-claude-2026-12
reviewed_by: ""
---
```

`reviewed_by` stays empty until a person who reads mathematics in Turkish has read the file. The reviewer then writes their name there, as in `reviewed_by: "Bora Gonul"`.

## 6. Updates

When the English file changes, its Turkish file is "behind". The update changes only the paragraphs that changed in
English, then records the new `source_hash`. A reviewed file that changes goes back to `reviewed_by: ""` until the
reviewer reads the changed paragraphs.
