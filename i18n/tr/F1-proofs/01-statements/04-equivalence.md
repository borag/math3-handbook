---
title: Mantıksal denklik
source: content/F1-proofs/01-statements/04-equivalence.md
source_hash: "100e4de0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir gün hakkındaki iki cümleyi karşılaştırın: “Hava aynı anda hem soğuk hem yağmurlu değil” ve “Hava soğuk değil veya yağmurlu değil”. $p$ “hava soğuk”, $q$ “yağmur yağıyor” olsun. Bu cümleler $\neg(p \wedge q)$ ve $\neg p \vee \neg q$ olur. İşte doğruluk tabloları yan yana:

| $p$ | $q$ | $p \wedge q$ | $\neg(p \wedge q)$ | $\neg p$ | $\neg q$ | $\neg p \vee \neg q$ |
| --- | --- | --- | --- | --- | --- | --- |
| D | D | D | Y | Y | Y | Y |
| D | Y | Y | D | Y | D | D |
| Y | D | Y | D | D | Y | D |
| Y | Y | Y | D | D | D | D |

Dördüncü ve son sütun her satırda aynıdır. Yani $p$ ve $q$ ne söylerse söylesin ve doğruluk değerleri ne olursa olsun, iki formül aynı doğruluk değerini verir. Bunlar, tek bir önermeyi yazmanın iki yoludur.

::: definition def:logical-equivalence (Mantıksal denklik)
$A$ ve $B$ formülleri, içlerinde geçen bütün harflerin doğruluk tablosunun her satırında aynı doğruluk değerini alıyorsa bu iki formüle **mantıksal olarak denk** (logically equivalent) denir. Bu durumda $A \equiv B$ yazarız.
:::

::: lean def:logical-equivalence
:::

$\equiv$ işareti bir bağlaç değildir. $A \Leftrightarrow B$ bir formüldür, bazı satırlarda doğru, belki bazılarında yanlıştır. $A \equiv B$ ise iki formül hakkında bir iddiadır ve $A \Leftrightarrow B$ formülünün her satırda doğru olduğunu söyler. Mantıksal denklik, cebirdeki $(a + b)^2 = a^2 + 2ab + b^2$ gibi bir özdeşliğin mantıktaki karşılığıdır. Bu özdeşlik bütün $a$ ve $b$ sayıları için geçerlidir.

::: proposition prop:de-morgan-logic (De Morgan yasaları)
$p$ ve $q$ önerme olsun. O zaman
$$ \neg(p \wedge q) \equiv \neg p \vee \neg q \qquad\text{ve}\qquad \neg(p \vee q) \equiv \neg p \wedge \neg q . $$
:::

::: proof
Bu kısmın başındaki tablo birinci yasayı ispatlar. İkinci yasa için:

| $p$ | $q$ | $p \vee q$ | $\neg(p \vee q)$ | $\neg p$ | $\neg q$ | $\neg p \wedge \neg q$ |
| --- | --- | --- | --- | --- | --- | --- |
| D | D | D | Y | Y | Y | Y |
| D | Y | D | Y | Y | D | Y |
| Y | D | D | Y | D | Y | Y |
| Y | Y | Y | D | D | D | D |

Dördüncü ve son sütun her satırda aynıdır.
:::

::: lean prop:de-morgan-logic
:::

Sözle: bir “ve”nin değillemesini almak için iki parçanın da değillemesini alın ve “ve”yi “veya”ya çevirin. Bir “veya”nın değillemesini almak için iki parçanın da değillemesini alın ve “veya”yı “ve”ye çevirin. “$x \ge 1$ ve $x \le 2$” önermesinin değillemesi “$x < 1$ veya $x > 2$”dir. “Sayı çifttir veya asaldır” önermesinin değillemesi “sayı tektir ve asal değildir”dir.

## Mantığın yasaları

De Morgan yasaları, sürekli kullandığımız kısa bir denklik listesinin iki maddesidir. Her biri aynı biçimde bir tabloyla kontrol edilebilir.

