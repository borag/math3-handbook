---
title: "Bağlantı: spektrumu sınırlı fonksiyonlar"
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/10-jkbn-link-band-limited.md
source_hash: "78bf65fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Değerlerin bir toplamı olarak türev {#sec:jkbn-link-line link=N13}

Bu kısım N13'ü gerektirir. $n$. dereceden bir trigonometrik polinom, $|k| \le n$ olan $e^{ikt}$ dalgalarının bir toplamıdır. $\mathbb{R}$ üzerinde bunların yerini, $[-R, R]$ içindeki bütün gerçek $\xi$'lerle $e^{2\pi i x \xi}$ dalgaları alır. Derecenin anlamı en büyük frekanstır ve $n$, $2\pi R$'ye karşılık gelir. N13, böyle fonksiyonlar için bir sabitle bir [[bernstein-inequality-band|Bernstein eşitsizliği]] ispatlar (@prop:hlp-bernstein). M. Riesz formülünün doğru üzerinde de bir biçimi vardır ve bu biçim, maksimum norm için en iyi sabiti verir.

::: proposition prop:jkbn-line (Doğru üzerinde Bernstein eşitsizliği) {lean="none: Mathlib has no such inequality; the proof comes with the Lean file of the volume"}
$R > 0$ ve $\sigma = 2\pi R$ olsun, $g \in L^1([-R, R])$ ve $f(x) = \int_{-R}^R g(\xi) \, e^{2\pi i x \xi} \, d\xi$ olsun. O zaman her gerçek $x$ için
$$ f'(x) = \frac{4\sigma}{\pi^2} \sum_{k \in \mathbb{Z}} \frac{(-1)^k}{(2k+1)^2} \, f \Big( x + \frac{(2k+1)\pi}{2\sigma} \Big) , $$ {#eq:jkbn-line}
ve $\lVert f' \rVert_\infty \le 2\pi R \, \lVert f \rVert_\infty$'dur.
:::

::: proof
Periyodu $4\sigma$ olan ve $|u| \le \sigma$ için $u$'ya eşit olan üçgen dalganın Fourier serisi şudur:
$$ u = \frac{8\sigma}{\pi^2} \sum_{k=0}^\infty \frac{(-1)^k}{(2k+1)^2} \sin \frac{(2k+1) \pi u}{2\sigma} \qquad (|u| \le \sigma) . $$
Sinüsü iki üstel fonksiyonla yazar ve $k$ ile $-k-1$'li terimleri birleştiririz:
$$ iu = \frac{4\sigma}{\pi^2} \sum_{k \in \mathbb{Z}} \frac{(-1)^k}{(2k+1)^2} \, e^{iu (2k+1) \pi / (2\sigma)} \qquad (|u| \le \sigma) . $$
$u = 2\pi\xi$ koyar, $g(\xi) e^{2\pi i x \xi}$ ile çarpar ve $[-R, R]$ üzerinde integral alırız. Seri $\xi$'ye göre düzgün yakınsar, dolayısıyla terim terim integral alabiliriz. Sol taraf $f'(x)$'tir. Çarpanların mutlak değerlerinin toplamı $\frac{4\sigma}{\pi^2} \cdot 2 \cdot \frac{\pi^2}{8} = \sigma$'dır ve bu, sınırı verir.
:::

$f$, $|\xi| \le R$ olan $c_\xi e^{2\pi i x \xi}$ dalgalarının sonlu bir toplamıysa aynı ispat geçerlidir. $f(x) = \sin 2\pi R x$ için eşitlik vardır. $n$. dereceden bir trigonometrik polinom için $R = \frac{n}{2\pi}$'dir ve sınır, @thm:jkbn-bernstein teoremindeki gibi $n \lVert T \rVert$'dir. O zaman @eq:jkbn-line içindeki $\frac{(2k+1)\pi}{2n}$ noktaları, @eq:jkbn-riesz içindeki $t_k$ noktalarının $2\pi$ periyoduyla yinelenmiş hâlidir.

::: example ex:jkbn-sound (Bir ses sinyali)
Bir sinyalde $R = 4000$ Hz'in üstünde hiçbir frekans olmadığını ve değerlerinin $[-1, 1]$ içinde kaldığını varsayalım. O zaman sinyal saniyede en çok $2\pi R = 25\,133$ değişir. Saniyenin $\frac{1}{100\,000}$'inde en çok $0.252$ değişir.
:::

Yaklaşım teorisinin de doğru üzerinde bir biçimi vardır. Orada $\mathcal{T}_n$'nin yerini, spektrumu $[-R, R]$ içinde olan fonksiyonlar alır ve @lem:jkbn-blocks lemmasının blokları, N13'teki Littlewood ve Paley parçaları olur. Sonraki hiçbir şey bu kısma bağlı değildir.

::: check chk:jkbn-link
1. @eq:jkbn-line içinde $f$'nin hangi iki değerinin çarpanları en büyüktür ve bunlar ne kadardır?
2. @thm:jkbn-riesz teoremindeki $\sum w_k = n$ toplamının yerini ne alır?
:::
