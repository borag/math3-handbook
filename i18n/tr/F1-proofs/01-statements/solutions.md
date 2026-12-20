---
title: Çözümler
source: content/F1-proofs/01-statements/solutions.md
source_hash: "daa58f35"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:stmt-statements
1. (a) Bir önerme, yanlış. (b) Önerme değil: doğruluğu $x$'e bağlıdır. (c) Önerme değil: bir emirdir. (d) Bir önerme, yanlış: sonsuz sayıda asal vardır. (e) Bir önerme, doğru: 10, 5'in katıdır.
2. $x = 3$ için: $9 - 15 + 6 = 0$, doğru bir önerme. $x = 4$ için: $16 - 20 + 6 = 2$, bu yüzden önerme yanlıştır.
3. Örneğin: “2'den büyük her çift sayı iki asalın toplamıdır” ya da “$p + 2$ de asal olan sonsuz sayıda $p$ asalı vardır”.
:::

::: answer chk:stmt-not-and-or
1. $p$ Y, $q$ D'dir. Bu yüzden $\neg p$ D, $p \wedge q$ Y, $p \vee q$ D ve $\neg p \wedge \neg q$ Y'dir.
2. $2^4 = 16$ satır. İlk üçü D D D D, D D D Y, D D Y D, sonuncusu Y Y Y Y'dir ($p, q, r, s$ sırasıyla).
3. D D, D Y, Y D, Y Y satırlarında değerler D, Y, D, D'dir.
4. “$1 \le x \le 2$” ifadesi $\neg(x < 1) \wedge \neg(x > 2)$'dir. Değillemesi, @sec:equivalence kısmındaki De Morgan yasasına veya $\wedge$ tablosuna göre $(x < 1) \vee (x > 2)$'dir.
:::

::: answer chk:stmt-if-then
1. “$3 < 2$ ise $3 = 5$” doğrudur, çünkü hipotezi yanlıştır. “$3 < 2$ ancak ve ancak $3 = 5$” doğrudur, çünkü iki parça da yanlıştır.
2. “Bir üçgen eşkenar ise ikizkenardır.” Bu doğrudur. Karşıtı olan “bir üçgen ikizkenar ise eşkenardır” yanlıştır: kenarları 2, 2, 3 olan üçgen ikizkenardır ve eşkenar değildir.
3. $p$ yanlış ve $q$ doğru.
4. Hayır. Söz şudur: “tatlı alıyorsanız tabağınızı bitirmişsinizdir”. Hipotezi olan “tatlı alırsınız” yanlıştır, bu yüzden söz tutulmuştur.
:::

::: answer chk:stmt-equivalence
1. $x \le 0$ veya $y \le 0$.
2. Karşıt ters: “bir doğal sayı 5'e bölünmüyorsa 5 ile bitmez”. Koşullu önerme gibi doğrudur. Karşıt: “bir doğal sayı 5'e bölünüyorsa 5 ile biter”. Yanlıştır: 10, 5'e bölünür ve 0 ile biter.
3. $\neg(p \vee \neg q) \equiv \neg p \wedge \neg\neg q \equiv \neg p \wedge q$, De Morgan yasası ve çift değilleme ile.
4. Hayır. $p$'nin Y, $q$'nun D olduğu satırda $p \Rightarrow q$ D, $\neg p \Rightarrow \neg q$ Y'dir.
:::

::: answer chk:stmt-tautologies
1. Bir totoloji. İlk parça $p \Rightarrow q$ yalnızca $p$ D ve $q$ Y iken yanlıştır ve o satırda ikinci parça $q \Rightarrow p$ doğrudur.
2. Geçerli. $\neg p$ öncülü yalnızca $p$ Y iken doğrudur ve o zaman $p \vee q$ yalnızca $q$ D iken doğrudur.
3. Modus tollens.
4. Bira içen kişi (yaşına bakın) ve 16 yaşındaki kişi (içeceğine bakın). Meyve suyu içen ve 25 yaşındaki kişi kuralı bozamaz.
:::

