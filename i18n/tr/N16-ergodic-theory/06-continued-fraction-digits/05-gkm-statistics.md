---
title: "Hemen hemen her sayının basamakları"
source: content/N16-ergodic-theory/06-continued-fraction-digits/05-gkm-statistics.md
source_hash: "d48559e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi ergodik teorem yasaları birbiri ardına verir. İlk basamağı $k$ olan noktaların ölçüsüne $c_k = \mu(I(k))$ yazarız. @eq:gkm-gauss-measure gereğince
$$ c_k = \log_2 \frac{1 + \frac1k}{1 + \frac{1}{k+1}} = \log_2 \Big( 1 + \frac{1}{k(k + 2)} \Big) . $$ {#eq:gkm-law}

::: corollary cor:gkm-frequencies (Basamakların ve kelimelerin sıklıkları)
Hemen hemen her $x$ için, bütün $r \ge 1$ uzunluklarındaki bütün $w$ kelimelerinde aynı anda, $(a_j, \dots, a_{j+r-1}) = w$ olan $j \le n$ yerlerinin oranı $n \to \infty$ iken $\mu(I(w))$'ye yakınsar. Özel olarak $k$ basamağının sıklığı $c_k$'dir.
:::

::: proof
$j$ yerinden başlayan basamaklar, ancak ve ancak $G^{j-1}x \in I(w)$ ise $w$ ile başlar. Demek ki oran, sınırlı $1_{I(w)}$ fonksiyonunun yörünge boyunca bir ortalamasıdır. @cor:bkh-time-space ve @thm:gkm-ergodic gereğince sıfır ölçülü bir $Z_w$ kümesinin dışında yakınsar. Yalnızca sayılabilir çoklukta kelime vardır, dolayısıyla $Z_w$'lerin birleşimi sıfır ölçülü bir kümedir.
:::

::: example ex:gkm-shares (Pi ve yasa)
Yasa ve $\pi$'nin ilk $1000$ basamağındaki oranlar şunlardır:

| $k$ | $1$ | $2$ | $3$ | $4$ | $5$ | $\ge 10$ |
| --- | --- | --- | --- | --- | --- | --- |
| $c_k$ | 0.4150 | 0.1699 | 0.0931 | 0.0589 | 0.0406 | 0.1375 |
| $\pi$ | 0.413 | 0.178 | 0.082 | 0.065 | 0.040 | 0.140 |

$(1, 1)$ ikilisinin sıklığı $\mu(I(1, 1)) = \log_2 \frac{10}{9} = 0.1520$'dir (@exr:gkm-pair), $c_1^2$ ise $0.1723$'tür. Demek ki komşu basamaklar bağımsız değildir.
:::

## Basamakların ortalamaları

::: theorem thm:gkm-khinchin (Khinchin sabiti)
Hemen hemen her $x$ için ilk $n$ basamağın geometrik ortalaması yakınsar ve
$$ (a_1 a_2 \cdots a_n)^{1/n} \to K_0 = \prod_{k=1}^\infty \Big( 1 + \frac{1}{k(k+2)} \Big)^{\log_2 k} = 2.685452\dots $$ {#eq:gkm-khinchin}
$K_0$ sayısına **Khinchin sabiti** (Khinchin's constant) denir.
:::

::: proof
Sol tarafın logaritması, $f(x) = \log a_1(x)$'in $x$'in yörüngesi boyunca ortalamasıdır. $f \ge 0$ ve $\int f \, d\mu = \sum_k c_k \log k \le \frac{1}{\log 2} \sum_k \frac{\log k}{k^2} < \infty$'dur. Demek ki $f$ integrallenebilirdir ve ortalamalar hemen hemen her $x$ için $\int f \, d\mu = \log K_0$'a yakınsar.
:::

Aritmetik ortalama farklıdır. Burada $f = a_1$'dir ve $k^2 c_k \to \frac{1}{\log 2}$ olduğundan $\sum_k k \, c_k = \infty$'dur. Demek ki @thm:bkh-birkhoff $a_1$'e uygulanmaz, ama her $K$ için $\min(a_1, K)$'ye uygulanır. Bu, aritmetik ortalamanın hemen hemen her $x$ için $\infty$'a ıraksadığını gösterir (@exr:gkm-arithmetic). $\pi$'nin ilk $1000$ basamağı için geometrik ortalama $2.663$, aritmetik ortalama $28.1$'dir. Bu $28.1$'in $20.8$'i $a_{431} = 20\,776$ basamağından gelir.

## Paydaların büyümesi

$\log q_n$ sayısı, tek bir fonksiyonun yörünge boyunca toplamı değildir. Ama $\frac{1}{q_n(x)}$, $x \cdot Gx \cdots G^{n-1}x$ çarpımına yakındır.

::: lemma lem:gkm-levy-sum (Çarpım olarak payda)
Her $x \in X$ ve her $n \ge 1$ için $\Big\lvert \log q_n(x) + \sum_{j=0}^{n-1} \log G^j x \Big\rvert \le 2$'dir.
:::

::: proof
@prop:gkm-convergents önermesinin 3. maddesi gereğince $z \in X$ ve $k \ge 1$ için $\frac{p_k(z)}{q_k(z)} = \frac{q_{k-1}(Gz)}{q_k(z)}$'dir. Bunu $z = G^j x$ ve $k = n - j$ için kullanın. Çarpım teleskopiktir ve $q_0 = 1$ ile
$$ \prod_{j=0}^{n-1} \frac{p_{n-j}(G^j x)}{q_{n-j}(G^j x)} = \prod_{j=0}^{n-1} \frac{q_{n-j-1}(G^{j+1} x)}{q_{n-j}(G^j x)} = \frac{1}{q_n(x)} . $$
Şimdi her $\frac{p_k(z)}{q_k(z)}$ çarpanının yerine $z$ koyun. @eq:gkm-error ve @prop:gkm-convergents içindeki sınırlar gereğince
$$ \Big\lvert \frac{z \, q_k(z)}{p_k(z)} - 1 \Big\rvert < \frac{q_k}{p_k} \cdot \frac{1}{q_k q_{k+1}} \le \frac{1}{F_k F_{k+2}} \le \frac12 . $$
$\lvert u - 1 \rvert \le \frac12$ için $\lvert \log u \rvert \le 2 \lvert u - 1 \rvert$'dir. Demek ki çarpanın ve $z$'nin logaritmaları arasındaki fark en çok $\frac{2}{F_k F_{k+2}}$'dir. $F_{k+2} - F_k = F_{k+1}$ olduğundan bu, $\frac{2}{F_k F_{k+1}} - \frac{2}{F_{k+1} F_{k+2}}$'dir ve $k \ge 1$ üzerinden toplam $2$'dir.
:::

::: theorem thm:gkm-levy (Lévy sabiti)
Hemen hemen her $x$ için
$$ \frac1n \log q_n(x) \to \frac{\pi^2}{12 \log 2} = 1.186569\dots \qquad \text{ve} \qquad \frac1n \log m(I_n(x)) \to -\frac{\pi^2}{6 \log 2} . $$ {#eq:gkm-levy}
Birinci limite **Lévy sabiti** (Lévy's constant) denir.
:::

::: proof
@lem:gkm-levy-sum gereğince birinci limit, $f(x) = -\log x \ge 0$'ın yörünge boyunca ortalamalarının limitidir. İntegrali $\frac{1}{\log 2} \int_0^1 \frac{-\log x}{1 + x} dx$'tir. $[\varepsilon, 1]$ üzerinde kısmi integral alın (@thm:integration-by-parts) ve $\varepsilon \to 0$ yapın. $\log \varepsilon \log(1 + \varepsilon)$ sınır terimi $0$'a yakınsar, dolayısıyla
$$ \int_0^1 \frac{-\log x}{1 + x} \, dx = \int_0^1 \frac{\log(1 + x)}{x} \, dx = \int_0^1 \sum_{k \ge 1} \frac{(-1)^{k+1} x^{k-1}}{k} \, dx = \sum_{k \ge 1} \frac{(-1)^{k+1}}{k^2} . $$
Son adımda alterne serinin $k$'ye kadar kısmi toplamının hatası en çok $\frac{x^k}{k+1}$'dir ve bunun integrali $0$'a yakınsar. $\sum \frac{1}{k^2} = \frac{\pi^2}{6}$'nın (@prop:hilb-basel) $k$'si çift sayı olan terimlerinin toplamı $\frac14 \cdot \frac{\pi^2}{6}$'dır. Demek ki son seri $\frac{\pi^2}{6} - 2 \cdot \frac{\pi^2}{24} = \frac{\pi^2}{12}$'dir. O hâlde $f$ integrallenebilirdir ve @thm:bkh-birkhoff birinci limiti verir. İkincisi @eq:gkm-length ile çıkar.
:::

$\pi$ ve $n = 1000$ için oran $1.1778$'dir (@fig:gkm-levy).

::: figure fig:gkm-levy {fig=n16-gkm-levy width=0.85}
$\pi$ (kalın), $e$ (kesikli) ve on rastgele sayı (ince) için $\frac1n \log q_n$ oranı. Yatay çizgi Lévy sabitidir.
:::

## Bir ondalık basamağın değeri

$x$'in $n$ ondalık basamağını bildiğinizi varsayın. Bunlar $x$'i bir $J_n(x) = \big[ \frac{j}{10^n}, \frac{j+1}{10^n} \big)$ aralığına koyar. $d_n(x)$, bunların belirlediği sürekli kesir basamaklarının sayısı olsun: $J_n(x) \cap X \subseteq I_d(x)$ olan en büyük $d$.

::: theorem thm:gkm-lochs (Lochs teoremi)
Hemen hemen her $x$ için
$$ \frac{d_n(x)}{n} \to \frac{6 \log 2 \log 10}{\pi^2} = 0.970270\dots $$ {#eq:gkm-lochs}
:::

::: proof
$\eta = \frac{\pi^2}{6 \log 2}$ olsun ve $x \in X$, @eq:gkm-levy limitlerini sağlasın. Her $d$ için $x$ noktası $I_d(x)$'in içindedir ve $J_n(x)$, $x$'e doğru küçülür. Demek ki $d_n(x) \to \infty$'dur.

*Üst sınır.* $d = d_n(x)$ ile $10^{-n} = m(J_n(x)) \le m(I_d(x))$'tir. Demek ki $\frac{n \log 10}{d} \ge -\frac1d \log m(I_d(x)) \to \eta$ ve $\limsup \frac{d_n}{n} \le \frac{\log 10}{\eta}$ olur.

*Alt sınır.* Kısa bir $J_n(x)$ aralığı bile $I_d(x)$'in bir ucunu aşabilir. Bu seyrek olur. $0 < \delta < 1$'i sabit tutun ve $r = r_n = \lfloor (1 - \delta) \frac{n \log 10}{\eta} \rfloor$ deyin. @eq:gkm-levy gereğince hemen hemen her $x$, bütün büyük $n$'ler için şunu sağlar:
$$ m(I_r(x)) \ge e^{-(1 + \delta) \eta r} \ge 10^{-(1 - \delta^2) n} . $$ {#eq:gkm-lochs-long}
$E_n$, @eq:gkm-lochs-long eşitsizliklerini sağlayan ve $d_n(x) < r$ olan $x \in X$ noktalarının kümesi olsun. $d_n$ ve $I_r$, bir $J_n$ aralığı ile mertebesi $r$ olan bir aralığın kesişimleri üzerinde sabit olduğundan, $E_n$, rasyonel noktalar farkıyla, aralıkların sayılabilir bir birleşimidir. Böyle bir $x$ için $J_n(x)$ aralığı, rasyonel noktalar farkıyla, $I_r(x)$'in içinde değildir, dolayısıyla $I_r(x)$'in bir ucunu içerir. Demek ki $x$, bir uca en çok $10^{-n}$ uzaktadır. Mertebesi $r$ olan bir $I$ aralığında bu noktaların ölçüsü en çok $2 \cdot 10^{-n} \le 2 \cdot 10^{-\delta^2 n} m(I)$'dır. Bunu aralıklar üzerinden toplayın: $m(E_n) \le 2 \cdot 10^{-\delta^2 n}$. $n$ üzerinden toplam sonludur. @prop:mct-borel-cantelli gereğince hemen hemen her $x$ yalnızca sonlu sayıda $E_n$'dedir ve böylece bütün büyük $n$'ler için $d_n(x) \ge r_n$ olur. Bu, hemen hemen her $x$ için $\liminf \frac{d_n}{n} \ge (1 - \delta) \frac{\log 10}{\eta}$ verir. $\delta = \frac12, \frac13, \frac14, \dots$ alın.
:::

$\pi$ için ilk $1000$ ondalık basamak $968$ basamağı belirler (@fig:gkm-lochs).

::: figure fig:gkm-lochs {fig=n16-gkm-lochs width=0.75}
Bilinen ondalık basamakların $n$ sayısına karşı, $\pi$ için $d_n - 0.9703 \, n$ farkı. Eğri büyük basamaklarda düşer, çünkü onları belirlemek için birçok ondalık basamak gerekir. Kalın siyah parça, $a_{431} = 20\,776$'daki düşüştür.
:::

::: check chk:gkm-statistics
1. Hemen hemen her $x$'in basamaklarının ne kadarı en çok $2$'dir?
2. Sürekli kesrin $1000$ basamağı için rastgele bir $x$'in yaklaşık kaç ondalık basamağı gerekir?
:::
