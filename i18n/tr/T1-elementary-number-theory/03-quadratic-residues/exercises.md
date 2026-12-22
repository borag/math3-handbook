---
title: Alıştırmalar
source: content/T1-elementary-number-theory/03-quadratic-residues/exercises.md
source_hash: "226dd602"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:qres-list {level=1}
11, 19 ve 23 modülünde karesel kalanları listeleyin ve her listenin $(p - 1)/2$ elemanı olduğunu kontrol edin. Bu asallardan hangileri için $-1$ bir kalandır?
:::

::: exercise exr:qres-euler-compute {level=1}
Euler ölçütünü kullanarak $\left(\frac{3}{17}\right)$, $\left(\frac{5}{19}\right)$, $\left(\frac{6}{23}\right)$ ve $\left(\frac{-2}{13}\right)$ değerlerini hesaplayın. Her kuvveti ardışık kare almayla hesaplayın.
:::

::: exercise exr:qres-solve-11 {level=1}
@prop:qres-root-3-mod-4 ile $x^2 \equiv 5 \pmod{11}$ denkliğini çözün. $x^2 \equiv 7 \pmod{11}$ denkliğinin çözümü olmadığını gösterin.
:::

::: exercise exr:qres-gauss-count {level=1}
Gauss lemmasını kullanarak $\left(\frac{3}{13}\right)$ ve $\left(\frac{7}{13}\right)$ değerlerini hesaplayın. Her durumda $\mu$ sayısını verin.
:::

::: exercise exr:qres-three-table {level=2}
@fig:qres-pattern içindeki resimden ya da bir tablodan, $\left(\frac{3}{p}\right) = 1$ koşulunu sağlayan $5 \leq p < 50$ asallarını bulun. $p$'nin 12 modülündeki sınıfına bağlı bir kural tahmin edin. Bölüm 4 bu kuralı ispatlar.
:::

::: exercise exr:qres-8k7 {level=2}
$p_1, \dots, p_r$, $\equiv 7 \pmod 8$ olan asallar ve $N = (p_1 \cdots p_r)^2 - 2$ olsun. $N$'nin her $q$ asal çarpanının $q \equiv \pm 1 \pmod 8$ olduğunu ve en az birinin $q \equiv 7 \pmod 8$ olduğunu gösterin. Buradan sonsuz sayıda $\equiv 7 \pmod 8$ asalı olduğu sonucunu çıkarın.
:::

::: exercise exr:qres-product {level=2}
$p$ tek sayı olan bir asal olsun. $1, \dots, p - 1$ arasındaki karesel kalanların çarpımının $\equiv (-1)^{(p+1)/2} \pmod p$ olduğunu gösterin. Kalan olmayanların çarpımı nedir? İkisini de $p = 7$ ve $p = 13$ için kontrol edin.
:::

::: exercise exr:qres-lift-7 {level=2}
$x^2 \equiv 2 \pmod 7$ denkliğini çözün ve çözümleri @sec:qres-mod-n kısmındaki gibi $x^2 \equiv 2 \pmod{49}$ ve $x^2 \equiv 2 \pmod{343}$ denkliklerine yükseltin.
:::

::: exercise exr:qres-quadratic-congruence {level=2}
$2x^2 + 3x + 4 \equiv 0 \pmod{13}$ denkliğini tam kareye tamamlayarak çözün. @prop:qres-mod-n-count ile $x^2 \equiv 49 \pmod{120}$ denkliğinin çözüm sayısını bulun.
:::

::: exercise exr:qres-three-by-gauss {level=3}
$p > 3$ bir asal olsun. $a = 3$ için Gauss lemmasındaki $\mu$ sayısının $\lfloor p/3 \rfloor - \lfloor p/6 \rfloor$ olduğunu gösterin. Buradan şu sonucu çıkarın: $\left(\frac{3}{p}\right) = 1$ ancak ve ancak $p \equiv \pm 1 \pmod{12}$ ise.
:::

::: exercise exr:qres-minus-three {level=3}
$p > 3$ bir asal olsun.

1. Şunu gösterin: $\left(\frac{-3}{p}\right) = 1$ ancak ve ancak $p$ modülünde mertebesi 3 olan bir $x$ tersinir elemanı varsa. $(2x + 1)^2 = 4(x^2 + x + 1) - 3$ eşitliğini kullanın.
2. Buradan şu sonucu çıkarın: $\left(\frac{-3}{p}\right) = 1$ ancak ve ancak $p \equiv 1 \pmod 6$ ise.
3. $N = (2 p_1 \cdots p_r)^2 + 3$ sayısıyla, sonsuz sayıda $\equiv 1 \pmod 6$ asalı olduğunu gösterin.
:::