::: proposition prop:stmt-laws (Mantık yasaları)
$p$, $q$ ve $r$ önerme olsun.

1. Çift değilleme: $\neg\neg p \equiv p$.
2. Değişme yasaları: $p \wedge q \equiv q \wedge p$ ve $p \vee q \equiv q \vee p$.
3. Birleşme yasaları: $(p \wedge q) \wedge r \equiv p \wedge (q \wedge r)$ ve $(p \vee q) \vee r \equiv p \vee (q \vee r)$.
4. Dağılma yasaları: $p \wedge (q \vee r) \equiv (p \wedge q) \vee (p \wedge r)$ ve $p \vee (q \wedge r) \equiv (p \vee q) \wedge (p \vee r)$.
5. Tek kuvvet yasaları: $p \wedge p \equiv p$ ve $p \vee p \equiv p$.
:::

::: proof
1. $p$ D iken $\neg p$ Y, $\neg\neg p$ D olur. $p$ Y iken $\neg p$ D, $\neg\neg p$ Y olur. İki satırda da $\neg\neg p$, $p$'nin değerini alır.
2. $\wedge$ ve $\vee$ tanımları iki parçaya aynı biçimde davranır: “ikisi de doğru” ve “en az biri doğru” sıraya bağlı değildir.
3. Birinci yasanın her iki tarafı ancak ve ancak $p$, $q$, $r$'nin üçü de doğruysa doğrudur. İkinci yasanın her iki tarafı ancak ve ancak üçü de yanlışsa yanlıştır.

Tek kuvvet yasaları (madde 5) için: $p \wedge p$, iki parça da doğru olduğunda, yani $p$ doğru olduğunda doğrudur. $p \vee p$, en az bir parça doğru olduğunda, yani $p$ doğru olduğunda doğrudur.

Dağılma yasaları (madde 4) için birinci yasanın tablosu şöyledir. Üç harf için sekiz satır vardır:

| $p$ | $q$ | $r$ | $q \vee r$ | $p \wedge (q \vee r)$ | $p \wedge q$ | $p \wedge r$ | $(p \wedge q) \vee (p \wedge r)$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | D | D | D | D | D | D | D |
| D | D | Y | D | D | D | Y | D |
| D | Y | D | D | D | Y | D | D |
| D | Y | Y | Y | Y | Y | Y | Y |
| Y | D | D | D | Y | Y | Y | Y |
| Y | D | Y | D | Y | Y | Y | Y |
| Y | Y | D | D | Y | Y | Y | Y |
| Y | Y | Y | Y | Y | Y | Y | Y |

Beşinci ve son sütun aynıdır. İkinci yasanın tablosu aynı büyüklüktedir ve @exr:stmt-second-distributive alıştırması bu tabloyu yazmanızı ister.
:::

::: lean prop:stmt-laws
:::

Dağılma yasaları, sayılardaki $a(b + c) = ab + ac$ yasasına benzer. Burada $\wedge$ çarpımın, $\vee$ toplamın yerindedir. Ama mantıkta bu yasaların ikisi de vardır, sayılarda yalnızca biri vardır: $a + bc = (a + b)(a + c)$ çoğu sayı için yanlıştır.

İki kural, bu yasaları daha büyük formüllerin içinde kullanmamızı sağlar. İkisi de geçerlidir, çünkü bir yasa harflerinin doğruluk değerleri ne olursa olsun her satırda doğrudur.