::: answer chk:stmt-lean
1. Ad `mp_example`'dır. Hipotezler `p q : Prop` (iki önerme), `hp : p` ve `hpq : p → q`'dur. Önerme `q`'dur ve ispat `hpq hp`'dir.
2. $p$ ve $q$ önermeleri için: $p \wedge q$ ise $p$. Simgelerle $(p \wedge q) \Rightarrow p$.
3. Lean ilk satırı kabul eder, çünkü $3 + 4$ hesaplanınca 7 olur. İkinci satırı reddeder.
:::

## Alıştırmalar

::: solution exr:stmt-which-statements
1. Bir önerme, doğru: $2^{10} = 1024$.
2. Önerme değil: bir soru.
3. Bir önerme, yanlış: $91 = 7 \cdot 13$.
4. Bir önerme, doğru: $x^2 \ge 0$, bu yüzden $x^2 + 1 \ge 1$.
5. Önerme değil: $x$ harfi içeren açık bir cümle.
6. Önerme değil: bir emir.
7. Bir önerme. Bu Goldbach sanısıdır ve doğruluk değerini kimse bilmez.
:::

::: solution exr:stmt-truth-tables
Son sütunu @sec:not-and-or kısmındaki satır sırasıyla veriyoruz.

1. Y, D, Y, Y. İkisi de değil.
2. D, D, Y, D. İkisi de değil.
3. D, D, D, D. Bir totoloji: $p$ D iken içteki koşullu önerme $q \Rightarrow p$ D'dir.
4. Y, Y, Y, Y. Bir çelişki: ikinci parça yalnızca D Y satırında doğrudur ve orada ilk parça yanlıştır.
5. Üç harfle, D D D'den Y Y Y'ye: D, Y, Y, Y, D, Y, D, D. İkisi de değil.
:::

::: solution exr:stmt-translate
1. $p \wedge q$.
2. $\neg p \vee \neg q$, bu $\neg(p \wedge q)$'ya denktir.
3. $(p \wedge q) \Rightarrow r$.
4. $r \Rightarrow p$.
5. “$B$ olmadıkça $A$” ifadesi “$B$ değilse $A$” demektir. Burada $B$, $\neg r$'dir, bu yüzden formül $\neg\neg r \Rightarrow p$, yani $r \Rightarrow p$'dir. Madde 4 ile aynı şeyi söyler.
6. $(p \vee q) \wedge \neg(p \wedge q)$.
:::

::: solution exr:stmt-to-english
1. Tren geç kalmadı ve ben otobüse biniyorum.
2. Tren geç kalırsa otobüse binerim.
3. Otobüse binmezsem tren geç kalmamıştır.
4. Otobüse biniyorsam tren geç kalmıştır. (Otobüse ancak tren geç kalırsa binerim.)
5. Tren geç kalmadı ve ben otobüse binmiyorum. (Ne tren geç kaldı ne de ben otobüse biniyorum.)
6. Ancak ve ancak tren geç kalırsa otobüse binerim.

Madde 2 ve 3 aynı şeyi söyler: bunlar bir koşullu önerme ve onun karşıt tersidir.
:::

::: solution exr:stmt-negate
1. 12, 3'e bölünmez veya 12, 5'e bölünmez. (Bu doğrudur.)
2. $x > 0$ ve $x < 1$, yani $0 < x < 1$.
3. Yağmur yağıyor ve maç iptal edilmiyor.
4. Sayı asal değildir veya çifttir.
5. $n$ çifttir ve $n^2$ tektir.
:::

::: solution exr:stmt-converse-contrapositive
1. Karşıt: $n > 3$ ise $n > 5$. Karşıt ters: $n \le 3$ ise $n \le 5$. Koşullu önerme ve karşıt ters doğrudur. Karşıt $n = 4$ için yanlıştır.
2. Karşıt: $n$, 5'e bölünüyorsa $n$, 10'a bölünür. Karşıt ters: $n$, 5'e bölünmüyorsa $n$, 10'a bölünmez. Koşullu önerme ve karşıt ters doğrudur. Karşıt $n = 5$ için yanlıştır.
3. Karşıt: $n = 2$ ise $n^2 = 4$. Karşıt ters: $n \ne 2$ ise $n^2 \ne 4$. Karşıt doğrudur. Koşullu önerme ve karşıt ters, @prop:contrapositive önermesinin öngördüğü gibi, ikisi birden $n = -2$ için yanlıştır.
:::

