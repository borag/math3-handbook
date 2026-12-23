---
title: "Birleştirmeler"
source: content/N16-ergodic-theory/09-ornstein-theorem/05-orn-joinings.md
source_hash: "d589ea6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\bar d$'nin ardındaki düşünce, yani yan yana iki süreç, herhangi iki sistem için işe yarar. Bir çarpan dönüşümünün aranmasını, kompakt bir uzayda bir noktanın aranmasına çevirir.

::: definition def:orn-joining (Birleştirme)
$(X, \mathcal{B}, \mu, T)$ ve $(Y, \mathcal{C}, \nu, S)$ birer sistem olsun. $X \times Y$ üzerinde $T \times S$ altında değişmez olan ve her $B \in \mathcal{B}$ ve $C \in \mathcal{C}$ için $\lambda(B \times Y) = \mu(B)$ ve $\lambda(X \times C) = \nu(C)$ olan bir $\lambda$ olasılık ölçüsüne **sistemlerin birleştirmesi** (joining of systems) denir. Birleştirmelerin kümesi için $J(\mu, \nu)$, $T \times S$ için ergodik olan birleştirmelerin kümesi için $J_e(\mu, \nu)$ yazarız.
:::

Demek ki bir birleştirme, zamana saygı gösteren bir bağlaşımdır. @fig:orn-joining resminin solunda ve sağında iki uç durum vardır.

*Bağımsız.* $\mu \times \nu$ çarpımı bir birleştirmedir. $X$'in bir noktası $Y$'nin noktası hakkında hiçbir şey söylemez.

*Bir grafik üzerinde.* $\varphi$, $X$'ten $Y$'ye bir çarpan dönüşümü olsun. $\lambda_\varphi = (\mathrm{id} \times \varphi)_*\mu$ ölçüsü bir birleştirmedir ve $\lambda_\varphi(B \times C) = \mu(B \cap \varphi^{-1}C)$'dir. Burada $X$'in noktası $Y$'nin noktasını belirler. Tersine, $\lambda$ bir birleştirme, $\varphi$ ise $\lambda$'ya göre hemen hemen her $(x, y)$ için $y = \varphi(x)$ olan ölçülebilir bir dönüşüm olsun. O zaman $\varphi$ bir çarpan dönüşümüdür ve $\lambda = \lambda_\varphi$'dir (@exr:orn-graph). Ayrıca hemen hemen kesin olarak $x = \psi(y)$ ise $\varphi$, tersi $\psi$ olan bir izomorfizmadır.

Demek ki bir izomorfizmayı, iki yandan da bir grafik üzerinde bulunan bir birleştirme olarak ararız.

::: figure fig:orn-joining {fig=n16-orn-joining width=0.95 panels=3}
$(\frac12, \frac12)$'nin kaydırmasının kendisiyle üç birleştirmesi. Her eksen, ikili basamakları $x_0, x_1, \dots$ ya da $y_0, y_1, \dots$ olan sayıyı gösterir. Sol: çarpım. Sağ: birim dönüşümün grafiği. Orta: her yerde, bağımsız olarak, $0.9$ olasılıkla $x_i = y_i$'dir. Kütlesi en büyük kütlenin binde birinden az olan kareler beyaz kalır.
:::

## Birleştirmelerin uzayı

Bundan sonra sistemler, sonlu alfabeli ve $\mu$ ve $\nu$ değişmez ölçülü $X = A^{\mathbb{Z}}$ ve $Y = B^{\mathbb{Z}}$ üzerindeki kaydırmalardır. O zaman bir birleştirme, $(A \times B)^{\mathbb{Z}}$ üzerindeki kaydırmanın bir değişmez ölçüsüdür. $J(\mu, \nu)$ kümesi $\mu \times \nu$'yü içerir ve dışbükeydir. Görüntüler üzerindeki koşullar silindirlerin ölçüleri için eşitliklerdir ve silindirler hem açık hem kapalıdır. Demek ki $J(\mu, \nu)$, @prop:uqe-set önermesinin kompakt metrik uzayında kapalıdır ve kompakt bir metrik uzaydır.

::: proposition prop:orn-ergodic-joinings (Ergodik birleştirmeler)
$\mu$ ve $\nu$, $A^{\mathbb{Z}}$ ve $B^{\mathbb{Z}}$ üzerindeki kaydırmaların ergodik ölçüleri olsun.

1. Ergodik birleştirmeler $J(\mu, \nu)$'nün uç noktalarıdır.
2. $J_e(\mu, \nu)$, $J(\mu, \nu)$'nün sayılabilir çoklukta açık alt kümesinin kesişimidir.
3. $\nu$ zayıf karıştırıcı ise $\mu \times \nu$ bir ergodik birleştirmedir.
:::

::: proof
*1. madde.* @thm:uqe-extreme gereğince bir ergodik birleştirme, bütün değişmez ölçülerin kümesinin bir uç noktasıdır. Demek ki daha küçük olan $J(\mu, \nu)$ kümesinin de bir uç noktasıdır. Şimdi $\lambda$ ergodik olmayan bir birleştirme, $E$ ise $0 < \lambda(E) < 1$ olan bir değişmez küme olsun. O zaman $\lambda = \lambda(E)\lambda_1 + (1 - \lambda(E))\lambda_2$'dir; burada $\lambda_1$ ve $\lambda_2$, $\lambda(\,\cdot \mid E)$ ve $\lambda(\,\cdot \mid E^c)$ değişmez ölçüleridir. $A^{\mathbb{Z}}$ üzerindeki görüntüleri değişmezdir ve aynı ağırlıklarla ortalamaları $\mu$'dür. $\mu$ ergodik olduğundan uç noktadır ve iki görüntü de $\mu$'dür. Aynı biçimde $B^{\mathbb{Z}}$ üzerindeki iki görüntü de $\nu$'dür. Demek ki $\lambda_1 \ne \lambda_2$ birleştirmelerdir ve $\lambda$ uç nokta değildir.

