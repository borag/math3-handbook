---
title: "Dalgalar"
source: content/N8-fourier-analysis/01-fourier-series/01-fser-examples.md
source_hash: "335ecce7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1807'de Joseph Fourier, Paris Akademisi'ne ısının akışı üzerine bir inceleme sundu. İncelemenin ana iddiası, bir aralık üzerindeki keyfî bir fonksiyonun sinüslerin ve kosinüslerin bir toplamı olduğuydu. 1822 tarihli kitabı bu iddiayı geliştirir [@fourier1822].

## Bir halkada ısı

İnce bir metal halka alın ve $u(\theta, t)$, $t$ anında $\theta$ açısındaki sıcaklık olsun. Uygun birimlerle, halka boyunca ısının akışı şu denklemi verir:
$$ \frac{\partial u}{\partial t} = \frac{\partial^2 u}{\partial \theta^2} , $$ {#eq:fser-heat}
ve $u$'nun $\theta$'ya göre periyodu $2\pi$'dir. Her $n$ tam sayısı için $e^{-n^2 t} e^{i n \theta}$ fonksiyonu bir çözümdür, dolayısıyla şu sonlu toplamların her biri de bir çözümdür:
$$ u(\theta, t) = \sum_{|n| \le N} c_n e^{-n^2 t} e^{i n \theta} . $$
$0$ anında bu toplam, $\sum c_n e^{i n \theta}$ [[trigonometric-polynomial|trigonometrik polinomudur]]. Başlangıçtaki sıcaklık böyle bir toplamsa, her dalga kendi $e^{-n^2 t}$ hızıyla azalır.

Fourier'nin sorusu, başlangıçtaki hangi sıcaklıkların sonsuz çoklukta terimle bu türden toplamlar olduğudur. Aynı soru on sekizinci yüzyılda, hareketleri $\sin(n x) \cos(n t)$ dalgalarının toplamları olan titreşen tel için de ortaya çıktı.

## Bir trigonometrik polinomun katsayıları

$n \in \mathbb{Z}$ için $e_n(\theta) = e^{i n \theta}$ yazın. $m$ ve $n$ tam sayıları için şu geçerlidir:
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i m \theta} e^{-i n \theta} \, d\theta = \begin{cases} 1 & m = n, \\ 0 & m \ne n, \end{cases} $$ {#eq:fser-orthogonality}
çünkü $m \ne n$ için $e^{i (m - n) \theta}$ fonksiyonunun, periyodu $2\pi$ olan $e^{i (m - n) \theta} / (i (m - n))$ ters türevi vardır. Demek ki $P = \sum_{|m| \le N} c_m e_m$ ise $e^{-i n \theta}$ ile çarpıp integral alırız:
$$ c_n = \frac{1}{2\pi} \int_{-\pi}^{\pi} P(\theta) e^{-i n \theta} \, d\theta . $$
Sağdaki integral yalnızca bir trigonometrik polinom için değil, integrallenebilir her $f$ fonksiyonu için anlamlıdır. $f$'nin katsayılarını tanımlar ve Fourier'nin iddiası şu olur: $f$, bu katsayılarla $\sum c_n e^{i n \theta}$ serisinin toplamıdır.

## Üç dalga

[Kare dalga]{.idx}, [üçgen dalga]{.idx} ve [testere dişi]{.idx}, $(-\pi, \pi)$ üzerinde sırasıyla $\operatorname{sign} \theta$, $|\theta|$ ve $\theta$'ya eşit olan $2\pi$ periyotlu fonksiyonlardır. Kısım 1.3 katsayılarını hesaplar ve seriler şöyle çıkar:
$$ \operatorname{sign} \theta \sim \frac{4}{\pi} \sum_{k \text{ tek}} \frac{\sin k \theta}{k} , \qquad |\theta| \sim \frac{\pi}{2} - \frac{4}{\pi} \sum_{k \text{ tek}} \frac{\cos k \theta}{k^2} , \qquad \theta \sim 2 \sum_{n = 1}^{\infty} \frac{(-1)^{n+1} \sin n \theta}{n} . $$ {#eq:fser-three-waves}
$\sim$ işareti yalnızca sağ tarafın o fonksiyonun serisi olduğunu söyler. $k$ üzerinden toplamlar, pozitif tek tam sayılar üzerinden alınır.

@fig:fser-opening içindeki resim birinci ve üçüncü serinin, Kısım 1.7'deki @fig:fser-triangle ise ikincinin kısmi toplamlarını gösterir.

::: check chk:fser-examples
1. $P(\theta) = 3 + 2 \cos \theta - \sin 2\theta$'nın $c_n$ katsayılarını bulun.
2. Testere dişinin serisinin $\theta = \pi$ noktasındaki toplamı nedir? Neden $\pi$ değildir?
3. @eq:fser-heat denklemini çözen sonlu bir toplamın $\frac{1}{2\pi} \int_{-\pi}^{\pi} u(\theta, t) \, d\theta$ ortalamasının $t$ ile değişmediğini gösterin.
:::