::: solution exr:stmt-lean-read
1. `t1` için hipotezler `p` ve `q` önermeleri ile `hp : p` ve `hq : q` ispatlarıdır. Önerme $p \wedge q$'dur: $p$ ve $q$'dan $p \wedge q$ elde ederiz. `t2` için hipotezler `p`, `q`, `r` önermeleri ve `h : p ∧ q ∧ r`'dir. Önerme $r$'dir: simgelerle $(p \wedge (q \wedge r)) \Rightarrow r$.
2. `h`, `p ∧ (q ∧ r)` önermesini ispatlar, bu yüzden `h.2` ikinci parça olan `q ∧ r`'yi, `h.2.2` onun ikinci parçası olan `r`'yi ispatlar.
3. Lean son satırı reddeder. `hpq` makinesi `p` ispatını `q` ispatına çevirir, ama burada ona `q` ispatı verilmiş ve satır `p` iddia ediyor. “$p \Rightarrow q$ ve $q$, o hâlde $p$” çıkarımı @pit:stmt-affirm-consequent içindeki hatadır ve geçerli değildir, bu yüzden hiçbir ispat işe yaramaz. `10 - 3 = 7` satırı kabul edilir, çünkü $10 - 3$ hesaplanınca 7 olur.
:::

::: solution exr:stmt-laws-proof
1. $p \vee (p \wedge q)$ tablosu D, D, Y, Y'dir, yani $p$ sütunuyla aynıdır. Zincir için, her satırda $q \vee \neg q$ D'dir, bu yüzden $p \wedge (q \vee \neg q)$ her satırda $p$'nin değerini alır ve $p \equiv p \wedge (q \vee \neg q)$ olur. Sonra
$$ \begin{aligned} p \vee (p \wedge q) &\equiv (p \wedge (q \vee \neg q)) \vee (p \wedge q) \\ &\equiv ((p \wedge q) \vee (p \wedge \neg q)) \vee (p \wedge q) && \text{birinci dağılma yasası} \\ &\equiv (p \wedge q) \vee (p \wedge \neg q) && \text{değişme, birleşme, tek kuvvetlilik kuralları} \\ &\equiv p \wedge (q \vee \neg q) \equiv p && \text{birinci dağılma yasası.} \end{aligned} $$
2. İki tarafın tablosu da D, D, D, Y'dir. @ex:stmt-negate-implication ve ikinci dağılma yasasına göre $\neg(p \Rightarrow q) \vee q \equiv (p \wedge \neg q) \vee q \equiv (p \vee q) \wedge (\neg q \vee q)$. Madde 1'deki gibi $\neg q \vee q$ her satırda D'dir, bu yüzden bu ifade $p \vee q$'ya denktir.
3. İki taraf da yalnızca D D Y, D Y Y ve Y D Y satırlarında yanlıştır; bu satırlarda $r$ yanlış, $p$ veya $q$ doğrudur. Zincir: $(p \Rightarrow r) \wedge (q \Rightarrow r) \equiv (\neg p \vee r) \wedge (\neg q \vee r) \equiv (\neg p \wedge \neg q) \vee r \equiv \neg(p \vee q) \vee r \equiv (p \vee q) \Rightarrow r$; sırasıyla @prop:implication-as-or, değişme yasasıyla ikinci dağılma yasası, De Morgan yasası ve yine @prop:implication-as-or ile.
4. İki taraf da yalnızca D D ve Y Y satırlarında doğrudur. Zincir: $\neg p \Leftrightarrow \neg q \equiv (\neg p \Rightarrow \neg q) \wedge (\neg q \Rightarrow \neg p) \equiv (q \Rightarrow p) \wedge (p \Rightarrow q) \equiv p \Leftrightarrow q$; sırasıyla @prop:stmt-iff-two-implications, iki kez @prop:contrapositive ve değişme yasası ile.
:::

