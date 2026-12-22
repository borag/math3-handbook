---
title: Alıştırmalar
source: content/F1-proofs/01-statements/exercises.md
source_hash: "d95eb174"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:stmt-which-statements {level=1}
Bu cümlelerden hangileri önermedir? Her önermenin doğruluk değerini yazın.

1. $2^{10} > 1000$.
2. 91 asal sayı mıdır?
3. 91 asal sayıdır.
4. Her $x$ gerçek sayısı için $x^2 + 1 > 0$.
5. $x^2 + 1 = 0$.
6. Eşitliğin iki yanına 5 ekleyin.
7. 2'den büyük her çift sayı iki asal sayının toplamıdır.
:::

::: exercise exr:stmt-truth-tables {level=1}
Her formülün doğruluk tablosunu yazın. Hangi formüllerin totoloji, hangilerinin çelişki olduğunu söyleyin.

1. $p \wedge \neg q$.
2. $\neg(p \vee q) \vee p$.
3. $p \Rightarrow (q \Rightarrow p)$.
4. $(p \Rightarrow q) \wedge (p \wedge \neg q)$.
5. $(p \Rightarrow q) \wedge (q \Rightarrow r)$.
:::

::: exercise exr:stmt-translate {level=1}
$x$ ve $y$ gerçek sayıları için $p$, “$x > 0$”; $q$, “$y > 0$”; $r$ de “$xy > 0$” olsun. Her cümleyi bir formül olarak yazın.

1. $x$ ve $y$ ikisi de pozitiftir.
2. $x$ ve $y$ sayılarından en az biri pozitif değildir.
3. $x$ ve $y$ pozitifse $xy$ pozitiftir.
4. $xy$ ancak $x$ pozitifse pozitiftir.
5. $xy$ pozitif olmayan bir sayı olmadıkça $x$ pozitiftir.
6. $x$ pozitiftir veya $y$ pozitiftir, ama ikisi birden pozitif değildir.
:::

::: exercise exr:stmt-to-english {level=1}
$p$, “tren geç kaldı”; $q$ da “otobüse biniyorum” olsun. Her formülü sade bir Türkçe cümle olarak yazın.

1. $\neg p \wedge q$.
2. $p \Rightarrow q$.
3. $\neg q \Rightarrow \neg p$.
4. $q \Rightarrow p$.
5. $\neg(p \vee q)$.
6. $p \Leftrightarrow q$.

Bu formüllerden hangileri aynı şeyi söyler?
:::

::: exercise exr:stmt-negate {level=1}
Her önermenin değillemesini “... olduğu doğru değildir” sözlerini kullanmadan yazın. De Morgan yasalarını ve @ex:stmt-negate-implication örneğini kullanın.

1. 12, 3'e ve 5'e bölünür.
2. $x \le 0$ veya $x \ge 1$.
3. Yağmur yağarsa maç iptal edilir.
4. Sayı asaldır ve tek sayıdır.
5. $n$ çiftse $n^2$ çifttir.
:::

::: exercise exr:stmt-converse-contrapositive {level=1}
Bir $n$ tam sayısı hakkındaki her koşullu önerme için karşıtını ve karşıt tersini yazın. Her $n$ tam sayısı için üç önermeden hangilerinin doğru olduğuna karar verin ve yanlış olan her biri için bunu gösteren bir $n$ değeri verin.

1. $n > 5$ ise $n > 3$.
2. $n$, 10'a bölünüyorsa $n$, 5'e bölünür.
3. $n^2 = 4$ ise $n = 2$.
:::

::: exercise exr:stmt-lean-read {level=1 lean=true}
İşte dört satır Lean.

```lean
theorem t1 (p q : Prop) (hp : p) (hq : q) : p ∧ q := ⟨hp, hq⟩
theorem t2 (p q r : Prop) (h : p ∧ q ∧ r) : r := h.2.2
example : 10 - 3 = 7 := rfl
example (p q : Prop) (hq : q) (hpq : p → q) : p := hpq hq
```

