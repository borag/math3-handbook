---
title: "Bağlantı: dallanmış örtüler"
source: content/T2-algebraic-number-theory/04-ramification/10-ramk-link-g6.md
source_hash: "7ee60294"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım G6 Riemann Yüzeyleri'nin okurları içindir. Sonraki bölümler ona bağlı değildir. “Dallanan” sözcüğü yüzeyler teorisinden gelir ve $\sum e_if_i = [L : K]$ formülünün orada bir ikizi vardır.

## Noktalar ve asallar {#sec:ramk-link-branched link=G6}

$y^2 = x$ yüzeyinden $x$ düzlemine giden $x$ dönüşümünü düşünün. Bir $x = a \neq 0$ noktasının üzerinde iki nokta, $y = \pm\sqrt a$, vardır. $x = 0$'ın üzerinde tek bir nokta vardır ve orada dönüşüm $y \mapsto y^2$'ye benzer, dolayısıyla katlılığı $2$'dir (@def:brc-multiplicity). $0$ noktası bir dal noktasıdır (@def:brc-branch-point).

Cebirde aynı dönüşüm, $\mathbb{C}[x]$ polinom halkasının $x = y^2$ ile $\mathbb{C}[y]$'ye içerilmesidir. Düzlemin bir $a$ noktası $(x - a)$ asal idealidir. $a \neq 0$ için bu, $\mathbb{C}[y]$'de iki farklı asal idealin $(y - \sqrt a)(y + \sqrt a)$ çarpımını üretir ve $(x) = (y)^2$'dir. Demek ki dönüşümün bir noktadaki katlılığı, tam olarak @def:ramk-ef tanımındaki gibi, bir asal idealin üssüdür.

Şimdi bunun yanına $\mathbb{Z} \subseteq \mathbb{Z}[i]$'yi koyun. $p$ asalı tabanın bir noktasıdır. $5 = (2 + i)(2 - i)$'nin üstünde iki nokta vardır, $(2) = (1 + i)^2$ olduğundan $2$'nin üstünde ise $e = 2$ olan tek bir nokta vardır. Tek bir fark vardır. $3$'ün üstünde $e = 1$ olan tek bir nokta, $(3)$ asalı, vardır ve kalan sınıfı cismi, $f = 2$ ile, daha büyüktür (@fig:ramk-branched). $\mathbb{C}$ üzerinde bu olamaz, çünkü her $\mathbb{C}[y]/(y - b)$ kalan sınıfı cismi $\mathbb{C}$'dir ve $\mathbb{C}$'nin daha büyük sonlu genişlemesi yoktur.

::: figure fig:ramk-branched {fig=t2-ramk-branched width=0.95}
Solda, $x$ doğrusunun üstünde $y^2 = x$'in gerçek noktaları ve $x = -1$'in üstündeki iki $y = \pm i$ noktası, içi boş noktalar olarak. İki yaprak $0$'ın üstünde buluşur. Sağda, $\mathbb{Z}[i]$'nin $2, 3, 5, 7, 11, 13$'ün üstündeki asalları. Yapraklar $2$'nin üstünde buluşur; orada $e = 2$'dir. $3$, $7$ ve $11$'in üstündeki büyük, içi boş noktalarda da birleşirler, ama orada $e = 1$ ve $f = 2$'dir.
:::

İki teori şu yerlerde uyuşur.

| | derecesi $n$ olan $X \to Y$ dallanmış örtüsü | derecesi $n$ olan $K \subseteq L$ genişlemesi |
| --- | --- | --- |
| aşağıda | $Y$'nin noktası | $K$'nin $\mathfrak{p}$ asalı |
| yukarıda | lifin noktaları | $\mathfrak{p}$'nin üstündeki $\mathfrak{P}$ asalları |
| yerel sayı | $e_p$ katlılığı | $e(\mathfrak{P}/\mathfrak{p})$ ve $f(\mathfrak{P}/\mathfrak{p})$ |
| toplam | kompakt $X$ ve $Y$ için $\sum e_p = n$ (@thm:brc-degree) | $\sum ef = n$ (@thm:ramk-fundamental) |
| istisnalar | $Y$ kompakt ise sonlu sayıda dal noktası | sonlu sayıda dallanan asal |
| ağırlıkları | $e_p - 1$ | $\mathfrak{P}$'nin $\mathfrak{D}_{L/K}$'deki üssü |

Son satır iki formülü karşılaştırır. Riemann-Hurwitz formülü (@thm:brc-riemann-hurwitz) şudur:
$$ 2g(X) - 2 = n\,(2g(Y) - 2) + \sum_{p \in X}(e_p - 1) . $$
Sayı cisimleri için @cor:ramk-tower, logaritma alındıktan sonra, şunu söyler:
$$ \log\lvert d_L \rvert = n\log\lvert d_K \rvert + \log\operatorname{N}\mathfrak{D}_{L/K} . $$ {#eq:ramk-log-tower}
Demek ki $\log\lvert d_K \rvert$, $2g - 2$'nin rolünü, diferent ise dallanma noktalarının rolünü oynar. $\mathbb{C}$ üzerinde ağırlık her zaman $e_p - 1$'dir, çünkü kalan sınıfı cisminin karakteristiği $0$'dır. @thm:ramk-different-exponent, sayı cisimlerinin nerede farklı davrandığını gösterir: kalan sınıfı karakteristiği $e$'yi bölen asallarda.

Kürenin, derecesi $n \geq 2$ olan bağlantılı ve dallanmamış bir örtüsü yoktur. Formül gereğince bunun için $2g(X) - 2 = -2n \leq -4$ gerekirdi. Aynı biçimde $\mathbb{Q}$'nun, Bölüm 5'in ispatladığı gibi, derecesi $n \geq 2$ olan dallanmamış genişlemesi yoktur. Bu karşılaştırmada $\mathbb{Q}$ küredir.
