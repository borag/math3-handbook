---
title: Sonuçlar
source: content/T8-diophantine-approximation/04-lindemann-weierstrass/06-dlwt-consequences.md
source_hash: "f43af36f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teorem hangi sayılara ulaşır? Soru hep aynıdır: sayıyı, katsayıları ve üsleri cebirsel olan bir üstel toplam olarak yazabilir miyiz?

::: proposition prop:dlwt-decide (Hangi üstel toplamlar cebirseldir) {lean="none: it rests on the theorem of this chapter"}
$A$, katsayıları ve üsleri cebirsel olan bir biçimsel toplam olsun. $\operatorname{ev}(A)$ ancak ve ancak en az bir $\beta \in \overline{\mathbb{Q}}$ için $A = \beta[0]$ ise cebirseldir.
:::

::: proof
$A = \beta[0]$ ise $\operatorname{ev}(A) = \beta$ olur. Şimdi $\gamma = \operatorname{ev}(A)$ cebirsel olsun. $A - \gamma[0]$ biçimsel toplamının katsayıları ve üsleri cebirseldir ve değeri $0$'dır. @thm:dlwt-linear gereğince bu toplam sıfırdır, dolayısıyla $A = \gamma[0]$ olur.
:::

Böyle bir sayının aşkın olup olmadığına karar vermek için eşit üsleri bir araya toplayın ve geriye sıfırdan farklı bir üs kalıp kalmadığına bakın. Örneğin $e^{\sqrt2} + e^{\sqrt3}$, $e^{\sqrt2}\cos1$ ve $3 + ie^{1/7}$ aşkındır. Hesaplanacak bir şey yoktur.

## Temel fonksiyonlar

::: corollary cor:dlwt-functions (Cebirsel noktalardaki değerler) {lean="none: it rests on the theorem of this chapter"}
$\alpha$ bir cebirsel sayı olsun.

1. $\alpha \neq 0$ ise $e^\alpha$, $\sin\alpha$ ve $\cos\alpha$ aşkındır. Ayrıca $\cos\alpha \neq 0$ olur ve $\tan\alpha$ aşkındır.
2. $\alpha \neq 0$ ise $e^w = \alpha$ eşitliğini sağlayan her $w \neq 0$ karmaşık sayısı aşkındır. Dolayısıyla $\alpha \neq 0, 1$ için $\log\alpha$'nın her değeri aşkındır.
:::

::: proof
(1) $e^\alpha$, $\sin\alpha$ ve $\cos\alpha$ sayıları şu biçimsel toplamların değerleridir:
$$ [\alpha], \qquad \frac{1}{2i}\bigl([i\alpha] - [-i\alpha]\bigr), \qquad \frac12\bigl([i\alpha] + [-i\alpha]\bigr) . $$
Üsler cebirseldir ve $0$ değildir. $\alpha \neq 0$ için $i\alpha \neq -i\alpha$ olur, bu yüzden hiçbir terim sadeleşmez. Şimdi @prop:dlwt-decide önermesini kullanın. Özel olarak $\cos\alpha$ sayısı $0$ değildir, dolayısıyla $\tan\alpha$ tanımlıdır.

$\beta = \tan\alpha$ sayısının cebirsel olduğunu varsayalım. O zaman $\sin\alpha = \beta\cos\alpha$ olur. $2i$ ile çarpın ve iki tarafı üstel fonksiyonlarla yazın: $(1 - i\beta)e^{i\alpha} - (1 + i\beta)e^{-i\alpha} = 0$. $1 - i\beta$ ile $1 + i\beta$ sayılarının toplamı $2$'dir, bu yüzden katsayıların ikisi birden sıfır olamaz. Bu, @thm:dlwt-linear ile çelişir.

(2) $w \neq 0$ cebirsel ise madde 1 gereğince $e^w$ aşkındır, dolayısıyla $\alpha$ değildir. $\alpha \neq 1$ için $e^w = \alpha$ denklemi $w \neq 0$ olmasını gerektirir.
:::

$\alpha = 1$ için logaritmanın değerleri, $k \in \mathbb{Z}$ olmak üzere $2\pi ik$ sayılarıdır. Bunlardan biri $0$'dır, ötekiler aşkındır. $\alpha = -1$ için yine $i\pi$ sayısını elde ederiz. $\log2$, $\log3$ ve $\log\sqrt{10}$ sayıları aşkındır.

Bu sonuç sağdan sola da okunur. $\sin\theta$ cebirsel ve $\theta \neq 0$ ise $\theta$ aşkındır. Dolayısıyla $\arcsin\frac13$ aşkındır; kosinüsü cebirsel olan, radyan cinsinden her $\theta \neq 0$ açısı da aşkındır. Kenarları $3$, $4$, $5$ olan bir dik üçgenin açıları bu türdendir.

