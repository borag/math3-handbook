---
title: "Küplerden yuvarlara"
source: content/N13-harmonic-analysis/01-maximal-function/04-hmx-comparison.md
source_hash: "6550a446"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M_d$ için en iyi zayıf sınırı biliyoruz. Onu merkezli ortalamalara taşımak için kümeleri karşılaştırırız, çünkü fonksiyonları her noktada karşılaştıramayız. Bir $Q$ küpü için $2Q$, merkezi aynı ve kenarı iki katı olan küp olsun. $M_c f(x)$, $|f|$'nin, merkezi $x$ ve kenarları eksenlere paralel olan küpler üzerindeki ortalamalarının supremumu olsun. $\{M_c f > \alpha\}$ kümesi, yuvarlar için olduğu gibi, açıktır.

::: proposition prop:hmx-compare (Merkezli küpler ve dyadik küpler) {lean="none: Mathlib has no centred maximal function on cubes"}
$1 \le p < \infty$, $f \in L^p(\mathbb{R}^n)$ ve $\alpha > 0$ olsun. $Q_1, Q_2, \dots$, $|f|$'nin ortalamasının $\alpha$'nın üstünde olduğu maksimal dyadik küpler olsun. O zaman
$$ \{M_c f > 4^n \alpha\} \subseteq \bigcup_j 2Q_j , \qquad |\{M_c f > 4^n \alpha\}| \le 2^n |\{M_d f > \alpha\}| . $$ {#eq:hmx-compare}
:::

::: proof
Hölder eşitsizliği gereğince $|f|$'nin bir $Q$ küpü üzerindeki ortalaması en çok $|Q|^{-1/p} \lVert f \rVert_p$'dir. Demek ki ortalaması $\alpha$'nın üstünde olan küplerin kenarları sınırlıdır; $Q_j$'ler vardır, ayrıktır ve $\{M_d f > \alpha\}$'yı doldurur (@prop:hmx-dyadic-cubes).

$x \notin \bigcup_j 2Q_j$ olsun ve $Q$, merkezi $x$ ve kenarı $\ell$ olan bir küp olsun. $2^{k-1} \le \ell < 2^k$ olan $k$ tam sayısını seçin. Her koordinatta $Q$'nun uzunluğu $2^k$'nin altındadır, dolayısıyla uzunluğu $2^k$ olan en çok iki dyadik aralıkla kesişir. Demek ki $Q$, kenarı $2^k$ olan en çok $2^n$ tane $R$ dyadik küpüyle kesişir.

Bu $R$'lerin hiçbiri bir $Q_j$ küpünün içinde değildir. $R \subseteq Q_j$ olduğunu varsayın. O zaman $Q_j$'nin kenarı en az $2^k > \ell$'dir. $Q$ küpü $Q_j$ ile kesişir, dolayısıyla $x$'in her koordinatının, $Q_j$'nin bu eksene izdüşümünden uzaklığı en çok $\frac{\ell}{2}$'dir. $\frac\ell2 < \frac12 \ell(Q_j)$ olduğundan $x$ noktası $2Q_j$'nin içindedir; bu, $x$'i seçişimize aykırıdır.

Demek ki hiçbir $R$'nin ortalaması $\alpha$'nın üstünde değildir, çünkü öyle olsaydı $R$ maksimal bir küpün içinde olurdu. Şu sonuca varırız:
$$ \frac{1}{|Q|} \int_Q |f| \, dy \le \frac{1}{\ell^n} \sum_R \int_R |f| \, dy \le \frac{2^n \cdot 2^{kn} \alpha}{\ell^n} \le 4^n \alpha , $$
çünkü $2^k \le 2\ell$'dir. Demek ki $M_c f(x) \le 4^n \alpha$'dır. Bu, @eq:hmx-compare içindeki birinci iddiadır. İkincisi bundan çıkar, çünkü birleşimin ölçüsü en çok $\sum_j 2^n |Q_j| = 2^n |\{M_d f > \alpha\}|$'dır.
:::

Bir $B_r(x)$ yuvarı, merkezi $x$ ve kenarı $2r$ olan küpün içindedir ve bu küp, yarıçapı $r \sqrt n$ olan kapalı yuvarın içindedir. Demek ki bütün $x$'ler için
$$ Mf(x) \le \frac{2^n}{\omega_n} M_c f(x) , \qquad M_c f(x) \le \frac{\omega_n n^{n/2}}{2^n} Mf(x) . $$ {#eq:hmx-balls-cubes}
@thm:hmx-dyadic ile bu, $Mf$ için sınırları yeniden ispatlar. Sabitler N6'dakilerden büyüktür, ama @eq:hmx-compare işi yapan küpleri belirtir ve Kısım 1.6 bunu ağırlıklar için kullanır.

## Kaydırılmış ızgaralar

Küçük bir küp, her büyüklükten dyadik küplere ait olan bir yüzün iki yanına yayılabilir. $(-\varepsilon, \varepsilon)$ aralığı hiçbir dyadik aralığın içinde değildir. Uç noktaları birinci ızgaranınkilerden uzak olan ikinci bir ızgara bunu onarır. Kaymasının işareti bir kuşaktan sonrakine değişir. @fig:hmx-shifted iki ızgarayı da gösterir.

$\tau \in \{0, \frac13\}^n$ için $\mathcal{D}^\tau_k$, $j \in \mathbb{Z}^n$ ile $2^{-k} \big( j + (-1)^k \tau + [0, 1)^n \big)$ küplerinin kümesi, $\mathcal{D}^\tau$ de bunların bütün $k \in \mathbb{Z}$ üzerinden birleşimi olsun. O zaman $\mathcal{D}^0 = \mathcal{D}$'dir.

::: lemma lem:hmx-shifted-grids (Kaydırılmış ızgaralar) {lean="none: this library has the dyadic cubes, but not the shifted grids"}
1. Her $\tau$ için $\mathcal{D}^\tau$'nun küpleri, @prop:hmx-dyadic-cubes önermesinin 1-4 özelliklerini taşır.
2. Her $Q$ küpü için $Q \subseteq Q'$ ve $\ell(Q') \le 6 \, \ell(Q)$ olan bir $\tau \in \{0, \frac13\}^n$ ve bir $Q' \in \mathcal{D}^\tau$ vardır.
:::

::: proof
*Madde 1.* Tek bir koordinata ve $\tau = \frac13$'e bakmak yeter. $\sigma = (-1)^k$ koyun. $k$'inci kuşağın uç noktaları $2^{-k}( j + \frac\sigma3 )$ sayılarıdır. $-\frac23 = -1 + \frac13$ olduğundan $k - 1$'inci kuşağın bir uç noktası $2^{-k+1} ( j - \frac\sigma3 ) = 2^{-k} ( 2j - \sigma + \frac\sigma3 )$'tür. Demek ki o, $k$'inci kuşağın da bir uç noktasıdır. Buna göre $k - 1$'inci kuşağın her aralığı $k$'inci kuşağın iki aralığının birleşimidir ve öteki özellikler bundan önceki gibi çıkar.

*Madde 2.* $\ell = \ell(Q)$ olsun ve $3\ell < 2^{-k} \le 6\ell$ olan bir $k$ seçin. Bir koordinatta $k$'inci kuşağın uç noktaları, $0$ kayması için $2^{-k}\mathbb{Z}$, $\frac13$ kayması için $2^{-k}(\mathbb{Z} \pm \frac13)$'tür. Birinci kümenin bir noktası ile ikincinin bir noktası arasındaki uzaklık en az $\frac13 2^{-k} > \ell$'dir. Demek ki her $i$ için $Q$'nun $i$'inci kenarı, yani uzunluğu $\ell$ olan bir aralık, iki türden de uç nokta içeremez. $\tau_i$, bu kenarın hiçbir uç noktasını içermediği bir kayma olsun. O zaman bu kenar, $k$'inci kuşağın $\tau_i$ kaymalı tek bir aralığının içindedir. Bu aralıkların çarpımı, kenarı $2^{-k}$ olan bir $Q' \in \mathcal{D}^\tau$ küpüdür.
:::

::: figure fig:hmx-shifted {fig=n13-hmx-shifted width=0.95}
$0$ kaymalı (üstte) ve $\frac13$ kaymalı (altta) ızgaraların dört kuşak için uç noktaları. $I = [-0.1, 0.1]$ aralığı, birinci ızgaranın her kuşağının bir uç noktası olan $0$ noktasını içerir. İkinci ızgarada $I$, $[-\frac16, \frac13)$'ün içindedir ve bu aralığın $\frac12$ olan uzunluğu $6 \cdot 0.2$'den küçüktür.
:::

1\. madde gereğince @thm:hmx-dyadic, her $\mathcal{D}^\tau$ ızgarası için, onun $M^\tau$ maksimal fonksiyonu ve aynı ispatla geçerlidir. 2. madde gereğince, $x$'i içeren bir $Q$ küpü üzerindeki bir ortalama, ızgaralardan birinin bir $Q' \ni x$ küpü üzerindeki ortalamanın en çok $6^n$ katıdır. Demek ki $6^n \max_\tau M^\tau f(x)$, $|f|$'nin $x$'i içeren bütün küpler üzerindeki ortalamaları için bir sınırdır ve $2^n$ dyadik maksimal fonksiyon her noktada bütün küpleri denetler. @exr:hmx-two-shifts, tek bir ızgaranın yetmediğini gösterir.

## Bir noktanın tek yanı

Doğru üzerinde yalnızca sağa da bakabiliriz. $M_+ f(x)$, $|f|$'nin $h > 0$ ile $(x, x + h)$ aralıkları üzerindeki ortalamalarının supremumu olsun ve $M_- f$, $(x - h, x)$ aralıklarıyla aynısı olsun. F. Riesz, $M_+$ için zayıf sınırın bir eşitlik olduğunu buldu. $F(x) = \int_0^x |f| \, dy - \alpha x$ olsun. $(x, x + h)$ üzerindeki ortalamanın $\alpha$'nın üstünde olması, ancak ve ancak $F(x + h) > F(x)$ ise geçerlidir. $F$'nin grafiğini, güneşin en sağda, uzakta olduğu bir sıradağ olarak düşünün. Daha sonraki bir nokta daha yüksekteyse bir $x$ noktası gölgededir. Demek ki $\{M_+ f > \alpha\}$, gölgedeki kümedir.

::: lemma lem:hmx-rising-sun (Doğan güneş lemması) {lean="none: Mathlib has no one-sided maximal function"}
$f \in L^1(\mathbb{R})$ ve $\alpha > 0$ olsun. $E = \{M_+ f > \alpha\}$ kümesi açıktır ve şunu sağlayan ayrık, sınırlı $(a_j, b_j)$ açık aralıklarının sayılabilir bir birleşimidir:
$$ \int_{a_j}^{b_j} |f| \, dy = \alpha (b_j - a_j) . $$ {#eq:hmx-rising-interval}
Özellikle
$$ \alpha \, |\{M_+ f > \alpha\}| = \int_{\{M_+ f > \alpha\}} |f| \, dy . $$ {#eq:hmx-rising-sun}
:::

Bu, **doğan güneş lemması**dır (rising sun lemma) ve ispatı @exr:hmx-rising-sun alıştırmasıdır. $b_j$'de bir sırta değen ışık bir vadinin üzerinden geçer ve grafikle $a_j$'de, aynı yükseklikte, yeniden kesişir. Demek ki, @fig:hmx-rising-sun içindeki gibi, $F(a_j) = F(b_j)$'dir ve bu, @eq:hmx-rising-interval eşitliğidir.

::: figure fig:hmx-rising-sun {fig=n13-hmx-rising-sun width=0.95}
$[0, 8)$ üzerinde değerleri $0, 0, 1, 4, 0, 0, 3, 0$ olan $f$ basamak fonksiyonu için $F(x) = \int_0^x f \, dy - 2x$ fonksiyonu. Işık sağdan gelir. Gölgeler, toplam uzunluğu $4$ olan $(1.5, 4)$ ve $(5.5, 7)$ üzerindedir ve $f$'nin bunlar üzerindeki integrali $8 = 2 \cdot 4$'tür.
:::

$x$ noktası, onu içeren bir açık aralığı iki parçaya keser ve aralık üzerindeki ortalama, parçalar üzerindeki ortalamaların ağırlıklı bir ortalamasıdır. Öteki yönde, $(x - \varepsilon, x + h)$ aralıkları $(x, x + h)$'ye yaklaşır. Demek ki doğru üzerinde
$$ \widetilde{M}f(x) = \max\big( M_+ f(x), M_- f(x) \big) , \qquad |\{\widetilde{M}f > \alpha\}| \le \frac2\alpha \lVert f \rVert_1 . $$ {#eq:hmx-uncentred-line}
Blok, $2$'nin olabilecek en iyi sabit olduğunu gösterdi. Demek ki $C = 2$ merkezli fonksiyon için de yeter ve bu, N6'nın $3$ sabitinden iyidir. $1 < p < \infty$ için tek yanlı fonksiyon $\lVert M_+ f \rVert_p \le p' \lVert f \rVert_p$'yi de sağlar, çünkü @thm:hmx-dyadic teoreminin 2. maddesinin ispatı yalnızca 1. maddedeki eşitsizliği kullandı.

::: check chk:hmx-comparison
1. $n = 1$, $f = 1_{[0, 1)}$ ve $\alpha = \frac18$ olsun. $\{M_d f > \alpha\}$'yı bulun ve uzunluğunu $\{M_c f > 4\alpha\}$'nınkiyle karşılaştırın.
2. $\mathcal{D}^{1/3}$'ün, uzunluğu en çok $6 \cdot 0.02$ olan ve $[0.99, 1.01]$'i içeren bir aralığını bulun.
3. $f = 1_{[0, 1]}$ için $M_+ f$'yi bulun ve $0 < \alpha < 1$ için @eq:hmx-rising-sun eşitliğini kontrol edin.
:::