::: remark rem:stmt-substitution (Bir yasayı formülün içinde kullanmak)
1. Bir mantıksal denklikte bir harfin yerine herhangi bir formül koyabiliriz. Harfin geçtiği her yere aynı formülü koyarız. Örneğin De Morgan'ın birinci yasasında $q$ yerine $\neg r$ koymak $\neg(p \wedge \neg r) \equiv \neg p \vee \neg\neg r$ verir.
2. $A \equiv B$ ise ve $A$ daha büyük bir formülün parçasıysa, o parçanın yerine $B$ koyabiliriz. Yeni formül eskisine denktir. Örneğin $\neg\neg r \equiv r$ olduğundan $\neg p \vee \neg\neg r \equiv \neg p \vee r$ olur.
3. $A \equiv B$ ve $B \equiv C$ ise $A \equiv C$ olur. Böylece $A \equiv B \equiv C \equiv \dots$ zincirini yazıp ilk ve son formülü okuyabiliriz.
:::

## Diğer biçimlerde koşullu önermeler

Koşullu önermenin oklu olmayan iki biçimi vardır. İkisi de Bölüm 3'teki birçok ispatın kaynağıdır.

::: proposition prop:implication-as-or (Koşullu önermenin “veya” biçimi)
$p$ ve $q$ önerme olsun. O zaman $p \Rightarrow q \equiv \neg p \vee q$.
:::

::: proof
| $p$ | $q$ | $p \Rightarrow q$ | $\neg p$ | $\neg p \vee q$ |
| --- | --- | --- | --- | --- |
| D | D | D | Y | D |
| D | Y | Y | Y | Y |
| Y | D | D | D | D |
| Y | Y | D | D | D |

Üçüncü ve son sütun her satırda aynıdır.
:::

::: lean prop:implication-as-or
:::

Bu önerme, @sec:if-then kısmındaki sözün iddia ettiğini söyler: “Yağmur yağmıyor veya şemsiyemi alıyorum”. Bundan ve yasalardan bir koşullu önermenin değillemesini elde ederiz. Adımları bir zincir olarak yazarız ve her adımın gerekçesini sağa koyarız. İlk adımda @prop:implication-as-or önermesi kullanılır.

::: example ex:stmt-negate-implication (Bir koşullu önermenin değillemesi)
$$ \begin{aligned} \neg(p \Rightarrow q) &\equiv \neg(\neg p \vee q) && \text{koşullu önermenin “veya” biçimi} \\ &\equiv \neg\neg p \wedge \neg q && \text{De Morgan yasası} \\ &\equiv p \wedge \neg q && \text{çift değilleme.} \end{aligned} $$
Yani “yağmur yağarsa şemsiyemi alırım” önermesinin değillemesi “yağmur yağıyor ve şemsiyemi almıyorum”dur. Bu, @fig:stmt-promise-cases içindeki, sözü bozan tek durumdur. Bir koşullu önermenin değillemesi bir koşullu önerme değildir.
:::

Şimdi $p \Rightarrow q$ önermesinin iki parçasının yerini değiştirin ve ikisinin de değillemesini alın. Elde edilen $\neg q \Rightarrow \neg p$ önermesine $p \Rightarrow q$ koşullu önermesinin **karşıt ters**i (contrapositive) denir. “Yağmur yağarsa şemsiyemi alırım” önermesinin karşıt tersi “şemsiyemi almazsam yağmur yağmıyordur” önermesidir. Aynı şeyi başka sözlerle söyler: şemsiye evde kaldıysa yağmur yağmıyordu, çünkü şemsiyesiz yağmur olamaz.

::: proposition prop:contrapositive (Bir koşullu önerme ve karşıt tersi)
$p$ ve $q$ önerme olsun. O zaman $p \Rightarrow q \equiv \neg q \Rightarrow \neg p$.
:::

::: proof
Bunu, @fig:stmt-equivalence-chain içindeki resimde çizilen bir yasalar zinciriyle ispatlarız. Burada “koşullu önermenin ‘veya’ biçimi” adı @prop:implication-as-or önermesini gösterir:
$$ \begin{aligned} p \Rightarrow q &\equiv \neg p \vee q && \text{koşullu önermenin “veya” biçimi} \\ &\equiv q \vee \neg p && \text{değişme yasası} \\ &\equiv \neg\neg q \vee \neg p && \text{çift değilleme} \\ &\equiv \neg q \Rightarrow \neg p && \text{koşullu önermenin “veya” biçimi.} \end{aligned} $$
Son adım, @prop:implication-as-or önermesini sağdan sola kullanır. $p$ yerine $\neg q$, $q$ yerine $\neg p$ konur (@rem:stmt-substitution).
:::

