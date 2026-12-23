---
title: "Ölçü koruyan sistemlerin spektral teorisi"
source: content/N16-ergodic-theory/07-spectral-theory/index.md
source_hash: "aba58f7a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1$ ve $-1$ sayılarından oluşan üç dizi alın. Birincisi çemberin bir dönmesini izler: $k\alpha \bmod 1$, $[0, \frac12)$ içindeyse $s_k = 1$, değilse $s_k = -1$'dir. İkincisi bir madenî paranın atışlarından gelir. Üçüncüsünde, $k$'nin $2$ tabanındaki yazılışında çift sayıda 1 varsa $s_k = 1$, yoksa $s_k = -1$'dir. @fig:kpm-opening içindeki resim $s_{k+n}s_k$ çarpımlarının ortalamalarını gösteriyor. Üç resmi tek bir teori açıklayabilir mi?

::: figure fig:kpm-opening {fig=n16-kpm-opening width=0.95}
Üç dizinin $0 \le n \le 64$ için $\gamma(n)$ korelasyonları. Solda: $\alpha = \frac12(\sqrt5 - 1)$ kadar dönme. Ortada: madenî para atışları. Sağda: $2$ tabanındaki 1'lerin sayısının paritesi.
:::

Birinci liste tekrar tekrar $1$'in yakınına döner. İkincisi $n = 1$'den itibaren $0$'dır. Üçüncüsü ne birini ne ötekini yapar. Her liste, çember üzerindeki bir ölçünün Fourier katsayılarından oluşur ve üç ölçü üç farklı türdendir. Bu bölüm, bir sistem üzerindeki her fonksiyon için bu ölçüyü bulur ve ölçülerin sistem hakkında ne bildiğini sorar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun spektral ölçüsünü korelasyonlarından bulmak;
- üniter bir operatörü, $L^2(\sigma_n)$ uzayları üzerinde $e^{2\pi i x}$ ile çarpma olarak yazmak;
- ergodikliği, zayıf karıştırmayı ve karıştırmayı spektral ölçülerden okumak;
- özfonksiyonlardan oluşan bir tabanı olan ergodik bir sistemin, kompakt bir grubun bir dönmesi olduğunu ispatlamak;
- bir sistemin, böyle bir dönme olan en büyük çarpanını bulmak;
- iki yönlü bütün Bernoulli kaydırmalarının operatörünün aynı olduğunu ispatlamak;
- Thue-Morse dizisinin ölçüsünün atomu da yoğunluğu da olmadığını ispatlamak.

## Ön koşullar

Koopman operatörüne ve çarpanlara (@prop:mps-koopman, @def:mps-factor), ortalama ergodik teoreme (@thm:bkh-von-neumann), karıştırmaya, zayıf karıştırmaya ve özfonksiyonlara (@def:wmx-mixing, @thm:wmx-forms, @thm:wmx-eigenfunctions) ihtiyacınız var. @sec:kpm-discrete kısmı kompakt grupların dönmelerini (@thm:uqe-group-rotation), @sec:kpm-morse kısmı bir yerine koymanın sistemini (@thm:uqe-substitution) kullanır. N6 ve N7'den pozitif fonksiyonellerin ölçülerine (@thm:rmk-riesz), Lebesgue ayrışımına (@thm:radn-lebesgue-decomposition), zayıf-yıldız limitlere (@prop:wtop-sequential) ve ortogonal izdüşümlere (@thm:hilb-decomposition) ihtiyacınız var.

Bu bölümde $\mathbb{T} = \mathbb{R}/\mathbb{Z}$ çemberdir, $m$ onun üzerindeki Lebesgue ölçüsüdür ve $e_n(x) = e^{2\pi i n x}$'tir. $\mathbb{T}$ üzerindeki bütün ölçüler sonlu Borel ölçüleridir. $U_T$ operatörünü $U$ ile, çember üzerindeki ölçüleri $\sigma$ ile gösteririz. Bu yüzden burada bir kaydırma $T$ ile yazılır. Aksini söylemedikçe $T$ dönüşümü tersinir olmayabilir.