::: solution exr:stmt-second-distributive
1. D D D'den Y Y Y'ye satırlarında $q \wedge r$ sütunu D, Y, Y, Y, D, Y, Y, Y'dir. Böylece $p \vee (q \wedge r)$ D, D, D, D, D, Y, Y, Y olur. $p \vee q$ ve $p \vee r$ sütunları D, D, D, D, D, D, Y, Y ve D, D, D, D, D, Y, D, Y'dir; tümel evetlemeleri D, D, D, D, D, Y, Y, Y'dir. İki sütun aynıdır.
2. De Morgan yasalarına göre $\neg(p \vee (q \wedge r)) \equiv \neg p \wedge (\neg q \vee \neg r)$ ve $\neg((p \vee q) \wedge (p \vee r)) \equiv (\neg p \wedge \neg q) \vee (\neg p \wedge \neg r)$. Bu ikisi, $p$, $q$, $r$ yerine $\neg p$, $\neg q$, $\neg r$ konarak birinci dağılma yasasıyla denktir. Değillemeleri her satırda aynı olan iki formül her satırda aynıdır, bu yüzden ikinci kural geçerlidir.
3. $a = b = c = 1$ için: $a + bc = 2$ ve $(a + b)(a + c) = 4$. Genel olarak $(a + b)(a + c) = a^2 + ab + ac + bc$, bu yüzden eşitlik ancak ve ancak $a^2 + ab + ac = a$, yani $a(a + b + c - 1) = 0$ ise geçerlidir: $a = 0$ veya $a + b + c = 1$ olduğunda.
:::

::: solution exr:stmt-xor
1. $p \oplus q$ Y, D, D, Y ve $p \Leftrightarrow q$ D, Y, Y, D'dir. Bir sütunun her değeri öbürünün değillemesidir.
2. $p \oplus q$ formülü ancak ve ancak $p$, $q$'dan tek biri D ise D'dir ve $\oplus\, r$ işlemi değeri ancak ve ancak $r$ D ise değiştirir. Bu yüzden $(p \oplus q) \oplus r$ ancak ve ancak üç harfin tek sayıda tanesi D ise D'dir. Aynı gerekçe $p \oplus (q \oplus r)$ için de işler. Her iki sütun da D D D'den Y Y Y'ye satırlarında D, Y, Y, D, Y, D, D, Y'dir.
3. $p \oplus p$, $p$'yi kendisiyle karşılaştırır, bu yüzden iki satırda da Y'dir. Sonra $p \oplus$ Y, $p$'nin değerini, $p \oplus$ D ise $\neg p$'nin değerini alır. $q$ Y ise $(p \oplus q) \oplus q$, $p$'dir. $q$ D ise $\neg\neg p$'dir, yani $p$'dir.
4. $p$ Y ise iki taraf da Y'dir. $p$ D ise iki tarafın da değeri $q \oplus r$'nin değeridir. Yani $\wedge$, $\oplus$ üzerine dağılır. $\vee$ işlemi dağılmaz: D D D satırında $p \vee (q \oplus r)$ D'dir ve $(p \vee q) \oplus (p \vee r)$, D $\oplus$ D olduğundan Y'dir.
:::

::: solution exr:stmt-implication-brackets
1. Y D Y satırında $(p \Rightarrow q) \Rightarrow r$, D $\Rightarrow$ Y olduğundan Y'dir; $p \Rightarrow (q \Rightarrow r)$ ise $p$ yanlış olduğundan D'dir.
2. $p \Rightarrow (q \Rightarrow r) \equiv \neg p \vee (\neg q \vee r) \equiv (\neg p \vee \neg q) \vee r \equiv \neg(p \wedge q) \vee r \equiv (p \wedge q) \Rightarrow r$; sırasıyla iki kez @prop:implication-as-or, birleşme yasası, De Morgan yasası ve @prop:implication-as-or ile.
3. $p \Rightarrow (q \wedge r) \equiv \neg p \vee (q \wedge r) \equiv (\neg p \vee q) \wedge (\neg p \vee r) \equiv (p \Rightarrow q) \wedge (p \Rightarrow r)$, ikinci dağılma yasasıyla.
4. Hayır. D Y Y satırında $(p \vee q) \Rightarrow r$ Y'dir, $(p \Rightarrow r) \vee (q \Rightarrow r)$ ise Y $\vee$ D olduğundan D'dir. Aslında $(p \Rightarrow r) \vee (q \Rightarrow r) \equiv \neg p \vee \neg q \vee r \equiv (p \wedge q) \Rightarrow r$.
:::

