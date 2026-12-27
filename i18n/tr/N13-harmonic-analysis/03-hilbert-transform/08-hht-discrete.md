---
title: "Ayrık Hilbert dönüşümü"
source: content/N13-harmonic-analysis/03-hilbert-transform/08-hht-discrete.md
source_hash: "79be99cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğrunun yerine tam sayıları koyarsak $H$'den geriye ne kalır? $\frac{1}{x - y}$ çekirdeği, köşegeni $0$ olan $\frac{1}{i - j}$ sonsuz matrisine dönüşür.

::: definition def:hht-discrete (Ayrık Hilbert dönüşümü)
$1 \le p < \infty$ olsun. $a \in \ell^p(\mathbb{Z})$'nin **ayrık Hilbert dönüşümü** (discrete Hilbert transform) şu dizidir:
$$ (H_d a)_n = \sum_{m \ne n} \frac{a_m}{n - m} \qquad (n \in \mathbb{Z}) . $$ {#eq:hht-discrete}
:::

::: lean def:hht-discrete
:::

Seri Hölder eşitsizliği gereğince mutlak yakınsar, çünkü $p' > 1$ için $\sum_{k \ge 1} k^{-p'} < \infty$'dur. Burada $\frac1\pi$ çarpanı yoktur, dolayısıyla $\ell^2$ üzerinde $\pi$ normunu bekleriz.

