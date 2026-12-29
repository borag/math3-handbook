---
title: Hipergeometrik fonksiyonlar
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/index.md
source_hash: "9302572b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\ln(1 + x)$'in, $\arcsin x$'in, $(1 - x)^{-a}$'nın ve bir sarkacın periyodunun serilerini alın. Her birinde komşu iki terimin oranı, $n$'nin rasyonel bir fonksiyonudur. İlk üç fonksiyon için kapalı biçimler biliyoruz, sarkaç için ise böyle bir biçim yoktur. Üç parametreli bir seri dördünü de içerir. Bu, bu bölümün konusu olan $F(a, b; c; z)$ hipergeometrik fonksiyonudur ve @fig:hygf-members altı durumu gösteriyor.

::: figure fig:hygf-members {fig=n23-hygf-members width=1}
$-1 < x < 1$ için altı $F(a, b; c; x)$ fonksiyonu. Solda: $(1, b; b)$, $(1, 1; 2)$ ve $(\frac12, \frac12; 1)$ parametreleri. Bu fonksiyonlar 1'de sonsuza ıraksar; birincisi bir kuvvet gibi, öteki ikisi bir logaritma gibi. Sağda: $(\frac12, \frac12; \frac32)$, $(-\frac12, b; b)$ ve $(-2, 3; 1)$ polinomu. Bunların 1'de bir limiti vardır.
:::

Genel fonksiyondan ne kazanırız? Serisi yalnızca $|z| < 1$ için yakınsar ve katsayıları elemanterdir. Onun hakkındaki geri kalan her şey ikinci bir betimleme ister. Bunlardan üçünü kullanıyoruz: $[0, 1]$ üzerinde bir integral, tekil noktaları $0$, $1$ ve $\infty$ olan bir diferansiyel denklem ve gama fonksiyonlarının düşey bir doğru boyunca bir integrali. Birincisi fonksiyonu kesimli düzlemin tamamında ve 1'deki değeriyle verir. İkincisi 0'daki davranışı, 1'deki ve sonsuzdaki davranışa bağlar. Üçüncüsü, 0'daki ve sonsuzdaki açılımların aynı integralin iki yüzü olduğunu gösterir.

Sonuçlar, kendileriyle hesap yapılabilen formüllerdir. Binom katsayılarının karelerinin toplamı bir satırdır. Bir sarkacın üst konumun yakınındaki periyodu bir logaritmadan gelir. Landen dönüşümü doğru basamakların sayısını her adımda iki katına çıkarır. Bir parametre sonsuza giderse konfluent fonksiyonları elde ederiz. Hata fonksiyonu, tam olmayan gama fonksiyonu ve Bessel fonksiyonları bunların arasındadır. Son kısım, hangi $z$ için hangi formülün kullanılacağını söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir hipergeometrik serinin parametrelerini iki terimin oranından bulmak;
- $F$'yi birim diskten $[1, \infty)$'suz düzleme devam ettirmek ve 1'deki değerini vermek;
- binom katsayılarının toplamlarını Vandermonde, Pfaff ve Saalschütz toplamlarıyla hesaplamak;
- $F$'yi başka bir argümana dönüştürmek ve $0$, $1$ ve $\infty$'daki davranışlarını birbirine bağlamak;
- bir logaritmanın ne zaman ortaya çıktığını söylemek ve katsayısını bulmak;
- $K(k)$'yi aritmetik-geometrik ortalamayla hesaplamak ve teta fonksiyonlarıyla yazmak;
- $M(a, c, z)$ ve $U(a, c, z)$'nin asimptotik açılımlarını, geçerli oldukları sektörlerle birlikte vermek;
- $F$'yi bir Mellin-Barnes integrali olarak yazmak ve bir seri elde etmek için yolu kaydırmak;
- $F(a, b; c; z)$'nin hesabı için iyi bir formül seçmek ve basamakların nerede kaybolduğunu görmek.

## Ön koşullar

N1'den düzgün yakınsaklık için Weierstrass testi (@thm:weierstrass-m-test) gerekir. N4'ten Frobenius yöntemi (@sec:frob-method) ve $J_\nu$ Bessel fonksiyonu (@def:frob-bessel) gerekir. Alıştırmalar Legendre polinomlarını (@def:frob-legendre-poly) ve Hermite polinomlarını (@eq:frob-hermite) kullanır.

N5'ten binom serisi (@prop:cps-binomial), Cauchy teoremi (@thm:cint-simply-connected), [[identity-theorem]] (@thm:cif-identity), limitler üzerine Weierstrass teoremi (@thm:cif-weierstrass) ve [[residue-theorem]] (@thm:res-residue-theorem) gerekir. Yansıma formülü ile Beta integrali (@thm:gz-reflection, @prop:gz-beta-gamma), sarkaç (@eq:ell-pendulum) ve [[arithmetic-geometric-mean]] (@def:ell-agm) da gerekir. N6'dan Fubini teoremi (@thm:fub-fubini) gerekir. Teta fonksiyonları üzerine bir açıklama, onların N8'deki dönüşüm yasasını kullanır (@thm:psum-theta).

Bu cildin Bölüm 1'inden Pochhammer sembolü (@eq:gmfn-pochhammer), yarı doğru üzerindeki holomorf integraller (@lem:gmfn-parameter), bir çarpım formülü (@thm:gmfn-rational-product) ve [[digamma-function]] gerekir. Bölüm 2'den gama fonksiyonunun büyüklüğü (@cor:eums-ratio, @cor:eums-vertical) gerekir. Bölüm 5'ten [[asymptotic-expansion]] kavramı gerekir. Hiçbir ispat Bölüm 3, 4 ya da 6'yı kullanmaz.

$x > 0$ için $\ln x$ doğal logaritmadır. Karmaşık $z \ne 0$ için $\operatorname{Log} z = \ln |z| + i \operatorname{Arg} z$, $-\pi < \operatorname{Arg} z \le \pi$ olan esas logaritmadır ve $z^s = e^{s \operatorname{Log} z}$'dir. Argüman bu aralığın dışına çıkabiliyorsa $\arg z$ yazarız ve o zaman hangi değeri aldığımızı söyleriz. *Yarıklı düzlem* $\mathbb{C} \setminus (-\infty, 0]$'dır. $K$ harfi, argümanı $k$ modülü olan tam eliptik integraldir ve $k' = \sqrt{1 - k^2}$'dir.