::: lean prop:contrapositive
:::

::: figure fig:stmt-equivalence-chain {fig=f1-equivalence-chain width=1}
@prop:contrapositive önermesinin bir zincir olarak ispatı. Her ok bir yasadır ve her formül kendinden öncekine denktir, bu yüzden ilk formül sonuncuya denktir.
:::

Yasalar zinciriyle bir ispat tablo gerektirmez ve iki formülün neden aynı olduğunu gösterir. Bir tablo her satırı kontrol eder ve hiçbir fikir gerektirmez. İkisi de tam ispattır. Çok harfli bir formül için zincir daha kısadır: beş harfli bir tablo 32 satırdır.

::: proposition prop:stmt-iff-two-implications (İki yönlü koşullu önerme, iki koşullu önerme olarak)
$p$ ve $q$ önerme olsun. O zaman $p \Leftrightarrow q \equiv (p \Rightarrow q) \wedge (q \Rightarrow p)$.
:::

::: proof
| $p$ | $q$ | $p \Rightarrow q$ | $q \Rightarrow p$ | $(p \Rightarrow q) \wedge (q \Rightarrow p)$ | $p \Leftrightarrow q$ |
| --- | --- | --- | --- | --- | --- |
| D | D | D | D | D | D |
| D | Y | Y | D | Y | Y |
| Y | D | D | Y | Y | Y |
| Y | Y | D | D | D | D |

Son iki sütun her satırda aynıdır.
:::

::: lean prop:stmt-iff-two-implications
:::

Bölüm 3'te “$p$ ancak ve ancak $q$” önermesini böyle ispatlarız: önce $p \Rightarrow q$ ispatlanır, sonra $q \Rightarrow p$ ispatlanır.

::: pitfall pit:stmt-four-implications
$p \Rightarrow q$ koşullu önermesinin üç akrabası vardır: karşıtı $q \Rightarrow p$, karşıt tersi $\neg q \Rightarrow \neg p$ ve tersi $\neg p \Rightarrow \neg q$. Yalnızca karşıt ters, koşullu önermeye denktir. Ters, karşıtın karşıt tersidir, bu yüzden karşıta denktir. Tam sayılar için: “$n$ 4'e bölünüyorsa $n$ çifttir” doğrudur ve karşıt tersi “$n$ tekse $n$, 4'e bölünmez” de doğrudur. Karşıtı “$n$ çiftse $n$, 4'e bölünür” ve tersi “$n$, 4'e bölünmüyorsa $n$ tektir” $n = 6$ için yanlıştır.
:::

::: pitfall pit:stmt-negate-and-carelessly
“$p$ ve $q$” önermesinin değillemesi “$p$ değil ve $q$ değil” değildir. “Sayı çift ve 10'dan büyüktür” önermesinin değillemesi “sayı tektir veya en çok 10'dur”. 4 sayısı ilk önermeyi yanlış yapar ama tek değildir.
:::

::: check chk:stmt-equivalence
1. $x$ ve $y$ gerçek sayıları için “$x > 0$ ve $y > 0$” önermesinin değillemesini “değil” sözcüğünü kullanmadan yazın.
2. “Bir doğal sayı 5 ile bitiyorsa 5'e bölünür” önermesinin karşıt tersini ve karşıtını yazın. İkisinden hangisi doğrudur?
3. $\neg(p \vee \neg q) \equiv \neg p \wedge q$ olduğunu bir yasalar zinciriyle ispatlayın.
4. $p \Rightarrow q$, $\neg p \Rightarrow \neg q$ ile denk midir? Karar veren bir doğruluk tablosu satırı verin.
:::
