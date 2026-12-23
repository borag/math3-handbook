---
title: "Üsleri kare olan kuvvetlerin ilk basamakları"
source: content/N16-ergodic-theory/05-invariant-measures/01-uqe-opening.md
source_hash: "332bd2c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $y > 0$ sayısının ilk basamağı, ancak ve ancak bir $k$ tam sayısı için $d \cdot 10^k \le y < (d + 1) \cdot 10^k$ ise, yani $\log_{10} y$ sayısının kesir kısmı $[\log_{10} d, \log_{10}(d + 1))$ aralığındaysa $d$'dir. $y = 2^{n^2}$ için logaritma, $\alpha = \log_{10} 2$ olmak üzere $n^2 \alpha$'dır. O hâlde soru, $n^2 \alpha \bmod 1$ noktalarının bir aralığa ne sıklıkla uğradığıdır.

Tam sayılarla kesin aritmetik, $n = 1, \dots, 1000$ için aşağıdaki sayımları verir. Son satır [[benford-law|Benford yasası]]nın (@def:erg-benford) öngörüsüdür.

| Basamak | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| sayım | $303$ | $162$ | $117$ | $107$ | $81$ | $81$ | $60$ | $43$ | $46$ |
| yasa | $301.0$ | $176.1$ | $124.9$ | $96.9$ | $79.2$ | $66.9$ | $58.0$ | $51.2$ | $45.8$ |

$2^n$ için $n\alpha$ noktaları $R_\alpha$ dönmesinin bir yörüngesidir ve soruyu @prop:erg-benford yanıtlar. $n^2 \alpha$ noktaları ise hiçbir dönmenin yörüngesi değildir. Ama $(n + 1)^2 = n^2 + 2n + 1$'dir, dolayısıyla bir sonraki kareyi $n^2$ ile $n$'den elde ederiz. Bu, $\mathbb{T}^2$ simidinin bir dönüşümünü akla getirir.

::: example ex:uqe-squares (Yörünge olarak kareler)
$\mathbb{T}^2$ üzerinde $F(x, y) = (x + \alpha, y + 2x + \alpha)$ olsun. O zaman $1$ modülünde $F^n(0, 0) = (n\alpha, n^2 \alpha)$ olur. Bu, $n = 0$ için doğrudur ve $F(n\alpha, n^2\alpha)$ noktasının koordinatları $(n + 1)\alpha$ ile $n^2 \alpha + 2n\alpha + \alpha = (n + 1)^2 \alpha$'dır. $F$ dönüşümü bir dönmenin dönmelerle bir [[skew-product|çarpık çarpım]]ıdır, dolayısıyla simit üzerindeki $m$ Lebesgue ölçüsünü korur (@prop:mps-skew).
:::

$\log_{10} d \le y < \log_{10}(d + 1)$ ise $g(x, y) = 1$, değilse $g(x, y) = 0$ olsun. İlk terim farkıyla, $d$ basamağının oranı $(0, 0)$ noktasının yörüngesi boyunca alınan $A_N g$ ortalamasıdır. $F$, $m$ için ergodikse @thm:bkh-birkhoff hemen hemen her noktada $\int g \, dm = \log_{10}(1 + \frac1d)$ limitini verir. Ama $(0, 0)$'ın bu noktalardan biri olduğunu söylemez.

İkiye katlama dönüşümünde bu boşluk gerçekten vardır. Bu dönüşüm $m$ için ergodiktir, ama $0$ noktası kendine ait bir ölçüyü, $\delta_0$ [[dirac-measure|Dirac ölçüsü]]nü izler. $F$ çarpık çarpımı farklıdır, çünkü $m$'den başka hiçbir olasılık ölçüsünü korumaz.

N10'dan şunu hatırlayın: $T$'nin tek bir değişmez integrali varsa $T$ [[uniquely-ergodic|tek türlü ergodik]]tir ve o zaman her sürekli fonksiyonun ortalamaları düzgün yakınsar (@thm:erg-unique-uniform). @sec:uqe-skew $F$'nin bu türden olduğunu, @sec:uqe-weyl de ilk basamaklar için yasayı ispatlar.

::: check chk:uqe-opening
1. $\mathbb{T}^2$ simidinin bir dönüşümünü ve yörüngesinin ikinci koordinatları $\frac{n(n+1)}{2} \alpha \bmod 1$ olan bir nokta bulun.
2. $10^{n^2}$ sayılarının hepsi $1$ ile başlar. Yukarıdaki akıl yürütme, $2$ sayısının bir özelliğine nerede gerek duyar?
3. $T$, çemberin $R_{1/2}$ dönmesi olsun. Koruduğu iki farklı olasılık ölçüsü söyleyin.
:::