1. `t1` ve `t2` için hipotezleri adlandırın ve önermeyi bu kitabın simgeleriyle yazın.
2. Lean, `p ∧ q ∧ r` ifadesini `p ∧ (q ∧ r)` olarak okur. `h.2.2` ifadesinin neden `r` için bir ispat olduğunu açıklayın.
3. Lean dört satırdan birini reddeder. Hangisini ve neden? Bu satır @sec:tautologies kısmındaki hatalardan hangisini yapar?
:::

::: exercise exr:stmt-laws-proof {level=2}
Her denkliği iki kez ispatlayın: bir kez doğruluk tablosuyla, bir kez de @sec:equivalence kısmındaki yasalardan oluşan bir zincirle.

1. $p \vee (p \wedge q) \equiv p$. (Zincir için önce $p \equiv p \wedge (q \vee \neg q)$ olduğunu gösterin.)
2. $\neg(p \Rightarrow q) \vee q \equiv p \vee q$.
3. $(p \Rightarrow r) \wedge (q \Rightarrow r) \equiv (p \vee q) \Rightarrow r$.
4. $p \Leftrightarrow q \equiv \neg p \Leftrightarrow \neg q$.
:::

::: exercise exr:stmt-second-distributive {level=2}
1. İkinci dağılma yasası $p \vee (q \wedge r) \equiv (p \vee q) \wedge (p \vee r)$ için bunu ispatlayan sekiz satırlı doğruluk tablosunu yazın.
2. İkinci yasayı birinciden De Morgan yasalarıyla türetin: iki yanın değillemesini alın ve her harfi kendi değillemesiyle değiştirin.
3. $a + bc \ne (a + b)(a + c)$ olacak şekilde $a$, $b$, $c$ gerçek sayılarını bulun ve eşitlik için $a$, $b$, $c$ üzerindeki koşulu bulun.
:::

::: exercise exr:stmt-xor {level=2}
@ex:stmt-xor-table örneğindeki dışlayan veya için $p \oplus q$ yazın. Bu önerme, $p$ ve $q$ önermelerinden tek biri doğru olduğunda doğrudur.

1. $p \oplus q \equiv \neg(p \Leftrightarrow q)$ olduğunu ispatlayın.
2. $(p \oplus q) \oplus r \equiv p \oplus (q \oplus r)$ olduğunu ispatlayın. Bu formül ne zaman doğrudur?
3. $p \oplus p$ ifadesinin bir çelişki olduğunu ve $(p \oplus q) \oplus q \equiv p$ olduğunu gösterin.
4. $\wedge$ işleminin $\oplus$ üzerine dağıldığını gösterin: $p \wedge (q \oplus r) \equiv (p \wedge q) \oplus (p \wedge r)$. $\vee$ işlemi $\oplus$ üzerine dağılır mı?
:::

::: exercise exr:stmt-implication-brackets {level=2}
1. $(p \Rightarrow q) \Rightarrow r$ ile $p \Rightarrow (q \Rightarrow r)$ önermelerinin mantıksal olarak denk olmadığını gösterin. Demek ki bir ok zincirindeki parantezler önemlidir.
2. $p \Rightarrow (q \Rightarrow r) \equiv (p \wedge q) \Rightarrow r$ olduğunu ispatlayın.
3. $p \Rightarrow (q \wedge r) \equiv (p \Rightarrow q) \wedge (p \Rightarrow r)$ olduğunu ispatlayın.
4. $(p \vee q) \Rightarrow r$ önermesi $(p \Rightarrow r) \vee (q \Rightarrow r)$ önermesine denk midir?
:::