::: pitfall pit:dlwt-exponent (Üs cebirsel olmalıdır)
$2^{\sqrt2} = e^{\sqrt2\log2}$ sayısı, tabanı ve üssü cebirsel olan bir kuvvettir. Ama teorem $e$'nin üssünde bir cebirsel sayı ister ve $\sqrt2\log2$ yukarıdaki sonuç gereğince aşkındır. Dolayısıyla teorem $2^{\sqrt2}$ hakkında hiçbir şey söylemez. Aynı durum $e^\pi$ için de geçerlidir. Her iki sayı da Bölüm 5'teki teorem gereğince aşkındır.
:::

## Yaylar ve kirişler

Lindemann teoremi, yarıçapı cebirsel olan bir çemberin uzunluğunun aşkın olduğunu söyler. Peki çemberin bir parçası için ne söylenebilir?

::: proposition prop:dlwt-arcs (Yay ve kiriş) {lean="none: it rests on the theorem of this chapter"}
Yarıçapı cebirsel bir $r > 0$ sayısı olan bir çember üzerinde, uzunluğu $s$ olan ve $0 < s < 2\pi r$ koşulunu sağlayan bir yay alın; $h$ bu yayın kirişinin uzunluğu olsun. O zaman $s$ ile $h$ aynı anda cebirsel olamaz.
:::

::: proof
Yay, merkezdeki $s/r$ açısına karşılık gelir, dolayısıyla $h = 2r\sin\frac{s}{2r}$ olur. $s$ cebirsel ise $\frac{s}{2r}$ cebirseldir ve $0$ değildir. @cor:dlwt-functions gereğince bu sayının sinüsü aşkındır, dolayısıyla $h$ de aşkındır.
:::

Demek ki bir çemberin yarıçapı cebirselse ve üzerindeki bir yayın uç noktalarının koordinatları cebirselse, yayın uzunluğu aşkındır. Yayın belirlediği daire diliminin alanı $\frac{rs}{2}$'dir ve aynı durumda bu alan da aşkındır. Köşelerinin koordinatları cebirsel olan hiçbir daire dilimi, cetvel ve pergelle bir kareye dönüştürülemez.

## Üstel fonksiyonun grafiği

::: proposition prop:dlwt-graph (Bir cebirsel nokta) {lean="none: it rests on the theorem of this chapter"}
$(x, y) \in \mathbb{C}^2$ noktaları içinde, $y = e^x$ eşitliğini sağlayan ve her iki koordinatı da cebirsel olan biricik nokta $(0, 1)$ noktasıdır.
:::

::: proof
$(0, 1)$ noktası grafiğin üzerindedir. $x \neq 0$ cebirsel ise $y = e^x$ aşkındır.
:::

Rasyonel katsayılı bir doğru ya da bir parabol, koordinatları rasyonel olan sonsuz sayıda nokta içerir. @fig:dlwt-curve içindeki grafik böyle birçok noktanın yakınından geçer ve bunlardan yalnız biriyle karşılaşır.

::: figure fig:dlwt-curve {fig=t8-dlwt-curve width=0.7}
$y = e^x$ grafiği ve adımı $\frac18$ olan ızgaranın noktaları. Grafik, koordinatları cebirsel olan tek bir nokta içerir: $(0, 1)$ noktası. $(\frac34, \frac{17}{8})$ noktasının grafiğe düşey uzaklığı $0.008$'dir ve bu nokta grafiğin üzerinde değildir.
:::

Önerme her iki koordinat hakkındadır. Bir koordinatı cebirsel olan birçok nokta vardır: her cebirsel $x$ için onun üstünde bir nokta vardır ve her cebirsel $y \neq 0$ için $\log y$'nin her değerinde noktalar vardır.

::: example ex:dlwt-fixed-point (Kosinüsün sabit noktası)
$\cos x = x$ denkleminin tek bir gerçek çözümü vardır: $x = 0.73908\ldots$ Bu çözüm $0$ değildir. Cebirsel ise $\cos x$ aşkındır ve $x$'e eşit değildir. Dolayısıyla çözüm aşkındır. Onun için hiçbir formüle ihtiyaç duymadık. Aynı akıl yürütme, her cebirsel $x \neq 0$ üstel ifadeye göre sıfırdan farklı bir polinom bırakıyorsa, cebirsel katsayılı her $P(x, e^x) = 0$ ya da $P(x, e^{ix}) = 0$ denklemi için işe yarar.
:::

::: check chk:dlwt-consequences
1. Şu sayılardan hangileri teorem gereğince aşkındır: $e^{1/2} - e^{-1/2}$, $\ \sin^21 + \cos^21$, $\ e^{\log3}$, $\ \sin1\cos1$?
2. $\sin(\pi^2)$ sayısı yukarıdaki sonucun kapsamında mıdır?
3. Birim çember üzerindeki bir yayın kirişinin uzunluğu $1$'dir. Yayın uzunluğu $s$ kaçtır ve $s$ neden aşkındır?
:::
