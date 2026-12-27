---
title: Yardımcı polinom
source: content/T8-diophantine-approximation/08-roth/04-drot-polynomial.md
source_hash: "4396454b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Planın 1. adımındaki polinomu, monik minimal polinomu $f$ olan $n \geq 2$ dereceli gerçek cebirsel tam sayı $\alpha$ için kuruyoruz. $D = d_1 + \dots + d_m$ ve $N = (d_1 + 1)\cdots(d_m + 1)$ yazarız. $d_h + 1 \leq 2^{d_h}$ eşitsizliğinden $N \leq 2^D$ elde ederiz.

## Bir cebirsel tam sayının kuvvetleri

$\alpha$'nın her kuvveti $1, \alpha, \dots, \alpha^{n-1}$ sayılarının tam sayı katsayılı bir birleşimidir:
$$ \alpha^k = \sum_{l=0}^{n-1}a_{kl}\,\alpha^l, \qquad a_{kl} \in \mathbb{Z}, \qquad \lvert a_{kl}\rvert \leq (1 + H(f))^k . $$ {#eq:drot-powers}
$k < n$ için, $l = k$ ise $a_{kl} = 1$, değilse $0$ alın. $f = x^n + f_{n-1}x^{n-1} + \dots + f_0$ olsun. $k$ için @eq:drot-powers ile $\alpha^n = -\sum_lf_l\alpha^l$ eşitliğinden, $a_{k,-1} = 0$ olmak üzere, $a_{k+1,l} = a_{k,l-1} - f_la_{k,n-1}$ elde ederiz. Demek ki $\lvert a_{k+1,l}\rvert \leq (1 + H(f))\max_{l'}\lvert a_{kl'}\rvert$ olur ve sınır tümevarımla çıkar. $1, \alpha, \dots, \alpha^{n-1}$ sayıları $\mathbb{Q}$ üzerinde doğrusal bağımsızdır, bu yüzden rasyonel $b_l$'lerle kurulan bir $\sum_lb_l\alpha^l$ birleşimi ancak bütün $b_l$'ler $0$ ise $0$ olur.

## Önerme

::: proposition prop:drot-polynomial (Yardımcı polinom) {lean="none: for this chapter only"}
$\alpha$, monik minimal polinomu $f$ olan $n \geq 2$ dereceli bir gerçek cebirsel tam sayı olsun ve $c = 4(1 + H(f))$ olsun. $0 < \varepsilon < \frac12$ olsun, $m$ şu koşulu sağlayan bir tam sayı olsun:
$$ m > \frac{\log(2n)}{\varepsilon^2} , $$ {#eq:drot-m}
ve $d_1, \dots, d_m$ pozitif tam sayılar olsun. O zaman şu özellikleri taşıyan bir $P \in \mathbb{Z}[x_1, \dots, x_m]$, $P \neq 0$ vardır.

1. Her $h$ için $P$'nin $x_h$'ye göre derecesi en çok $d_h$'dir.
2. $H(P) \leq c^D$, burada $D = d_1 + \dots + d_m$.
3. $P$'nin $(\alpha, \dots, \alpha)$ noktasında $1/d_1, \dots, 1/d_m$ ağırlıklarına göre indeksi en az $(\frac12 - \varepsilon)m$'dir.
:::

::: proof
*Bilinmeyenler.* $B$ kutusunun $N$ noktasının her biri için bir bilinmeyen $p_I$ tam sayısı alarak $P = \sum_{I\in B}p_Ix^I$ yazın. Özellik 1 her seçim için geçerlidir.

*Denklemler.* Özellik 3, ağırlığı $(\frac12 - \varepsilon)m$'den küçük olan her $J$ için $\partial_JP(\alpha, \dots, \alpha) = 0$ olmasını ister. Kutunun dışındaki $J$ için zaten $\partial_JP = 0$'dır, bu yüzden yalnızca $J \in B$ olanlar sayılır. @lem:drot-counting gereğince bunlardan en çok $e^{-2\varepsilon^2m}N$ tane vardır. Böyle bir $J$ için, @eq:drot-divided-monomial ve @eq:drot-powers gereğince,
$$ \partial_JP(\alpha, \dots, \alpha) = \sum_{I\in B}p_I\binom IJ\alpha^{\lvert I\rvert - \lvert J\rvert} = \sum_{l=0}^{n-1}\Bigl(\sum_{I\in B}p_I\binom IJa_{\lvert I-J\rvert,l}\Bigr)\alpha^l , $$
burada $\binom IJ = \binom{i_1}{j_1}\cdots\binom{i_m}{j_m}$'dir ve bu, her koordinatta $I \geq J$ olmadıkça $0$'dır. İçteki $n$ toplam $0$ ise bu ifade $0$ olur. Demek ki özellik 3, tam sayı katsayılı $M$ doğrusal denklemden çıkar; burada @eq:drot-m gereğince $M \leq n\,e^{-2\varepsilon^2m}N < n\,e^{-2\log(2n)}N = \frac N{4n} \leq \frac N2$ olur. $J = 0$ noktasının ağırlığı $0 < (\frac12 - \varepsilon)m$'dir, bu yüzden $M \geq n \geq 1$.

*Katsayıların büyüklüğü.* $\binom IJ \leq 2^{\lvert I\rvert} \leq 2^D$ ve $\lvert I - J\rvert \leq D$ olduğundan, her katsayı mutlak değerce en çok $A = (2(1 + H(f)))^D$ tam sayısı kadardır.

*Siegel lemması.* @lem:dgsc-siegel gereğince, sıfırdan farklı öyle bir tam sayı çözümü vardır ki
$$ \max_I\lvert p_I\rvert \leq (NA)^{M/(N-M)} \leq NA \leq 2^D\,(2(1 + H(f)))^D = c^D , $$
çünkü $M \leq N - M$ ve $NA \geq 1$'dir. Bu, özellik 2'yi verir.
:::

$c$ sabiti yalnızca $\alpha$'ya, $H(f)$ aracılığıyla bağlıdır. $\varepsilon$'a, $m$'ye ya da $d_h$'lere bağlı değildir ve Kısım 8.7'nin gereksinim duyduğu da budur. $d_h$'lerin büyük olması gerekmez.

## Türevler

::: corollary cor:drot-derivatives (Türevler) {lean="none: for this chapter only"}
$P$, @prop:drot-polynomial içindeki gibi olsun ve $J$'nin ağırlığı $w$ olsun. O zaman $\partial_JP$'nin katsayıları tam sayıdır, $x_h$'ye göre derecesi en çok $d_h$'dir, $H(\partial_JP) \leq (2c)^D$ olur ve $(\alpha, \dots, \alpha)$ noktasındaki indeksi en az $(\frac12 - \varepsilon)m - w$'dir.
:::

::: proof
Kısım 8.2'de @eq:drot-divided-monomial eşitliğinden çıkan iki sonucu ve @prop:drot-index-rules içindeki kural 3'ü kullanın.
:::

## Elle küçük bir durum

::: example ex:drot-root-two (İkinin karekökü için polinom)
$\alpha = \sqrt2$ olsun; $f = x^2 - 2$, $m = 2$ ve $d = (2, 2)$ alalım. Her değişkene göre derecesi en çok $2$ olan ve $(\sqrt2, \sqrt2)$ noktasındaki indeksi en az $1 = \frac m2$ olan bir $P \in \mathbb{Z}[x, y]$ arıyoruz. Ağırlığı $1$'den küçük olan Taylor katsayıları $J = (0, 0)$, $(1, 0)$ ve $(0, 1)$'e aittir; her birinin ağırlığı $0$ ya da $\frac12$'dir. Demek ki $P$, $\partial_xP$ ve $\partial_yP$, $(\sqrt2, \sqrt2)$ noktasında sıfır olmalıdır. Bunlar katsayıları $\mathbb{Q}(\sqrt2)$'de olan $3$ koşuldur, yani $9$ bilinmeyen katsayı için $6$ rasyonel denklemdir. Bir program, denklemlerin rankının $6$ olduğunu bulur, bu yüzden çözümler $3$ boyutlu bir uzay oluşturur. Bir taban $(x - y)^2$, $(x - y)(xy - 2)$, $(xy - 2)^2$'dir. Her biri, $(\sqrt2, \sqrt2)$ noktasında sıfır olan iki çarpanın çarpımıdır. Demek ki indeksi, @prop:drot-index-rules içindeki kural 2 gereğince en az $\frac12 + \frac12 = 1$'dir. $\{-1, 0, 1\}$ içindeki bütün katsayılar üzerinde yapılan bir arama hiçbir çözüm bulmaz, bu yüzden $H(P)$'nin en küçük değeri $2$'dir ve bu değere $(x - y)^2$ ile ulaşılır.
:::

Burada $M = 6$ ve $N = 9$'dur, bu yüzden Siegel lemmasındaki $M/(N - M)$ üssü $2$'dir, en çok $1$ değildir: $m = 2$ iken $\frac m2$ indeksi çok fazla koşula mal olur. $\varepsilon = \frac1{10}$ ve ikinci dereceden bir $\alpha$ için @eq:drot-m, $m \geq 139$ olmasını ister.

::: check chk:drot-polynomial
1. $\alpha = \sqrt[3]2$ için $\alpha^4$ ve $\alpha^5$'i $1, \alpha, \alpha^2$'nin birleşimleri olarak yazın ve @eq:drot-powers içindeki sınırla karşılaştırın.
2. $\alpha = \sqrt[3]2$ için ve $\alpha = \frac{1 + \sqrt5}2$ için $c$'yi bulun.
3. $d = (2, 2)$ için $(x - y)(xy - 2)$'nin $(\sqrt2, \sqrt2)$ noktasındaki indeksinin $1$ olduğunu, daha fazla olmadığını kontrol edin.
:::