::: theorem thm:hht-discrete (Diziler üzerindeki norm) {lean="none: new; Mathlib has no discrete Hilbert transform"}
$H_d$, $\ell^2(\mathbb{Z})$ üzerinde normu $\pi$ olan sınırlı bir operatördür ve her $a \ne 0$ için $\lVert H_d a \rVert_2 < \pi \lVert a \rVert_2$'dir. Demek ki bütün $a, b \in \ell^2(\mathbb{Z})$ için
$$ \Big| \sum_{n} \sum_{m \ne n} \frac{a_m \overline{b_n}}{n - m} \Big| \le \pi \lVert a \rVert_2 \lVert b \rVert_2 , $$ {#eq:hht-hilbert-inequality}
burada önce iç toplam alınır. $\big( \frac{1}{i - j} \big)_{1 \le i, j \le N}$ kesitlerinin normları $\pi$'den küçüktür, $N$ ile azalmaz ve $\pi$'ye yakınsar.
:::

::: proof
$h$, $\mathbb{T}$ üzerinde, $0 < x < 1$ için $h(x) = i \pi (1 - 2x)$ olan fonksiyon olsun. O zaman $c_0(h) = 0$'dır ve $k \ne 0$ için kısmi integrasyon şunu verir:
$$ c_k(h) = i \pi \int_0^1 (1 - 2x) e^{-2 \pi i k x} \, dx = i \pi \cdot \frac{2}{2 \pi i k} = \frac1k . $$
Sonlu bir $a$ dizisi için $f = \sum_m a_m e_m$ olsun. O zaman $c_n(hf) = \sum_m a_m c_{n - m}(h) = (H_d a)_n$'dir. Demek ki Parseval formülü şunu verir:
$$ \lVert H_d a \rVert_2^2 = \int_0^1 \pi^2 (1 - 2x)^2 |f(x)|^2 \, dx . $$ {#eq:hht-discrete-symbol}
$c_n(hf) = (H_d a)_n$'nin iki tarafı da her $n$ için $a \in \ell^2$'ye göre süreklidir, dolayısıyla formül bütün $a \in \ell^2(\mathbb{Z})$ için geçerlidir. $(0, 1)$ üzerinde $|1 - 2x| < 1$ olduğundan sağ taraf $a \ne 0$ için $\pi^2 \lVert a \rVert_2^2$'den küçüktür. $f$, $(0, \delta)$ üzerinde $\delta^{-1/2}$, başka yerlerde $0$ ise $\lVert a \rVert_2 = 1$ ve $\lVert H_d a \rVert_2 \ge \pi (1 - 2 \delta)$'dır. Demek ki norm $\pi$'dir. Cauchy-Schwarz eşitsizliği @eq:hht-hilbert-inequality eşitsizliğini verir.

$N$ boyutlu kesit, $\{1, \dots, N\}$ dışında sıfır olan diziler üzerinde $H_d$ ve onu izleyen, bu dizilere izdüşümdür. Demek ki $s_N$ normuna ulaşılır, $s_N < \pi$ ve $s_N \le s_{N+1}$'dir. $\varepsilon > 0$ için, normu $1$ olan ve $| \langle H_d a, b \rangle | > \pi - \varepsilon$'u sağlayan sonlu $a$ ve $b$ dizileri vardır, çünkü sonlu diziler yoğundur. İkisini de bir $N$ için $\{1, \dots, N\}$'nin içine öteleriz. $H_d$ ötelemelerle değişmelidir, dolayısıyla $s_N > \pi - \varepsilon$'dur.
:::

::: example ex:hht-sections (Sonlu kesitler)
$N = 2$ için matris $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$'dir ve normu $1$'dir. $N = 4, 10, 40$ için normlar $1.803$, $2.484$ ve $2.939$'dur. Limit $3.1416$'dır ve @fig:hht-discrete yaklaşmanın yavaş olduğunu gösterir. @thm:bop-hilbert-inequality teoreminin $\frac{1}{i + j - 1}$, $i, j \ge 1$, matrisinin sınırı da aynıdır, $\pi$'dir. Onun elemanları pozitiftir ve sınır büyüklüklerinden çıkar. Burada işaretler gereklidir. $\frac{1}{|i - j|}$, $i \ne j$, matrisi sınırlı değildir: $a_i = N^{-1/2}$, $1 \le i \le N$, için $\sum a_i a_j / |i - j|$ formu $2 \sum_{k=1}^{N-1} \frac{N - k}{N k}$'dir ve bu, $2 \log N$ gibi $\infty$'a gider.
:::

::: figure fig:hht-discrete {fig=n13-hht-discrete width=0.75}
$N = 2, 4, 8, \dots, 256$ için $\frac{1}{i - j}$'nin kesitlerinin normları. $N$'nin ölçeği logaritmiktir. Kesikli doğru $\pi$ limitidir.
:::

## Başka uzaylardaki diziler

@thm:hht-riesz teoreminin sınırını dizilere taşımak için bir diziyi bir basamak fonksiyonuna çevirir ve iki dönüşümü karşılaştırırız.

::: corollary cor:hht-discrete-lp ($\ell^p$ üzerindeki sınırlar) {lean="none: Mathlib has no discrete Hilbert transform"}
$1 < p < \infty$ ve $a \in \ell^p(\mathbb{Z})$ olsun. O zaman $\lVert H_d a \rVert_p \le \big( \pi N_p + 2 (1 - \gamma) \big) \lVert a \rVert_p$'dir, burada $\gamma = 0.5772\ldots$ Euler sabitidir.
:::

::: proof
Yoğunluk gereğince sonlu bir $a$ dizisi alabiliriz. Her $m \in \mathbb{Z}$ için $[m, m + 1)$ üzerinde $f = a_m$ olsun, dolayısıyla $\lVert f \rVert_p = \lVert a \rVert_p$'dir. $\kappa_n = \pi \int_n^{n+1} Hf \, dx$ olsun. Hölder eşitsizliği gereğince $|\kappa_n| \le \pi \big( \int_n^{n+1} |Hf|^p \, dx \big)^{1/p}$'dir, dolayısıyla $\lVert \kappa \rVert_p \le \pi N_p \lVert a \rVert_p$'dir. Bir bloğun dönüşümünün formülü gereğince $\kappa_n = \sum_m a_m k(n - m)$'dir, burada
$$ k(n) = \int_n^{n+1} \log \Big| \frac{x}{x - 1} \Big| \, dx = \int_0^1 \int_0^1 \frac{dx \, dy}{n + x - y} \quad (n \ge 1) , \qquad k(0) = 0 , \quad k(-n) = -k(n) . $$
$n + x - y$'nin ortalaması $n$'dir ve $\frac1t$ konvekstir, dolayısıyla $n \ge 1$ için $k(n) \ge \frac1n$'dir. $G(t) = t \log t$ ve $G(0) = 0$ ile $k(n) = G(n+1) - 2 G(n) + G(n-1)$'dir. Demek ki
$$ \sum_{n=1}^N \Big( k(n) - \frac1n \Big) = G(N+1) - G(N) - \sum_{n=1}^N \frac1n \longrightarrow 1 - \gamma , $$
çünkü $G(N+1) - G(N) - \log N \to 1$'dir. Demek ki $d(0) = 0$ ve $d(-n) = -d(n)$ ile $d(n) = k(n) - \frac1n$, $\sum_n |d(n)| = 2 (1 - \gamma) = 0.8456$'yı sağlar. $H_d a = \kappa - d * a$ ve $\lVert d * a \rVert_p \le \lVert d \rVert_1 \lVert a \rVert_p$ olduğundan iddia çıkar.
:::

İkinci terim gerekli değildir. Bañuelos ve Kwaśnicki, $H_d$'nin $\ell^p(\mathbb{Z})$ üzerindeki normunun tam olarak $\pi N_p$ olduğunu ispatladı [@banueloskwasnicki2019].

::: check chk:hht-discrete
1. $a_0 = 1$ ve $n \ne 0$ için $a_n = 0$ olsun. $H_d a$'yı ve $\ell^2$'deki normunu bulun ve @eq:hht-discrete-symbol ile karşılaştırın.
2. $H_d^2 = -\pi^2 I$ midir?
3. $H_d$, $\ell^1(\mathbb{Z})$ üzerinde sınırlı mıdır?
:::
