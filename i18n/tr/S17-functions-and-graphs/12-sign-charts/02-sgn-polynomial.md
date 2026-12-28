---
title: Polinom eşitsizlikleri
source: content/S17-functions-and-graphs/12-sign-charts/02-sgn-polynomial.md
source_hash: "59d2d7c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^3 + 2x^2 \ge 5x + 6$ eşitsizliğini çözün. Hiçbir taraf bir çarpım değil ve sağ taraf 0 değil. Bu yüzden ilk iki adım, bütün terimleri bir tarafa getirmek ve çarpanlarına ayırmaktır. Sonra Kısım 1'deki işaret tablosu işi bitirir. Bu kısımda ayrıca birden fazla kez gelen çarpanlarla ve kökü olmayan ikinci dereceden çarpanlarla da karşılaşacağız.

## Polinom eşitsizlikleri

::: definition def:sgn-poly-ineq (Polinom eşitsizliği)
$f$ bir polinom olmak üzere, şu biçimlerden birindeki bir eşitsizliğe ya da iki taraftan aynı polinomu çıkarınca bu biçimlerden birine dönüşen bir eşitsizliğe **polinom eşitsizliği** denir:
$$ f(x) > 0, \qquad f(x) \ge 0, \qquad f(x) < 0, \qquad f(x) \le 0, $$
burada çözüm kümesi, eşitsizliği doğru yapan bütün $x$ gerçek sayılarının kümesidir.
:::

Örneğin $x^2 > 4$ bir polinom eşitsizliğidir, çünkü $x^2 - 4 > 0$ biçimine dönüşür. $x^3 + 2x^2 \ge 5x + 6$ de öyledir, $x^4 + x^3 < x + 1$ de öyledir. @prop:ine-moves gereği, iki taraftan aynı sayıyı çıkarmak çözümleri değiştirmez. Bu yüzden bütün terimleri her zaman sol tarafa getirebiliriz.

Bir polinom eşitsizliğini çözmek için dört adım kullanırız.

1. Bütün terimleri sol tarafa getirin, böylece sağ taraf 0 olsun.
2. Sol tarafı tamamen çarpanlarına ayırın. Çarpan teoremi (@thm:rft-factor) ve rasyonel kök teoremi (@thm:rrt-rational-root) birinci dereceden çarpanları bulur. Bazı ikinci dereceden çarpanların kökü yoktur; bunları aşağıda ele alıyoruz.
3. Çarpanların işaret tablosunu yapın.
4. Çözüm kümesini son satırdan okuyun. $>$ ve $<$ için işareti doğru olan açık aralıkları alın. $\ge$ ve $\le$ için sıfırları ekleyin.

::: example ex:sgn-poly-cubic (Üçüncü dereceden bir eşitsizlik)
$x^3 + 2x^2 \ge 5x + 6$ eşitsizliğini çözün.

1\. adım $f(x) = x^3 + 2x^2 - 5x - 6 \ge 0$ verir. Polinom tam sayı katsayılıdır ve baş katsayısı 1'dir, bu yüzden @cor:rrt-monic gereği her rasyonel kök $-6$'yı böler. Bölenleri deneriz ve $f(-1) = -1 + 2 + 5 - 6 = 0$ buluruz. $1, 2, -5, -6$ katsayılarının $x + 1$'e Horner yöntemiyle bölünmesi $1, 1, -6, 0$ verir, yani
$$ f(x) = (x + 1)(x^2 + x - 6) = (x + 3)(x + 1)(x - 2). $$
$-3$, $-1$ ve 2 kökleri birbirinden farklıdır ve $c = 1$'dir. @cor:sgn-alternate gereği sağdan sola işaretler $+$, $-$, $+$, $-$ olur. Çözüm kümesi $[-3, -1] \cup [2, \infty)$'dur.
:::

## Tekrar eden çarpanlar

Bir çarpan birden fazla kez geldiğinde onu bir kuvvet içinde toplarız. O zaman $f$ şöyle yazılır:
$$ f(x) = c(x - r_1)^{k_1}(x - r_2)^{k_2}\cdots(x - r_m)^{k_m}, $$
burada $r_1 < r_2 < \cdots < r_m$ farklı köklerdir ve $k_i \ge 1$ doğal sayılardır. $k_i$ üssü, $r_i$ kökünün [[root-multiplicity|katlılığıdır]] (@def:pgr-multiplicity). Bölüm 10 katlılığı grafiklerle inceler. Burada yalnızca bir kuvvetin işaretine ihtiyacımız var.

::: proposition prop:sgn-power (Tek ve çift kuvvetler)
$r$ bir sayı, $k \ge 1$ bir doğal sayı olsun.

