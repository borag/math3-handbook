---
title: İki doğruyu kesen bir doğru
source: content/S12-geometry-and-transformations/01-angles-and-parallels/03-apl-transversal.md
source_hash: "db8064be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:apl-opening içindeki Uzun Cadde iki sokağı keser. Her kesişimde dört açı oluşturur, toplamda sekiz açı olur. Açıların ölçülerini bulmadan önce bu açı çiftlerine ad veririz. Adlar yalnızca açıların yerlerini gösterir.

## Kesen ve sekiz açısı

::: definition def:apl-transversal (Kesen)
İki doğrunun her ikisini de birbirinden farklı iki noktada kesen doğruya bu iki doğrunun **kesen**i denir.
:::

@fig:apl-eight içinde $t$ keseni, $l$ doğrusunu $A$ noktasında, $m$ doğrusunu $B$ noktasında keser. $A$ noktasındaki dört açıyı sağ üstten başlayıp saat yönünün tersine $1$, $2$, $3$ ve $4$ diye numaralandırırız. $B$ noktasındaki dört açıyı da aynı biçimde $5$, $6$, $7$ ve $8$ diye numaralandırırız. $3$, $4$, $5$ ve $6$ numaralı açılar $l$ ve $m$ doğrularının arasında yer alır.

::: figure fig:apl-eight {fig=s12-apl-eight width=0.75}
$t$ keseni $l$ doğrusunu $A$ noktasında, $m$ doğrusunu $B$ noktasında keser ve sekiz açı oluşturur. $l$ ve $m$ doğruları paralel değildir: açıların adları için doğruların paralel olması gerekmez.
:::

## Açı çiftleri için üç ad

Aşağıdaki her ad, biri $A$ noktasında, biri $B$ noktasında olan bir açı çifti içindir.

::: definition def:apl-corresponding (Yöndeş açılar)
Bir kesenin iki kesişme noktasındaki iki açı, kesişme noktalarında aynı konumdaysa **yöndeş açılar**dır. Bu açılar kesenin aynı yanındadır ve kendi doğrularının da aynı yanındadır.
:::

::: definition def:apl-alternate (İç ters açılar)
Bir kesenin iki kesişme noktasındaki iki açı, ikisi de iki doğrunun arasındaysa ve kesenin farklı yanlarındaysa **iç ters açılar**dır.
:::

::: definition def:apl-co-interior (Karşı durumlu açılar)
Bir kesenin iki kesişme noktasındaki iki açı, ikisi de iki doğrunun arasındaysa ve kesenin aynı yanındaysa **karşı durumlu açılar**dır.
:::

@fig:apl-eight içindeki çiftler şunlardır:

- yöndeş açılar: $1$ ile $5$, $2$ ile $6$, $3$ ile $7$, $4$ ile $8$;
- iç ters açılar: $3$ ile $5$, $4$ ile $6$;
- karşı durumlu açılar: $3$ ile $6$, $4$ ile $5$.

$1$ ile $7$ ve $2$ ile $8$ numaralı açılara dış ters açılar denir. Bazı kitaplar karşı durumlu açılara “iç karşı durumlu açılar” der.

## F, Z ve C biçimleri

@fig:apl-shapes içinde kesen ile doğrular boyunca uzanan iki kol bir harf oluşturur ve işaretli iki açı bu harfin içinde yer alır.

- Yöndeş açılar bir F içinde yer alır. İki kol aynı yöne gider ve açıların ikisi de kollarının üstündedir.
- İç ters açılar bir Z içinde yer alır. İki kol farklı yönlere gider ve açılar Z'nin iki köşesindedir.
- Karşı durumlu açılar bir C içinde yer alır. İki kol aynı yöne gider ve açılar C'nin içindedir.

::: figure fig:apl-shapes {fig=s12-apl-shapes width=0.95}
(a) Bir F içindeki yöndeş açılar. (b) Bir Z içindeki iç ters açılar. (c) Bir C içindeki karşı durumlu açılar. Harfler döndürülebilir ya da ters çevrilebilir: bir Z, S gibi görünebilir ve bir F baş aşağı durabilir.
:::

Bir harf, çifti bulmaya yardım eder ama karar veren tanımdır. Emin olmadığınızda iki soru sorun. İki açı da doğruların arasında mı? Kesenin aynı yanındalar mı?

## Adlar açıları eşit yapmaz

@fig:apl-not-parallel, iki doğruyu kesen bir kesen için iki durum gösterir. (a) durumunda doğrular paraleldir ve iki yöndeş açının ikisi de $60^\circ$'dir. (b) durumunda alt doğru biraz döndürülmüştür. Doğrular artık paralel değildir ve yöndeş açılar $60^\circ$ ile $48^\circ$'dir. Bunlar yine yöndeş açılardır ama eşit değildir.

::: figure fig:apl-not-parallel {fig=s12-apl-not-parallel width=0.85}
(a) Paralel doğrularda yöndeş açılar eşittir. (b) Paralel olmayan doğrularda yöndeş açılar farklıdır.
:::

::: pitfall pit:apl-names-not-equal (Eşit açılar paralel doğrular ister)
Bir öğrenci şekilde bir Z görür ve iki açının eşit olduğunu yazar. Z, açılara iç ters açılar adını verir ama eşit olmalarını sağlamaz. İç ters açılar yalnızca paralel doğrularda eşittir (@sec:apl-parallel-angles). Eşit açıları kullanmadan önce paralel doğruları gösteren ok uçlarını ya da sorudaki “paralel” sözcüğünü bulun.
:::

::: check chk:apl-transversal
1. @fig:apl-eight içinde $6$ numaralı açının yöndeşi hangi açıdır? $4$ numaralı açının iç tersi hangi açıdır?
2. Çiftin adını söyleyin: $3$ ile $6$ numaralı açılar; $5$ ile $1$ numaralı açılar; $5$ ile $7$ numaralı açılar.
3. Canan şöyle diyor: “@fig:apl-eight içindeki $3$ ve $5$ numaralı açılar iç ters açılardır, bu yüzden eşittir.” Canan'ın dediği doğru mu?
:::
