---
title: "İki çekirdek, iki hız"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/01-hske-opening.md
source_hash: "6787e307"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L^2[0, 1]$ üzerinde iki integral operatörü alın:
$$ (K f)(x) = \int_0^1 \min(x, y) \, f(y) \, dy , \qquad (G f)(x) = \int_0^1 e^{-(x - y)^2} f(y) \, dy . $$ {#eq:hske-two-kernels}
İki çekirdek de sürekli ve simetriktir, değerleri de 0 ile 1 arasındadır. $K$'nin özdeğerlerini N7'den biliyoruz: bunlar $1/((n - \frac12)^2 \pi^2)$'dir (@prop:cst-min-kernel). $G$ için basit bir formül bilmiyoruz, dolayısıyla özdeğerleri bir programın bulması gerekir. Bu program aşağıdaki @alg:hske-singular algoritmasıdır.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| $\min(x, y)$ | 0.4053 | 0.0450 | 0.0162 | 0.0083 | 0.0050 | 0.0033 |
| $e^{-(x - y)^2}$ | 0.8648 | 0.1262 | 0.0086 | 0.00037 | 0.000012 | 0.0000003 |

İkinci liste neden bu kadar hızlı azalıyor?

$\min(x, y)$ fonksiyonunun $x = y$ doğrusu üzerinde bir köşesi vardır, $e^{-(x - y)^2}$'nin ise her mertebeden türevi vardır. Neden budur. @sec:hske-smooth kısmı, çekirdeğin $x$'e göre her türevinin bir $\frac1n$ çarpanı daha verdiğini gösterir. @sec:hske-analytic kısmı, $e^{-(x - y)^2}$ gibi bir çekirdek için sayıların, her $\rho$ için $\rho^{-n}$'den hızlı azaldığını gösterir.

İki operatör de pozitiftir, dolayısıyla özdeğerler aynı zamanda tekil değerlerdir. $K$ için bu, @prop:cst-min-kernel önermesinin bir parçasıdır. $G$ için $e^{-(x-y)^2} = e^{-x^2} e^{-y^2} e^{2xy}$ yazın ve son çarpanı $xy$'nin kuvvetlerine açın. O zaman şu geçerlidir:
$$ \langle f, G f \rangle = \sum_{n=0}^\infty \frac{2^n}{n!} \, \Big| \int_0^1 y^n e^{-y^2} f(y) \, dy \Big|^2 \ge 0 . $$
Genel bir çekirdek simetrik değildir ve hiç özdeğeri olmayabilir. Ama her zaman tekil değerleri vardır, dolayısıyla bu bölümün sayıları onlardır.

Tekil değerlerin hızı iki ayrı sorunun cevabını belirler.

1. *Kaç çarpım gerekir?* $k(x, y)$'nin yerine, karenin $L^2$'sinde en çok $10^{-6}$ hatayla, bir $a_1(x) b_1(y) + \dots + a_N(x) b_N(y)$ çarpımlar toplamı koymak istiyoruz. @thm:hske-schmidt en iyi hatanın $\big( \sum_{n > N} s_n^2 \big)^{1/2}$ olduğunu gösterir. $e^{-(x - y)^2}$ için $N = 5$ çarpım gerekir. $\min(x, y)$ için 1507 çarpım gerekir.
2. *Ne kadar iyi geri gidebiliriz?* $g = Gf$'yi ölçtüğümüzü ve $f$'yi bulmak istediğimizi varsayın. Altıncı özfonksiyon olan $e_6$'nın yönünde $G$ operatörü $s_6 = 2.97 \cdot 10^{-7}$ ile çarpar. Demek ki $g$'nin bu yöndeki $10^{-6}$'lık bir hatası, $f$'de $10^{-6}/s_6 = 3.4$'lük bir hata olur.

Öyleyse hızlı azalma, $G$ ile hesap yapmak için iyi, $G$'nin tersini almak için kötüdür. Bölümün ilk yarısı birinci soru hakkındadır; @sec:hske-picard ve @sec:hske-tikhonov ikinci soru hakkındadır. Son kısım, değerleri pozitif olan çekirdekleri ele alır. Bunlarda en büyük özdeğer özeldir: pozitif bir özfonksiyonu vardır ve öteki bütün özdeğerlerin modülü daha küçüktür.

::: check chk:hske-opening
1. $\min(x, y)$ çekirdeğinin $n$ numaralı özdeğeri hangi $n$ için $\frac{1}{1000}$'in altındaki ilk özdeğerdir?
2. $g = Gf$ verisinin $e_4$ yönünde $10^{-6}$ büyüklüğünde bir hatası var. Bunun $f$'de yol açtığı hata ne kadar büyüktür?
3. $[0, 1]^2$ üzerindeki $k(x, y) = xy$ çekirdeğinin sıfırdan farklı özdeğerlerinin listesi nedir?
:::