1. $k$ tek ise $(x - r)^k$, $x < r$ için negatif, $x > r$ için pozitiftir.
2. $k$ çift ise $x \ne r$ olan her $x$ için $(x - r)^k > 0$'dır.
:::

::: proof
$(x - r)^k$ kuvveti, hepsi $x - r$'ye eşit olan $k$ çarpanın çarpımıdır. $x > r$ ise hiçbir çarpan negatif değildir, bu yüzden kuvvet pozitiftir. $x < r$ ise $k$ çarpanın hepsi negatiftir ve @prop:sgn-product gereği kuvvet, $k$ tekse negatif, $k$ çiftse pozitiftir.
:::

::: theorem thm:sgn-multiplicity (Kuvvet tek sayıysa işaret değişir)
$c \ne 0$, $r_1 < r_2 < \cdots < r_m$ farklı kökler ve $k_i \ge 1$ doğal sayılar olmak üzere $f$ şöyle olsun:
$$ f(x) = c(x - r_1)^{k_1}(x - r_2)^{k_2}\cdots(x - r_m)^{k_m}, $$
o zaman $f(x)$, birbirini izleyen iki kök arasındaki her aralıkta sabit işaretlidir ve $(r_m, \infty)$ üzerinde $c$'nin işaretini taşır. $r_i$ kökünde işaret, $k_i$ tekse değişir, $k_i$ çiftse aynı kalır.
:::

::: proof
Her kuvveti eşit çarpanların çarpımı olarak yazdığımızda $f$, @thm:sgn-constant biçimini alır. Bu yüzden $f$ her aralıkta sabit işaretlidir ve $(r_m, \infty)$ üzerinde $c$'nin işaretini taşır. Şimdi $x$, $r_i$'nin solundaki aralıkta, $y$ ise $r_i$'nin sağındaki aralıkta olsun. $j \ne i$ için $r_j$ kökü $x$ ile $y$ arasında değildir, bu yüzden $x - r_j$ ile $y - r_j$ aynı işaretlidir. O zaman @prop:sgn-power gereği $(x - r_j)^{k_j}$ ve $(y - r_j)^{k_j}$ de aynı işaretlidir. $j = i$ için $x - r_i < 0 < y - r_i$ olur. @prop:sgn-power gereği $(x - r_i)^{k_i}$ ve $(y - r_i)^{k_i}$, $k_i$ tekse zıt işaretlidir, $k_i$ çiftse ikisi de pozitiftir. Böylece $f(x)$ ve $f(y)$, ancak ve ancak $k_i$ tek ise zıt işaretlidir.
:::

Bölüm 10 aynı sonucu @thm:pgr-cross-touch ile grafiklerle gösterir: grafik, katlılığı tek olan bir kökte $x$ eksenini keser, katlılığı çift olan bir kökte ise eksene kesmeden değer. @fig:sgn-multiplicity iki durumu da gösteriyor.

::: example ex:sgn-poly-repeated (Tekrar eden bir kök)
$x^3 - 3x - 2 > 0$ ve $x^3 - 3x - 2 \le 0$ eşitsizliklerini çözün.

Bölüm 9'daki @pit:rrt-repeated içinde $x^3 - 3x - 2 = (x + 1)^2(x - 2)$ bulmuştuk. 2 kökünün kuvveti 1'dir ve tektir; $-1$ kökünün kuvveti 2'dir ve çifttir. $(2, \infty)$ üzerinde işaret $+$'dır. 2'de değişir, bu yüzden $(-1, 2)$ üzerinde $-$'dir. $-1$'de değişmez, bu yüzden $(-\infty, -1)$ üzerinde de $-$'dir.

| | $(-\infty, -1)$ | $-1$ | $(-1, 2)$ | $2$ | $(2, \infty)$ |
|---|---|---|---|---|---|
| $(x + 1)^2$ | $+$ | $0$ | $+$ | $+$ | $+$ |
| $x - 2$ | $-$ | $-$ | $-$ | $0$ | $+$ |
| çarpım | $-$ | $0$ | $-$ | $0$ | $+$ |

$x^3 - 3x - 2 > 0$ eşitsizliğinin çözüm kümesi $(2, \infty)$, $x^3 - 3x - 2 \le 0$ eşitsizliğinin çözüm kümesi $(-\infty, 2]$'dir.
:::

::: figure fig:sgn-multiplicity {fig=s17-sgn-multiplicity width=0.95}
Solda: $y = (x + 1)^2(x - 2)$ grafiği. Kuvveti 2 olan $-1$ kökünde işaret değişmez ve grafik orada eksene değer. Sağda: $y = (x + 1)^3(x - 2)$ grafiği. İşaret $-1$'de değişir ve grafik orada ekseni keser.
:::

