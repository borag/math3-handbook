---
title: "Bir sistemi duymak"
source: content/N16-ergodic-theory/07-spectral-theory/01-kpm-opening.md
source_hash: "dfd4b499"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$s_0, s_1, s_2, \dots$, $1$ ve $-1$ sayılarından oluşan bir dizi olsun. Dizinin $n \ge 0$ uzaklığındaki korelasyonu, limit varsa, şudur:
$$ \gamma(n) = \lim_{N \to \infty} \frac1N \sum_{k=0}^{N-1} s_{k+n} s_k , $$ {#eq:kpm-correlation}
Bu, $s_{k+n} = s_k$ olan $k$ yerlerinin oranı eksi öbür yerlerin oranıdır ve $\gamma(0) = 1$'dir. Üç dizi için limitler şöyledir.

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| dönme | $1$ | $-0.5279$ | $0.0557$ | $0.4164$ | $-0.8885$ | $0.6393$ | $-0.1672$ | $-0.3050$ | $0.7771$ |
| para | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| parite | $1$ | $-\frac13$ | $-\frac13$ | $\frac13$ | $-\frac13$ | $0$ | $\frac13$ | $0$ | $-\frac13$ |

*Dönme.* $[0, \frac12)$ üzerinde $f = 1$, $[\frac12, 1)$ üzerinde $f = -1$ olsun; o zaman $s_k = f(k\alpha)$'dır. $k\alpha$ noktaları eşit dağılımlıdır (@thm:erg-weyl), dolayısıyla $\gamma(n) = \int_0^1 f(x + n\alpha) f(x) \, dx$'tir. $\delta$, $n\alpha$'nın en yakın tam sayıya uzaklığı olmak üzere, $x$ ile $x + n\alpha$ noktalarının çemberin farklı yarılarında bulunduğu $x$'lerin kümesinin ölçüsü $2\delta$'dır. Demek ki $\gamma(n) = 1 - 4\delta$'dır. $n = 8$ için bu büyüktür, çünkü $8\alpha = 4.944$ sayısı $5$'e yakındır.

*Para.* $s_{k+n}$ ile $s_k$ terimleri $n \ge 1$ için bağımsızdır ve bir Bernoulli kaydırması için @thm:bkh-birkhoff, $1$ olasılıkla $\gamma(n) = 0$ verir.

*Parite.* Bu, $1, -1, -1, 1, -1, 1, 1, -1$ ile başlayan [[thue-morse-sequence|Thue-Morse dizisidir]]. $2$ tabanında $2k$ sayısının yazılışında $k$'ninki kadar 1 vardır, $2k + 1$'inkinde ise bir tane fazla vardır. Demek ki $s_{2k} = s_k$ ve $s_{2k+1} = -s_k$'dir. @sec:kpm-morse kısmı bundan, bütün $\gamma(n)$ sayılarını kesir olarak veren bir kural bulur.

## Üç ölçü

Dönmenin $f$ fonksiyonunun Fourier serisi $\sum c_j e_j$'dir; tek sayı olan $j$ için $c_j = \frac{2}{\pi i j}$, çift sayı olan $j$ için $c_j = 0$'dır. $x \mapsto f(x + n\alpha)$ fonksiyonunun serisinin katsayıları $c_j e^{2\pi i n j\alpha}$'dır. Parseval özdeşliğinden şu çıkar:
$$ \gamma(n) = \sum_{j \text{ tek sayı}} \frac{4}{\pi^2 j^2} \, e^{2\pi i n j\alpha} = \int e^{2\pi i n x} \, d\sigma(x) , \qquad \sigma = \sum_{j \text{ tek sayı}} \frac{4}{\pi^2 j^2} \, \delta_{j\alpha} . $$ {#eq:kpm-rotation-measure}
Demek ki $\sigma$ nokta kütlelerinden oluşur. En ağırlarının kütlesi $\frac{4}{\pi^2} = 0.4053$'tür ve bunlar $\alpha$ ile $-\alpha$'dadır.

Para için ölçü Lebesgue ölçüsüdür, çünkü $n \ne 0$ için $\int e^{2\pi i n x} \, dx = 0$'dır. Parite dizisi için de bir ölçü vardır; bu ölçünün nokta kütlesi de yoğunluğu da yoktur. Akustiğin diliyle, birinci dizi bir akordur, ikincisi beyaz gürültüdür, üçüncüsü ne biridir ne öteki.

## Bölümün sorusu

Üç dizi sistemlerden gelir. $f \in L^2(\mu)$ için $\langle U^n f, f \rangle = \int f(T^n x) \overline{f(x)} \, d\mu(x)$ sayıları $f$'nin korelasyonlarıdır. Ergodik bir sistemde @thm:bkh-birkhoff onları hemen hemen her yörünge boyunca bulur. @sec:kpm-herglotz kısmı, bunların her zaman tek bir $\sigma_f$ ölçüsünün Fourier katsayıları olduğunu gösterir. $\sigma_f$ sistem hakkında ne söyler? Ayrıca, iki sistemin $U$ operatörü aynıysa bunlar aynı sistem midir? İkinci soruyla başlıyoruz.

::: check chk:kpm-opening
1. $1, -1, 1, -1, \dots$ için $\gamma(n)$'yi ve Fourier katsayıları bunlar olan bir ölçü bulun.
2. Parite dizisinin $s_8, \dots, s_{15}$ terimlerini yazın.
3. Bir dizi için $\gamma(1) = 1$'dir. Dizi sabit olmak zorunda mıdır?
:::