::: exercise exr:stmt-valid-or-not {level=2}
Her çıkarımın geçerli olup olmadığına karar verin. Geçerli bir çıkarım için @prop:stmt-argument-forms içindeki kullandığı bir biçimi söyleyin ya da bir tablo verin. Geçerli olmayan bir çıkarım için bunu gösteren bir tablo satırı verin.

1. $p \vee q$ ve $\neg q$, öyleyse $p$.
2. $p \Rightarrow q$, $q \Rightarrow r$ ve $\neg r$, öyleyse $\neg p$.
3. $p \Rightarrow q$ ve $\neg p \Rightarrow q$, öyleyse $q$.
4. $p \Rightarrow q$ ve $p \Rightarrow r$, öyleyse $q \Rightarrow r$.
5. Sayı 9'a bölünüyorsa 3'e bölünür. Sayı 9'a bölünmüyor. Öyleyse 3'e bölünmez.
:::

::: exercise exr:stmt-count-tables {level=2}
1. $p$ ve $q$ harflerinin bulunduğu bir doğruluk tablosunun son sütunu, D ya da Y olan dört değerden oluşan bir listedir. Kaç farklı son sütun vardır?
2. Olası her son sütun için bu tabloya sahip bir formül verin. (Bunların birçoğu bu bölümdedir.)
3. $n$ harfli bir doğruluk tablosunun kaç farklı son sütunu vardır? Sayıyı $n = 3$ ve $n = 5$ için hesaplayın.
:::

::: exercise exr:stmt-go-laws {level=2 compute=true}
@sec:not-and-or kısmındaki `truthtable` Go paketini kullanın. Bu paketin `Equivalent` fonksiyonu, `~ & | -> <->` ile yazılmış iki formülün mantıksal olarak denk olup olmadığını test eder.

1. @prop:stmt-laws ve @exr:stmt-laws-proof içindeki yasaları bununla test edin.
2. $c_1$ ve $c_2$, $\wedge$, $\vee$, $\Rightarrow$ arasından seçilen bağlaçlar olsun. Dokuz çiftin her biri için $p \mathbin{c_1} (q \mathbin{c_2} r) \equiv (p \mathbin{c_1} q) \mathbin{c_2} r$ olup olmadığını test eden bir program yazın. Testi geçen her çifti bu bölümdeki yasalarla açıklayın.
:::

::: exercise exr:stmt-lean-change {level=2 lean=true}
Her önerme için @sec:lean kısmındaki biçimde bir satır Lean yazın. `h.1`, `h.2`, açılı parantezleri ve girdi olarak bir ispat alan makineleri kullanın.

1. $p$ ve $q$ önermeleri için: $p \wedge q$ ise $p$.
2. Zincir kuralı: `hpq : p → q`, `hqr : q → r` ve `hp : p` verildiğinde `r` için bir ispat.
3. `hpq : p → q` ve `hpr : p → r` verildiğinde `p → q ∧ r` için bir ispat. (`fun hp => ...` kullanın.)
4. Yazdığınız her satırın neden doğru bir ispat olduğunu sözcüklerle açıklayın.
:::

::: exercise exr:stmt-dnf {level=3}
Bir formül terimlerin “veya” ile bağlanmasından oluşuyorsa ve her terim harflerin ve değillenmiş harflerin “ve” ile bağlanmasıysa, bu formül disjonktif normal biçimdedir. Örneğin $(p \wedge \neg q) \vee (\neg p \wedge q \wedge r)$ böyledir.

1. $p \Leftrightarrow q$ ve $p \oplus q$ ifadelerini disjonktif normal biçimde yazın.
2. Üç harfli ve ancak ve ancak harflerden en az ikisinin D olduğu satırlarda D olan tablo için disjonktif normal biçimde bir formül bulun.
3. Harf sayısı ne olursa olsun her doğruluk tablosunun disjonktif normal biçimde bir formülün tablosu olduğunu ispatlayın. Son sütununda hiç D bulunmayan bir tabloyla ne yaparsınız?
:::