*2. madde.* $C_1, C_2, \dots$, $(A \times B)^{\mathbb{Z}}$'nin silindirleri olsun. Bir $\lambda$ birleştirmesi için şöyle yazalım:
$$ I_{j,n}(\lambda) = \int \Big( \frac1n \sum_{k=0}^{n-1} 1_{C_j} \circ \sigma^k - \lambda(C_j) \Big)^2 d\lambda = \frac{1}{n^2} \sum_{k, l = 0}^{n-1} \lambda(\sigma^{-k}C_j \cap \sigma^{-l}C_j) - \lambda(C_j)^2 . $$
Bu, $\lambda$'nın sürekli bir fonksiyonudur. @thm:bkh-von-neumann gereğince $n \to \infty$ iken $\lVert P 1_{C_j} - \lambda(C_j) \rVert^2$'ye yakınsar; burada $P$, $L^2(\lambda)$'nın değişmez fonksiyonlar üzerine izdüşümüdür. $\lambda$ ergodik ise bu limitler $0$'dır. Limitlerin hepsi $0$ ise, $1_{C_j}$'lerin gerdiği uzaydaki her $f$ için $Pf = \int f \, d\lambda$'dır. Bu uzay $L^2(\lambda)$ içinde yoğundur, dolayısıyla her değişmez fonksiyon sabittir ve $\lambda$ ergodiktir. Tersine, $kn$ terimin ortalaması, $0 \le i < k$ olmak üzere $k$ tane $\frac1n \sum_{m<n} 1_{C_j} \circ \sigma^{m + in}$ fonksiyonunun ortalamasıdır. Üçgen eşitsizliği gereğince $I_{j,kn}(\lambda) \le I_{j,n}(\lambda)$'dır ve $k \to \infty$, limitin her $n$ için en çok $I_{j,n}(\lambda)$ olduğunu gösterir. Demek ki bu sayılar $0$'a istenildiği kadar yaklaşıyorsa limit $0$'dır. Dolayısıyla $J_e(\mu, \nu)$, $\bigcup_{n \ge 1} \{ \lambda : I_{j,n}(\lambda) < \frac1m \}$ açık kümelerinin $j, m \ge 1$ üzerinden kesişimidir.

*3. madde.* Bu, @thm:wmx-forms içindeki (1)'den (4)'e geçiş adımıdır.
:::

Bernoulli kaydırmaları @thm:wmx-mixing-examples gereğince karıştırıcı, dolayısıyla zayıf karıştırıcıdır. Bu yüzden 3. madde, herhangi bir $q$ dağılımı ile $\nu = q^{\mathbb{Z}}$ için geçerlidir.

## Bu uzayda entropi

Süreçler zayıf yakınsadığında limitin entropisi, entropilerin limitinden büyük olabilir (@exr:kse-not-continuous). Küçük olamaz.

::: lemma lem:orn-usc (Entropi üstten yarı süreklidir)
$C$ sonlu bir alfabe olsun ve $C^{\mathbb{Z}}$ üzerindeki kaydırmanın değişmez ölçüleri için zayıf anlamda $\lambda_j \to \lambda$ olsun. O zaman $\limsup_j h_{\lambda_j}(\sigma) \le h_\lambda(\sigma)$ olur.
:::

::: proof
$\xi$, $0$ yerindeki sembole göre bölüntü olsun. @thm:kse-kolmogorov-sinai ve @prop:kse-rate önermesinin 1. maddesi gereğince $h_\lambda(\sigma)$, $n \ge 1$ olmak üzere $\frac1n H_\lambda(\xi_0^{n-1})$ sayılarının infimumudur. Sabit tutulan bir $n$ için $H_\lambda(\xi_0^{n-1})$ sayısı, sonlu sayıda silindirin ölçülerinin sürekli bir fonksiyonudur, dolayısıyla $\lambda$'ya göre süreklidir. Demek ki her $n$ için $\limsup_j h_{\lambda_j}(\sigma) \le \frac1n H_\lambda(\xi_0^{n-1})$'dir. $n$ üzerinden infimum alın.
:::

Demek ki her $c$ için, $h_\lambda(\sigma) \ge c$ olan birleştirmeler kapalı bir küme oluşturur. Bir birleştirmenin entropisi, her yan bir çarpan olduğundan, her bir yanın entropisinden küçük değildir ve en çok $h_\mu(\sigma) + h_\nu(\sigma)$'dır. Çarpım üst sınıra ulaşır. Bir grafik üzerindeki birleştirmenin entropisi, olabileceğin en küçüğü olan $h_\mu(\sigma)$'dır.

::: check chk:orn-joinings
1. $X$ ve $Y$, yalnız birer noktası olan sistemler olsun. $J(\mu, \nu)$ nedir?
2. $T$, atomsuz standart bir uzay üzerinde ergodik bir sistem olsun. $T$'nin kendisiyle sonsuz çoklukta birleştirmesini söyleyin.
3. @fig:orn-joining resmindeki orta birleştirmenin entropisini bit cinsinden hesaplayın.
:::