::: pitfall pit:sgn-lost-point (Gözden kaçan tek noktalık çözüm)
$(x - 1)^2(x + 2) \le 0$ eşitsizliğini çözün. İşaret $(-\infty, -2)$ üzerinde $-$, $(-2, 1)$ ve $(1, \infty)$ üzerinde $+$'dır. Sık verilen cevap $(-\infty, -2]$'dir. Ama $x = 1$ için değer 0'dır ve $0 \le 0$ doğrudur. Doğru çözüm kümesi şudur:
$$ (-\infty, -2] \cup \{1\}. $$
$\le$ ve $\ge$ için her sıfırı, işaretin değişmediği sıfırları da kontrol edin.
:::

## Kökü olmayan ikinci dereceden çarpanlar

Bazı polinomların ikinci dereceden çarpanları vardır ve bunları ayıramayız, çünkü kökleri yoktur. Bu çarpanlar işareti değiştirmez.

::: proposition prop:sgn-no-root (Kökü olmayan ikinci dereceden çarpan)
$q(x) = ax^2 + bx + d$, $a > 0$ ve $b^2 - 4ad < 0$ olsun. O zaman her $x$ için $q(x) > 0$'dır. Bu yüzden her $g$ polinomu için $g(x)q(x) > 0$ ve $g(x) > 0$ eşitsizliklerinin çözümleri aynıdır. $>$ yerine $<$, $\ge$ ya da $\le$ konduğunda da aynısı doğrudur.
:::

::: proof
S15'teki @prop:par-sign gereği her $x$ için $q(x)$, $a$'nın işaretini taşır, yani $q(x) > 0$'dır. Şimdi bir $x$ sayısı seçelim. $g(x) = 0$ ise $g(x)q(x) = 0$ olur. $g(x) \ne 0$ ise @prop:sgn-product gereği $g(x)q(x)$, $g(x)$'in işaretini taşır. Böylece $g(x)q(x)$ ve $g(x)$ her zaman aynı işaretlidir ve dört eşitsizliğin her biri, ancak ve ancak $g(x)$ için doğruysa $g(x)q(x)$ için de doğrudur.
:::

$a < 0$ ve $b^2 - 4ad < 0$ ise her $x$ için $q(x) < 0$ olur. @pit:sgn-reversed-factor içindeki gibi $q = -(-q)$ yazar ve eksi işaretini $c$ sabitine taşırız.

::: example ex:sgn-poly-quartic (Kökü olmayan bir çarpan)
$x^4 + x^3 < x + 1$ eşitsizliğini çözün.

1\. adım $x^4 + x^3 - x - 1 < 0$ verir. Terimleri gruplandırırız:
$$ x^4 + x^3 - x - 1 = x^3(x + 1) - (x + 1) = (x + 1)(x^3 - 1) = (x + 1)(x - 1)(x^2 + x + 1). $$
$x^2 + x + 1$ çarpanının diskriminantı $1 - 4 = -3 < 0$ ve baş katsayısı 1'dir. @prop:sgn-no-root gereği onu atabiliriz. Böylece eşitsizlik $(x + 1)(x - 1) < 0$ ile aynı çözümlere sahiptir ve @prop:dom-two-factors gereği çözüm kümesi $(-1, 1)$'dir. @fig:sgn-quartic grafiği gösteriyor.
:::

::: figure fig:sgn-quartic {fig=s17-sgn-quartic width=0.8}
$y = x^4 + x^3 - x - 1$ grafiği, tam olarak $(-1, 1)$ üzerinde $x$ ekseninin altındadır. $y = x^2 + x + 1$ kesikli grafiği eksenin yukarısında kalır, bu yüzden bu çarpan işareti değiştirmez.
:::

::: example ex:sgn-not-polynomial (Polinom eşitsizliği olmayan bir örnek: bir kesir)
$\frac{6}{x} > x - 1$ eşitsizliği bir polinom eşitsizliği değildir. Terimleri sol tarafa getirince $\frac{6}{x} - x + 1 > 0$ buluruz ve sol taraf bir polinom değildir. Kesirden kurtulmak için $x$ ile çarpmak isteyebiliriz. Ama sonuç $x$'in işaretine bağlıdır: $x < 0$ için eşitsizlik yön değiştirir (@prop:ine-moves). Kısım 3 bu eşitsizlik için güvenli bir yöntem verir.
:::

::: check chk:sgn-polynomial
1. $x^3 - 4x \le 0$ eşitsizliğini çözün.
2. $(x - 2)^2(x + 1)^3(x - 5) > 0$ eşitsizliğini çözün.
3. $(x^2 + 2x + 5)(x - 3) \ge 0$ eşitsizliğini çözün.
:::