::: exercise exr:qres-consecutive {level=3}
$p$ tek sayı olan bir asal olsun. $1 \leq a \leq p - 2$ olup $a$ ile $a + 1$'in ikisinin de kalan olduğu $a$'ların sayısının $\bigl(p - 4 - \left(\frac{-1}{p}\right)\bigr)/4$ olduğunu gösterin. $\bigl(1 + \left(\frac{a}{p}\right)\bigr)\bigl(1 + \left(\frac{a+1}{p}\right)\bigr)$ terimlerinin toplamından başlayın ve $\sum_a \left(\frac{a(a+1)}{p}\right)$ için @prop:qres-quadratic-sum önermesini kullanın.
:::

::: exercise exr:qres-five-mod-eight {level=3}
$p \equiv 5 \pmod 8$ bir asal ve $a$, $p$ modülünde bir kalan olsun. $a^{(p-1)/4} \equiv \pm 1$ olduğunu gösterin. Bu değer $+1$ ise $x = a^{(p+3)/8}$ sayısının $x^2 \equiv a$ denkliğini sağladığını gösterin. Değer $-1$ ise $\left(\frac{2}{p}\right) = -1$ olduğunu kullanarak $x = 2a (4a)^{(p-5)/8}$ sayısının bu denkliği sağladığını gösterin. $x^2 \equiv 10 \pmod{13}$ denkliğini bu yolla çözün.
:::

::: exercise exr:qres-mod-n-count {level=3}
$n > 2$ olsun. Şunu gösterin: $x^2 \equiv 1 \pmod n$ denkliğinin ancak ve ancak $n$, tek sayı olan bir $p$ asalı için 4, $p^k$ ya da $2 p^k$ ise tam olarak iki çözümü vardır. Sonucu Bölüm 2'deki ilkel kökü olan modüller listesiyle karşılaştırın.
:::

::: exercise exr:qres-gauss-two {level=4 source=gauss1801}
Gauss, 2'nin $p \equiv \pm 3 \pmod 8$ asalları modülünde kalan olmadığını ilk kez ispatladığında Gauss lemmasına sahip değildi [@gauss1801]. Şu türden bir argüman kullandı. $p$, 2'nin kalan olduğu en küçük $\equiv \pm 3 \pmod 8$ asalı olsun.

1. $0 < x < p$ koşulunu sağlayan tek sayı olan bir $x$ ve $0 < m < p$ koşulunu sağlayan bir $m$ için $x^2 - 2 = pm$ olduğunu gösterin.
2. $m \equiv \pm 3 \pmod 8$ olduğunu ve $m$'nin $q \equiv \pm 3 \pmod 8$ ve $q < p$ olan bir $q$ asal çarpanı olduğunu gösterin.
3. 2'nin $q$ modülünde kalan olduğu sonucunu çıkarın; bu, $p$'nin seçimiyle çelişir.
:::

::: exercise exr:qres-burgess {level=4 source=burgess1957}
Bu alıştırma, Vinogradov ve Burgess sınırlarının ardındaki fikri açıklar.

1. $y < n_p$ olsun. $p$'den küçük olup bütün asal çarpanları en çok $y$ olan her sayının bir kalan olduğunu gösterin.
2. $p = 366\,791$ için 41'e kadar her asal bir kalandır. $p$'den küçük olup bütün asal çarpanları en çok 41 olan sayıları sayın ve $(p - 1)/2$ kalanla karşılaştırın.
3. İki olguyu kabul edin: $\bigl| \sum_{n \leq x} \left(\frac{n}{p}\right) \bigr| < \sqrt{p} \ln p$ (Pólya-Vinogradov eşitsizliği) ve $1 \leq u \leq 2$ için $(x^{1/u}, x]$ aralığında bir asal çarpanı olan $n \leq x$ sayılarının sayısı yaklaşık $x \ln u$ kadardır. $n_p > x^{1/u}$ ve $u < \sqrt{e}$ olsun. $\sum_{n \leq x} \left(\frac{n}{p}\right)$ toplamının en az yaklaşık $(1 - 2 \ln u) x$ olduğunu gösterin. Buradan Vinogradov'un sınırını çıkarın: her $c > 1/(2\sqrt{e})$ için ve yeterince büyük $p$ için $n_p < p^{c}$.
:::

::: exercise exr:qres-least-nonresidue-compute {level=2 compute=true}
`qres` içindeki `LeastNonresidue` fonksiyonuyla $10^6$'dan küçük olan ve tek sayı olan her $p$ asalı için $n_p$ değerini hesaplayın. Hangi asalın $n_p$ değeri en büyüktür? $n_p$'nin yeni bir rekor kırdığı asalları listeleyin. Asalların ne kadarlık bir kesri için $n_p = 2$'dir ve $n_p$'nin aritmetik ortalaması nedir? En büyük değeri $\sqrt{p} + 1$ ve $2 (\ln p)^2$ ile karşılaştırın.
:::
