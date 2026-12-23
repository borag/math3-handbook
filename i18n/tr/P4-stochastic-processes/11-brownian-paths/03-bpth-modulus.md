---
title: "Lévy'nin süreklilik modülü"
source: content/P4-stochastic-processes/11-brownian-paths/03-bpth-modulus.md
source_hash: "e994e633"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şunu koyun:
$$ g(h) = \sqrt{2 h \log(1/h)} , \qquad 0 < h < 1 . $$ {#eq:bpth-g}
$(0, 1/e)$ üzerinde $g$ fonksiyonu artar, çünkü $h \log(1/h)$'nin türevi $\log(1/h) - 1$'dir. Gauss kuyruğuna iki yandan da ihtiyacımız vardır.

::: lemma lem:bpth-tails (İki yandan Gauss kuyrukları)
$Z \sim N(0, 1)$ olsun ve yoğunluğu $\varphi$ olsun. $x > 0$ için
$$ \frac{x}{1 + x^2} \, \varphi(x) \le \mathbb{P}(Z \ge x) \le \frac{\varphi(x)}{x} . $$
Özel olarak $x \ge 1$ için $\mathbb{P}(Z \ge x) \ge \varphi(x) / (2x)$ ve $2 \, \mathbb{P}(Z \ge x) \le e^{-x^2/2}$'dir.
:::

::: proof
Üst sınır @prop:brown-gaussian-tail önermesidir. $\varphi(u)/u$'nun türevi $-\varphi(u) (1 + u^{-2})$'dir, dolayısıyla
$$ \frac{\varphi(x)}{x} = \int_x^\infty \varphi(u) \Big(1 + \frac{1}{u^2}\Big) \, du \le \Big(1 + \frac{1}{x^2}\Big) \, \mathbb{P}(Z \ge x) , $$
ve bu, alt sınırdır. $x \ge 1$ için $1 + x^2 \le 2x^2$ ve $2 / \sqrt{2\pi} < 1$ kullanın.
:::

::: lean lem:bpth-tails
:::

@sec:bpth-opening içindeki birinci sorunun cevabı **Lévy'nin süreklilik modülü teoremi**dir (Lévy's modulus of continuity theorem).