::: solution exr:stmt-valid-or-not
1. Geçerli. $\neg q$ öncülü yalnızca $q$ Y iken geçerlidir ve o zaman $p \vee q$ yalnızca $p$ D iken geçerlidir.
2. Geçerli. Zincir kuralı ilk iki öncülden $p \Rightarrow r$ verir ve $\neg r$ ile modus tollens $\neg p$ verir.
3. Geçerli. Bir satırın $q$'yu yanlış yaptığını varsayın. O zaman $p \Rightarrow q$ yalnızca $p$ Y iken doğrudur ve $\neg p \Rightarrow q$ yalnızca $\neg p$ Y iken, yani $p$ D iken doğrudur. İkisi birden olamaz, bu yüzden iki öncülün de doğru olduğu her satırda $q$ doğrudur.
4. Geçerli değil. $p$'nin Y, $q$'nun D ve $r$'nin Y olduğu satırda iki öncül de doğrudur, çünkü $p$ yanlıştır, ve $q \Rightarrow r$ yanlıştır.
5. Geçerli değil. Hipotezi yadsır (@pit:stmt-deny-antecedent). 3 sayısı 9'a bölünmez ama 3'e bölünür.
:::

::: solution exr:stmt-count-tables
1. Dört satırın her biri D ya da Y alır, bu yüzden $2^4 = 16$ son sütun vardır.
2. Bu listeden sonraki tablo her son sütun için bir formül verir. Sütun, D D, D Y, Y D, Y Y satırlarındaki değerleri sıralar.
3. $n$ harfli bir tablo $2^n$ satıra sahiptir ve her satır D ya da Y alır, bu yüzden $2^{2^n}$ son sütun vardır. $n = 3$ için $2^8 = 256$, $n = 5$ için $2^{32} = 4\,294\,967\,296$ vardır.

| Sütun | Formül | Sütun | Formül |
| --- | --- | --- | --- |
| D D D D | $p \vee \neg p$ | Y D D D | $\neg(p \wedge q)$ |
| D D D Y | $p \vee q$ | Y D D Y | $p \oplus q$ |
| D D Y D | $q \Rightarrow p$ | Y D Y D | $\neg q$ |
| D D Y Y | $p$ | Y D Y Y | $p \wedge \neg q$ |
| D Y D D | $p \Rightarrow q$ | Y Y D D | $\neg p$ |
| D Y D Y | $q$ | Y Y D Y | $\neg p \wedge q$ |
| D Y Y D | $p \Leftrightarrow q$ | Y Y Y D | $\neg p \wedge \neg q$ |
| D Y Y Y | $p \wedge q$ | Y Y Y Y | $p \wedge \neg p$ |
:::

::: solution exr:stmt-go-laws
1. `Equivalent("~(p & q)", "~p | ~q")` gibi her çağrı `true` döndürür. Paket testleri @prop:stmt-laws içindeki kurallar için aynısını yapar.
2. Dokuz çiftin üzerinden geçen bir döngü iki dizgiyi kurar, örneğin `"p -> (q | r)"` ve `"(p -> q) | r"`, ve `Equivalent`'ı çağırır. Üç çift geçer: birleşme yasaları olan $(\wedge, \wedge)$ ve $(\vee, \vee)$ ile $(\Rightarrow, \vee)$. Sonuncusu geçerlidir, çünkü $p \Rightarrow (q \vee r) \equiv \neg p \vee (q \vee r) \equiv (\neg p \vee q) \vee r \equiv (p \Rightarrow q) \vee r$.
:::

