---
title: "Asallar arasında sınırlı boşluklar"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/10-anbv-link-t9.md
source_hash: "fef37526"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, planlanan T9 (Elek Yöntemleri) cildine bakar. Sonraki hiçbir bölümde gerekmez.

## Bir düzeyden bir asal çiftine {#sec:anbv-t9-link}

$h_i$ sabit tutulan tam sayılar olmak üzere $n + h_1, \dots, n + h_k$ sayılarını alın. Bu sayılardan ikisinin asal olduğu sonsuz sayıda $n$ istiyoruz. $w(n) \ge 0$ ağırlıkları seçin ve $x < n \le 2x$ üzerinden iki toplamı karşılaştırın:
$$ S_1 = \sum_n w(n) , \qquad S_2 = \sum_n w(n) \, \# \{ i : n + h_i \text{ bir asaldır} \} . $$
$S_2 > S_1$ ise bir $n$ için $k$ sayı arasında en az iki asal vardır.

Ağırlıklar, Selberg eleğindeki gibi, karelerdir: $w(n) = \big( \sum \lambda_d \big)^2$. Burada $d \le D$, $(n + h_1) \cdots (n + h_k)$'nin bölenlerini dolaşır. Kare, $D^2$'ye kadar modüllere götürür. $S_2$'de bu sayıları modül alan sınıflardaki asalları sayarız ve hatalar $\tau(q)^k$ gibi ağırlıklarla toplanır. Demek ki araç @cor:anbv-weighted sonucudur ve $D^2 = x^{1/2 - \varepsilon}$'a izin verir. Daha büyük bir düzey daha büyük bir $D$'ye izin verir ve bu, $\frac{S_2}{S_1}$ oranını büyütür.

Goldston, Pintz ve Yıldırım'ın ağırlıklarıyla oran, düzey $\frac12$'nin üstündeyse, büyük bir $k$ için 1'i geçer. Maynard'ın ağırlıklarıyla ise, sabit tutulan her düzey için, $k$ büyürken sınırsız büyür. T9 her ikisini de ele alır.