::: theorem thm:bpth-levy-modulus (Lévy'nin süreklilik modülü) {lean="none: Lévy's modulus needs a long dyadic argument on top of the Gaussian tail bounds, which is not in Lean yet"}
$B$ bir Brown hareketi olsun. Hemen hemen kesin olarak
$$ \lim_{h \downarrow 0} \; \sup_{0 \le t \le 1 - h} \frac{\lvert B_{t+h} - B_t \rvert}{g(h)} = 1 \qquad \text{ve} \qquad \lim_{h \downarrow 0} \; \sup_{\substack{0 \le s < t \le 1 \\ t - s \le h}} \frac{\lvert B_t - B_s \rvert}{g(h)} = 1 . $$
:::

::: proof
$\omega(h)$, $s, t \in [0, 1]$ ve $\lvert t - s \rvert \le h$ üzerinden en büyük $\lvert B_t - B_s \rvert$ olsun, $M(h)$ ise $\lvert t - s \rvert = h$ olanların en büyüğü olsun. Dolayısıyla $M(h) \le \omega(h)$'dir. $0 < \varepsilon < 1$ olsun. Hemen hemen kesin olarak, bütün küçük $h$'ler için $\omega(h) \le (1 + 2\varepsilon) g(h)$ ve $M(h) \ge (1 - 2\varepsilon) g(h)$ olduğunu gösteriyoruz. İki limit bundan, $\varepsilon = \frac1k$, $k = 2, 3, \ldots$ için, tek bir sıfır olasılıklı olayın dışında çıkar.

*Adım 1: ızgara anları.* $(1 - \delta)(1 + \varepsilon)^2 > 1 + \delta$ olan bir $\delta \in (0, \frac12)$ seçin. $n \ge 2$ için $K_n$, $k = j - i \le 2^{n\delta}$ olan $0 \le i < j \le 2^n$ ikililerinin kümesi olsun. En çok $2^n \cdot 2^{n\delta}$ ikili vardır. Tek bir ikili için @lem:bpth-tails şunu verir:
$$ \begin{aligned} \mathbb{P}\Big( \lvert B_{j 2^{-n}} - B_{i 2^{-n}} \rvert > (1 + \varepsilon) \, g(k 2^{-n}) \Big) &= 2 \, \mathbb{P}\Big( Z > (1 + \varepsilon) \sqrt{2 \log(2^n / k)} \Big) \\ &\le \Big(\frac{k}{2^n}\Big)^{(1 + \varepsilon)^2} \le 2^{-n (1 - \delta)(1 + \varepsilon)^2} . \end{aligned} $$
Lemma uygulanır, çünkü $2 \log(2^n/k) \ge 2 n (1 - \delta) \log 2 \ge n \log 2 \ge 1$'dir. Bu sınırların $K_n$ üzerinden toplamı en çok $2^{n (1 + \delta) - n (1 - \delta)(1 + \varepsilon)^2}$'dir ve bunun $n$ üzerinden toplamı sonludur. @thm:borel-cantelli-first gereğince hemen hemen kesin olarak öyle bir $N$ vardır ki
$$ \lvert B_{j 2^{-n}} - B_{i 2^{-n}} \rvert \le (1 + \varepsilon) \, g\big((j - i) 2^{-n}\big) \qquad \text{şunların her biri için: } n \ge N \text{ ve } (i, j) \in K_n . $$ {#eq:bpth-grid-pairs}
$j = i + 1$ durumu, $l \ge N$ düzeyinin her adımını $2 g(2^{-l})$ ile sınırlar.

*Adım 2: bütün anlar.* @eq:bpth-grid-pairs koşulunu sağlayan bir yolu sabitleyin. $0 \le s < t \le 1$ olsun, $h = t - s$ küçük olsun ve şunu sağlayan bir $n$ seçin:
$$ 2^{-(n+1)(1 - \delta)} \le h < 2^{-n (1 - \delta)} . $$
$i 2^{-n}$, $s$'de ya da $s$'den sonra en küçük ızgara anı, $j 2^{-n}$ ise $t$'de ya da $t$'den önce en büyük ızgara anı olsun. $h$ küçükse $n \ge N$ ve $h 2^n \ge 2^{n\delta - 1} \ge 2$'dir, dolayısıyla $i < j$ ve $j - i \le h 2^n < 2^{n\delta}$'dır. Demek ki $(i, j) \in K_n$'dir. $g$, $0$ yakınında arttığından, iki ızgara anı arasındaki artım en çok $(1 + \varepsilon) g(h)$'dir.

$l \ge n$ için $s_l$, $2^{-l}$'nin $s_l \ge s$ olan en küçük katı olsun. O zaman $s_n = i 2^{-n}$ ve $s_l \downarrow s$'dir ve $s_l - s_{l+1}$, $0$ ya da $2^{-(l+1)}$'dir. Yolun sürekliliği gereğince
$$ \lvert B_{s_n} - B_s \rvert \le \sum_{l > n} 2 g(2^{-l}) \le 14 \, g(2^{-n}) . $$
Son adım için, $l \ge 2$ olduğunda $g(2^{-l-1}) / g(2^{-l}) = \sqrt{(l+1)/(2l)} \le \sqrt{3/4}$ olduğuna, dolayısıyla $g(2^{-l})$'nin $l > n$ üzerinden toplamının en çok $7 g(2^{-n})$ olduğuna dikkat edin. Aynı sınır $t$ ucunda da geçerlidir. Dolayısıyla
$$ \lvert B_t - B_s \rvert \le (1 + \varepsilon) \, g(h) + 28 \, g(2^{-n}) . $$
Şimdi $g(2^{-n})^2 = 2 n 2^{-n} \log 2$'dir ve $h \ge \frac12 2^{-n(1 - \delta)}$ olduğundan $g(h)^2 = 2h \log(1/h) \ge 2^{-n(1 - \delta)} \, n (1 - \delta) \log 2$'dir. Dolayısıyla $g(2^{-n})^2 / g(h)^2 \le 2 \cdot 2^{-n\delta} / (1 - \delta)$'dır ve bu, $h \downarrow 0$ iken $0$'a yakınsar. Bu, $h_0$ yola bağlı olmak üzere, $[0, 1]$'de $t - s \le h_0$ olan bütün $s < t$ için $\lvert B_t - B_s \rvert \le (1 + 2\varepsilon) g(t - s)$ verir. $g$, $0$ yakınında arttığından bütün küçük $h$'ler için $\omega(h) \le (1 + 2\varepsilon) g(h)$'dir.

*Adım 3: $h = \frac1m$ için alt sınır.* $0 \le k < m$ olmak üzere $m$ tane $B_{(k+1)/m} - B_{k/m}$ artımı bağımsızdır ve dağılımları $N(0, \frac1m)$'dir. $x_m = (1 - \varepsilon) \sqrt{2 \log m}$ ve $p_m = \mathbb{P}(Z > x_m)$ olsun. $m$ büyükse $x_m \ge 1$'dir ve @lem:bpth-tails şunu verir:
$$ m \, p_m \ge \frac{m}{2 \sqrt{2\pi} \, x_m} \, m^{-(1 - \varepsilon)^2} \ge m^{\varepsilon/2} , $$
çünkü $1 - (1 - \varepsilon)^2 \ge \varepsilon$'dur. Dolayısıyla
$$ \mathbb{P}\Big( M\big(\tfrac1m\big) \le (1 - \varepsilon) \, g\big(\tfrac1m\big) \Big) \le (1 - p_m)^m \le e^{-m p_m} \le e^{-m^{\varepsilon/2}} . $$
Bu sayıların toplamı sonludur. Birinci Borel-Cantelli lemması gereğince hemen hemen kesin olarak, bütün büyük $m$'ler için $\frac{k}{m}$'den $\frac{k+1}{m}$'ye giden en az bir adım $(1 - \varepsilon) g(\frac1m)$'den büyüktür.

*Adım 4: bütün $h$'ler için alt sınır.* $\frac{1}{m+1} < h \le \frac1m$ olsun ve bu $m$ için Adım 3'ün adımını alın. $t = \frac{k}{m}$ ile $t + h \le 1$'dir ve $t + h$ ile $\frac{k+1}{m}$ arasındaki uzaklık en çok $\frac1m - \frac{1}{m+1} \le \frac{1}{m^2}$'dir. Adım 2 gereğince bütün büyük $m$'ler için
$$ M(h) \ge \lvert B_{t+h} - B_t \rvert \ge (1 - \varepsilon) \, g\big(\tfrac1m\big) - \omega\big(\tfrac{1}{m^2}\big) \ge (1 - \varepsilon) \, g(h) - 3 \, g\big(\tfrac{1}{m^2}\big) . $$
Burada $g(m^{-2}) = 2 \sqrt{\log m} / m$ ve $g(h) \ge g(\frac{1}{m+1}) = \sqrt{2 \log(m+1) / (m+1)}$'dir. Dolayısıyla son terim bütün büyük $m$'ler için $\varepsilon g(h)$'den küçüktür.
:::

Üst sınır düzgündür: tek bir rastgele $h_0$ bütün $s, t$ ikilileri için yeter. Sabit tutulan her bir ikilide bir sınır yalnızca $\sqrt h$ büyüklüğünü gerektirirdi. $\sqrt{\log(1/h)}$ çarpanı, yaklaşık $1/h$ yer arasından en kötüsünü seçmenin bedelidir.

@fig:bpth-modulus içindeki resim teoremi simüle edilmiş beş yolla karşılaştırır. Oran $1$'e hızlı yakınsamaz.

::: figure fig:bpth-modulus {fig=p4-bpth-modulus width=1.0 panels=2}
$2^{20}$ adımlı, $1$'den $5$'e kadar olan numpy tohumlarıyla simüle edilmiş beş yol için, ızgara anları üzerinden en büyük $M(h)$ artımı, $j = 2, \ldots, 20$ olmak üzere $h = 2^{-j}$'de. (a) $j$'ye göre $M(h) / \sqrt h$ ve kesikli eğri olarak $\sqrt{2 \log(1/h)}$ öngörüsü. (b) $M(h) / g(h)$ oranı. $10 \le j \le 18$ için bütün değerler $0.93$ ile $1.23$ arasındadır.
:::

::: example ex:bpth-disjoint (Limit ne kadar yavaştır?)
Yalnızca $n = 1/h$ ayrık adımı alın. En büyük $\lvert \text{adım} \rvert / \sqrt h$, $(1 - 2 \, \mathbb{P}(Z > x))^n$ olasılıkla en çok $x$'tir. $n = 2^{20}$ için bu, $x = 4.972$'de $\frac12$'dir; öngörü ise $\sqrt{2 \log n} = 5.266$'dır. Oran $0.944$'tür ve @sec:bpth-opening içindeki tablonun son satırındaki $0.933$'e yakındır. $n = 2^{100}$ için oran hâlâ $0.983$'tür. Hata yalnızca $\log \log n / \log n$ gibi azalır (@exr:bpth-median). $h = 2^{-16}$ ve örtüşen pencereler için Go testi, $2^{20}$ adımlı $100$ yol üzerinde $0.952$ ile $1.147$ arasında oranlar bulur.
:::

Yolun, bir $h \downarrow 0$ dizisi boyunca $g$ kadar hızlı hareket ettiği rastgele anlar vardır (@exr:bpth-levy1948). Sabit tutulan bir anda daha yavaştır ve sonraki kısım orada ne kadar hızlı olduğunu söyler.

::: check chk:bpth-modulus
1. $g(10^{-6})$'yı hesaplayın ve artımın tipik büyüklüğü olan $10^{-3}$ ile karşılaştırın.
2. Teorem neden $B$'nin, sıfır olasılıklı bir olayın dışındaki hiçbir yolunun $[0, 1]$ üzerinde $\frac12$ mertebesinden Hölder sürekli olmamasını gerektirir?
3. İspatın hangi adımı bağımsız artımları, hangi adımı yolun sürekliliğini kullanır?
:::