::: exercise exr:stmt-complete-sets {level=3}
Her doğruluk tablosu yalnızca belirli bağlaçları kullanan bir formülün tablosuysa, bu bağlaçların kümesine tam denir.

1. @exr:stmt-dnf ve De Morgan yasalarını kullanarak $\{\neg, \wedge\}$ kümesinin tam olduğunu ve $\{\neg, \vee\}$ kümesinin tam olduğunu ispatlayın.
2. $\{\neg, \Rightarrow\}$ kümesinin tam olduğunu ispatlayın.
3. $\{\wedge, \vee\}$ kümesinin tam olmadığını ispatlayın. Yalnızca $\wedge$ ve $\vee$ içeren her formülün, bütün harflerin D olduğu satırda D olduğunu gösterin.
4. $\{\wedge, \vee, \Rightarrow\}$ kümesi tam mıdır?
:::

::: exercise exr:stmt-nand {level=3}
$\neg(p \wedge q)$ için, yani “ikisi birden değil” için $p \uparrow q$ yazın. $\neg(p \vee q)$ için, yani “ne ... ne de” için $p \downarrow q$ yazın.

1. $\neg p$, $p \wedge q$ ve $p \vee q$ ifadelerini yalnızca $\uparrow$ ile yazın.
2. @exr:stmt-complete-sets alıştırmasından $\{\uparrow\}$ kümesinin tam olduğunu çıkarın. Aynısını $\{\downarrow\}$ için ispatlayın.
3. İki harfli başka hiçbir bağlacın tek başına tam olmadığını gösterin. (Bütün harflerin D olduğu ve bütün harflerin Y olduğu satırlara bakın.)
:::

::: exercise exr:stmt-knights-knaves {level=4 source=smullyan1978}
Bir adada her insan ya her zaman doğru söyleyen bir şövalye ya da her zaman yalan söyleyen bir yalancıdır. $a$, “A bir şövalyedir” önermesi olsun. A'nın söylediği bir $S$ cümlesi, doğru olması gereken $a \Leftrightarrow S$ denkliğini verir.

1. A şöyle diyor: “İkimizden en az biri yalancıdır.” A ve B nedir?
2. A şöyle diyor: “İkimiz de yalancıyız.” A ve B nedir?
3. A şöyle diyor: “Ben yalancıyım veya B şövalyedir.” A ve B nedir?
4. Bir yol ayrımında bir adalıyla duruyorsunuz ve adalının şövalye mi yalancı mı olduğunu bilmiyorsunuz. Yollardan biri köye gidiyor. Yolu size söyleyecek, cevabı evet ya da hayır olan bir soru bulun. Sorunuzun işe yaradığını bir doğruluk tablosuyla ispatlayın.

Smullyan bu adadan bütün bir bilmece kitabı kurar [@smullyan1978, Bölüm 3].
:::

## Konuşalım

- Bir arkadaşınıza “domuzlar uçabiliyorsa $1 = 2$ olur” önermesinin neden doğru olduğunu açıklayın. @fig:stmt-promise-cases ile gösterilen sözü kullanın.
- Bir gazetede, bir yasada ya da bir reklamda “ise”, “ancak ... ise” veya “olmadıkça” gibi sözler kullanan üç cümle bulun. Her birini formül olarak yazın ve yazarın karşıtını da kastedip kastetmediğini tartışın.
- Bir arkadaşınızla “mantıksal olarak denk” ile “eşit” arasındaki farkı tartışın. $p \wedge q$ ile $q \wedge p$ aynı formül müdür?
- Açılıştaki kart bilmecesini bu bölümü okumamış bir arkadaşınızda deneyin, sonra içki içme yaşı sürümünü deneyin. Hangisi ona daha kolay gelir ve neden?
- @sec:lean kısmındaki satırları Lean web düzenleyicisine yazın, her birinde bir simgeyi değiştirin ve Lean'in verdiği iletilere bakın.