::: solution exr:stmt-lean-change
```lean
example (p q : Prop) (h : p ∧ q) : p := h.1

example (p q r : Prop) (hpq : p → q) (hqr : q → r) (hp : p) : r := hqr (hpq hp)

example (p q r : Prop) (hpq : p → q) (hpr : p → r) : p → q ∧ r :=
  fun hp => ⟨hpq hp, hpr hp⟩
```

Birinci satırda `h.1`, `h` çiftinin ilk parçasıdır, yani `p` ispatıdır. İkinci satırda `hpq hp`, `q` ispatıdır ve `hqr` makinesi onu `r` ispatına çevirir. Üçüncü satırda önerme bir koşullu önermedir, bu yüzden ispat bir makinedir. `p` ispatı olan `hp` verildiğinde, `q` ispatı olan `hpq hp` ile `r` ispatı olan `hpr hp` çiftini döndürür.
:::

::: hint exr:stmt-dnf
Tabloda D içeren her satır için, o satırda D olan harflerin ve Y olan harflerin değillemelerinin “ve”sini kurun. Bu terim yalnızca o satırda doğrudur. Bu terimlerin “veya”sı verilen tabloya sahiptir. Hiç D içermeyen bir tablo için $p \wedge \neg p$ kullanın. Madde 2 için $(p \wedge q) \vee (p \wedge r) \vee (q \wedge r)$ formülü, yöntemin verdiğinden daha kısadır.
:::

::: hint exr:stmt-complete-sets
Bir disjonktif normal biçimdeki her $\vee$ yerine $A \vee B \equiv \neg(\neg A \wedge \neg B)$, her $\wedge$ yerine $A \wedge B \equiv \neg(\neg A \vee \neg B)$ koyun. $\{\neg, \Rightarrow\}$ için $A \vee B \equiv \neg A \Rightarrow B$ kullanın. Madde 3 için formülleri adım adım kurun: bir harf, hepsi D olan satırda D'dir ve D olan iki parçanın $\wedge$ ve $\vee$'si D verir. Bu yüzden yalnızca $\wedge$ ve $\vee$ içeren hiçbir formül $\neg p$ tablosuna sahip olamaz. Aynı gerekçe madde 4'ü de çözer, çünkü D $\Rightarrow$ D, D'dir.
:::

::: hint exr:stmt-nand
$\neg p \equiv p \uparrow p$, $p \wedge q \equiv (p \uparrow q) \uparrow (p \uparrow q)$ ve $p \vee q \equiv (p \uparrow p) \uparrow (q \uparrow q)$. Madde 3 için tam bir $c$ bağlacı, D D satırında Y vermelidir; yoksa @exr:stmt-complete-sets içindeki gibi her formül hepsi D olan satırda D olur. Aynı şekilde Y Y satırında D vermelidir. Geriye dört tablo kalır: ikisi $\uparrow$ ve $\downarrow$, diğer ikisi ise yalnızca tek harfli formüller kuran $\neg p$ ve $\neg q$'dur.
:::

::: hint exr:stmt-knights-knaves
Her bilmecede $a$ doğru ve $a$ yanlış durumlarını deneyin ve $a \Leftrightarrow S$'yi doğru yapan $b$ değerini bulun. Cevaplar şunlardır: (1) A bir şövalye ve B bir yalancıdır; (2) A bir yalancı ve B bir şövalyedir; (3) ikisi de şövalyedir. Madde 4 için $k$, “sen bir şövalyesin” ve $\ell$, “sol yol köye gider” olsun ve “$k \Leftrightarrow \ell$ doğru mu?” diye sorun. Bir şövalye soru doğruysa evet, bir yalancı soru yanlışsa evet cevabını verir. Bu yüzden cevap ancak ve ancak $k \Leftrightarrow (k \Leftrightarrow \ell)$ doğruysa evettir ve bu formül $\ell$'ye denktir.
:::
