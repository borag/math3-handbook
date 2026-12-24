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
- Thousands: four-digit numbers have no separator (2300). From five digits on, a thin space separates thousands,
  in prose and in inline math: 25 000, `$25\,000$`. Never a comma (Turkish readers take it as a decimal) and never a
  dot (the book's decimal sign). Display math keeps the English form, because it must equal the English.
- Words inside `\text{...}` are translated; the formula around them is not changed. Exception: where `\text{}` is
  notation (a function name such as `\text{area}` in G2), it stays as in the English (section 4d, item 21).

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

Sentences follow Turkish order, not English order: “Eren'in bilye sayısı Ayşe'ninkinin üç katı”, not
“Eren, Ayşe'nin üç katı kadar bilyeye sahip”.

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
- **Headings and references.** "Why it works" is "Neden işe yarar". Chapter goals follow the English
  lead line: "In this chapter you will learn:" is "Bu bölümde şunları öğreneceksiniz:", "After this chapter you
  can:" is "Bu bölümün sonunda şunları yapabileceksiniz:"; then "-mak/-mek" items. A chapter of the book: "Bölüm 4'te", "(Bölüm 4)", "Bölüm 4 ve 5'te",
  never "4. bölümde". A figure: "@fig:x içindeki resme bakın", never "@fig:x şekline bakın". Game names are noun
  phrases ("Toplamı kapatma"), not imperatives.
- **Names.** Ana and Ann are Ayşe in all books ("Ana" means mother), Lan is Canan and Ben is Eren ("lan" is rude in Turkish and "ben" means "I"); also in the labels of pictures.
  In S21, @ex:mpr-games, Ben is Berk, because the letter B stands for the name. Not changed: real people (Ben Green, G. Lan), Ben-Or and the operator $\operatorname{Lan}$. Where the character Kim appears, do not use "kim/kimin" as a question word: "hangi çocuk",
  "hangisi".
- **Place value.** Places: "birler / onlar / yüzler / binler basamağı", "onda birler / yüzde birler / binde birler
  basamağı". Units: "birlik / onluk / yüzlük / binlik", "on binlik / yüz binlik". Thousand as a plain number is "bin".
  Base ten blocks: küçük küp, çubuk, plaka (büyük plaka). Sticks: deste (a bundle of ten), tek çubuk, lastik.
- **Numbers.** Whole number is "doğal sayı"; "tam sayı" is only integer; the whole part of a mixed number or a decimal
  is "tam kısım". "Exact" is "kesin" (kesin sayı, kesin toplam). Thousands in prose have no separator: 2300.
  Number words have no commas: "üç milyon kırk bin beş yüz". Decimals are read with "nokta": "iki nokta sıfır beş".
- **Suffixes after mathematics** follow the last spoken word: $\frac{3}{4}$'ü (dörtte üçü), $\frac{1}{4}$'i,
  $\frac{2}{3}$'si, $46 \times 25$'i, 1 kg'ın, 600 g'ı. "2 sevenths" is "2 tane yedide bir"; in a decimal
  count too: "35 tane yüzde bir". A decimal is read "sıfır tam yüzde otuz beş" first, "sıfır nokta üç beş" second.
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
- **Time.** "saat tam 3", "3 buçuk", "3'ü çeyrek geçiyor", "4'e çeyrek var" ("geçe" and "kala" only for "when?"), "saat başı"; never "üç buçuk saat" for a
  clock reading. Day names are lowercase in a sentence. Durations in a sentence are written out: "2 saat 30 dakika",
  "45 saniye", for the English "2 h 30 min", "45 s". Short forms only in compound units (km/sa, m/dk, L/dk) and in
  figure labels and tables.
- **English words.** Where the English is about English words (fourteen and forty, tenths, improper), keep the point
  and mark it: "İngilizcede “fourteen” (on dört) …". Do not rewrite it for Turkish; reviewers may propose
  adaptations.
- **Figure labels.** Place-value headings (birler, onlar, onda birler …) may be longer than the English when the
  picture has room; look at the drawn picture.

## 4c. University volumes: rules decided in the A1 pilot

These hold in every university volume, beside sections 1–4b.

**Logic words.** "if and only if" and "exactly when" are "ancak ve ancak … ise", with the condition before the
main verb; never "gerek ve yeter koşul", "tam olarak … iken" or a bare "ancak". "exactly one" is "tek bir",
never "tam bir". "unique" is "tek". Keep every quantifier, negation and direction of an implication exactly:
the pilot found "some pairs" written as "no pair" and a dropped "not".

**Bold terms.** At a concept's home: `**registry term**suffix (English term)`, the gloss once, only at the home,
and not when the two words are the same (no "**limit** (limit)"). A sentence never starts with the bold term:
write "… **term** denir". No bold where the English has none.

**References.** Chapter "Bölüm N", never "N. Bölüm" (a line starting "N." becomes a numbered list); section
"kısım": "Bu kısımda", "@sec:x kısmında". No suffix after an @ref: "@thm:x gereğince", "@eq:x eşitliğinden",
"@exr:x alıştırmasında". Citation locators in Turkish: "[@key, Bölüm 8]", "Kısım 3.4", "Ders 20 ile 22 arası", "s. 45".

**Display math.** It keeps the English symbols, their order and the final "." or ",". Words in `\text{}` are
translated, keeping the number and order of the groups: `\text{ve}`, `\text{yani}`, `\text{eğer }`,
`\text{şu değerler için: } i = 1, \dots, n`, `\text{uzay: } \mathbb{R}^n`. Put the verb before the display
("… şudur:"), never a bare "olur." after it. Percent has the sign first here too (`\%50`).

**Suffixes on letters** follow the Turkish letter name: $W$'nin, $k$'nin (ke), $q$'nun, $H$'nin, $A'$'nın.

**Algorithms** in `::: algorithm` blocks are Turkish, with "-In" imperatives: "girdi:", "… için:",
"$x = …$ olsun", "döndürün" (return). Index terms `[…]{.idx}` are Turkish in base form, suffix outside.

**Fixed words.** ispat, teorem, lemma, önerme, sonuç (corollary), tanım, açıklama (remark), test / test etmek.
Matrix or vector entry "eleman" ("girdi" only for an algorithm's input). direction "yön". stretch "uzatma"
(germe is span), shear "kayma", shift "kaydırma". dot product "standart iç çarpım" where the text tells it from
a general inner product. exact "kesin". library "kütüphane". Lean function "fonksiyon". zero space
"$\{\mathbf{0}\}$ uzayı" (sıfır uzayı is the null space). Picture in prose "resim". Headings "Ön koşullar",
"Kendinizi sınayın". (For "direction" see also section 4d, item 20.)

**Names** of theorems and methods keep the person's name in Turkish spelling (Pisagor, Öklid, Gauss);
Lean code, bibliography keys, URLs and book titles stay as they are.

## 4d. Kitap genelinde kararlar (2026-12-20)

Approved for the whole book (all volumes, the registry, titles and citations). They override any earlier rule.

1. theory: "teori" everywhere, also in titles (Olasılık Teorisi, Sayı Teorisi, Kümeler Teorisi, Çizge Teorisi,
   Galois Teorisi). Never "kuram"; "kuramsal" → "teorik".
2. "birebir" (TDK), never "bire bir": birebir fonksiyon, birebir eşleme, birebir örten.
3. torus: "simit" in plain prose; registry terms with "tor" (karmaşık tor, toral) stay.
4. percent: $\%95$ (section 4b); "yüzde" alone as a word ("yüzde kaçı") may stay.
5. up to X: "X farkıyla" (izomorfizma farkıyla, işaret farkıyla); never "X'e kadar" or "X'a göre" in that sense.
6. -oid → TDK "-oit": paraboloit, elipsoit, hiperboloit, sferoit, kardioit, sikloit; before a vowel "-oid-"
   (paraboloidi, elipsoide).
7. unit of a ring: "tersinir eleman", group of units "tersinir elemanlar grubu". "birim" only for identity, unit
   vectors, unit circle and units of measure. Exception: in T2 the units of a ring of integers are "birim"
   (birimler grubu, temel birim, Dirichlet birim teoremi), as in the registry terms of T2.
8. geodesic: "jeodezik" (jeodezik eğrilik, jeodezik üçgen).
9. isolated: "yalıtılmış", never "izole".
10. Type I/II error: "birinci tür hata / ikinci tür hata".
11. rank (statistics, rank tests): "rank"; "sıra istatistiği" is the order statistic.
12. median: "ortanca" everywhere (ortancaların ortancası), never "medyan".
13. digit: "basamak"; "rakam" only for the written symbols 0–9 where the English says numeral or symbol.
14. coupling (probability): "bağlaşım", not "eşleme".
15. real: "gerçek" everywhere (N3 is "Gerçek Analiz"), never "gerçel".
16. co- prefix: "ko-" written joined: koçekirdek, kolimit, koçarpım, koeşitleyici, kobirim, koimge, koboyut;
    never "eş çekirdek".
17. memoization: "bellekleme".
18. quadratic field: "kuadratik cisim".
19. coin letters in formulas stay H/T as in the English; prose says tura / yazı.
20. direction: "yön"; "doğrultu" only for the orientation-free direction of a line.
21. Notation in `\text{}` that names a function stays English (G2 `\text{area}`).
- A line must not begin with a number and a dot that is not a list number: "2. madde …" is shown as a list item. Write
  "Madde 2 …" or put a backslash before the dot: `2\. madde …`; in a list item `3. 2\. madde …`.
- "Commutes with" is "… ile değişmelidir / değişmeli olan", never "… ile değişir / değişen" (varies with).
- disc (the filled figure): "disk" in the university volumes (kapalı disk, birim disk, yakınsaklık diski), as in the
  registry; the school volumes keep "daire". "Dairesel halka" (annulus) and "dairesel" (circular) stay.
- converse = "karşıt" (F1: "Karşıtı da doğrudur"), inverse of a statement = "ters", contrapositive = "karşıt ters", conversely = "Tersine".
- Ranges: "Chapters 1 to 6" is "Bölüm 1-6" (Bölüm 3-5'ten, Kısım 2-4'teki, 40-50 yaş) or "1 ile 6 arası(ndaki)"; never
  "Bölüm 1 ile 6", which means only 1 and 6. In S1 to S8 prefer "arası", because "-" looks like a minus sign.
- "tek bir" means "exactly one". For "in one common subspace", "in one set of the cover" write "bir", "ortak bir" or
  "aynı".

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
