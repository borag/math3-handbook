---
title: Alıştırmalar
source: content/G1-topology/10-metrization/exercises.md
source_hash: "243ff020"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:metz-which {level=1}
Bu uzaylardan hangileri metriklenebilirdir? Uyumlu bir metrik verin ya da @prop:metz-necessary içindeki hangi özelliğin sağlanmadığını söyleyin.

1. Sonlu tümleyenler topolojisiyle $\mathbb{R}$.
2. Ayrık topolojiyle donatılmış sayılamaz bir küme.
3. $\mathbb{R}$'nin $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ alt uzayı.
4. Ordinallerin $[0, \omega_1]$ uzayı.
5. Cantor küpü $\{ 0, 1 \}^{\mathbb{N}}$.
:::

::: exercise exr:metz-intervals {level=1}
Bu ailelerden hangileri yerel sonludur?

1. $\mathbb{R}$ içinde, $n \in \mathbb{Z}$ için $[n, n + 1]$ aralıkları.
2. $\mathbb{R}$ içinde, $n \ge 1$ için $(-n, n)$ aralıkları.
3. $n \ge 1$ için $1/n$ noktaları, $\mathbb{R}$ içinde ve $\mathbb{R} \setminus \{ 0 \}$ içinde.
:::

::: exercise exr:metz-cantor-metric {level=1}
$\{ 0, 1 \}^{\mathbb{N}}$ üzerinde $D(x, y) = \sum_{n \ge 0} 2^{-n} |x_n - y_n|$ olsun. $x$ ve $y$, $0, \dots, k + 1$ koordinatlarında aynıysa $D(x, y) \le 2^{-k}$ olduğunu gösterin. Ayrıca $D(x, y) < 2^{-k}$ ise $x$ ve $y$'nin $0, \dots, k$ koordinatlarında aynı olduğunu gösterin. $B_D(x, 2^{-k})$ yuvarını iki temel açık kümenin arasına sıkıştırarak betimleyin.
:::

::: exercise exr:metz-compact {level=2}
Kompakt bir Hausdorff uzayının ancak ve ancak ikinci sayılabilirse metriklenebilir olduğunu gösterin.
:::

::: exercise exr:metz-manifold {level=2}
Her topolojik manifoldun (@def:ury-manifold) metriklenebilir olduğunu gösterin. (Önce haritalardaki kapalı yuvarları kullanarak manifoldun regüler olduğunu gösterin.)
:::

::: exercise exr:metz-two-origins {level=2}
İki orijinli doğru, her $x \ne 0$ için $(x, 0)$ noktasını $(x, 1)$ noktasına yapıştıran $\mathbb{R} \times \{ 0, 1 \}$ bölüm uzayıdır. Bu uzayın ikinci sayılabilir ve yerel metriklenebilir olduğunu, ama metriklenebilir olmadığını gösterin. @thm:metz-urysohn teoreminin hangi koşulu sağlanmaz?
:::

::: exercise exr:metz-sup-metric {level=2}
$n \ge 0$ için $(X_n, d_n)$ metrik uzaylar olsun. Şu fonksiyonu ele alın:
$$ D'(x, y) = \sup_{n \ge 0} \frac{\min(d_n(x_n, y_n), 1)}{n + 1} $$
Bunun $\prod_n X_n$ üzerinde, çarpım topolojisiyle uyumlu bir metrik olduğunu gösterin.
:::

::: exercise exr:metz-closed-paracompact {level=2}
Parakompakt bir uzayın kapalı bir alt uzayının parakompakt olduğunu gösterin.
:::

::: exercise exr:metz-lean {level=2 lean=true}
Mathlib ile Lean'de bu bölümün üç teoremini ifade edin ve ispatlayın: Urysohn metriklenebilirlik teoremi, metrik uzaylar için Stone teoremi ve Dieudonné teoremi. Mathlib'deki `T3Space`, @def:sax-regular anlamında regüler bir uzaydır. İspatların kullandığı aksiyomları yazdırın.
:::

::: lean exr:metz-lean
:::

::: exercise exr:metz-partition {level=3}
@thm:metz-partition teoremini ispatlayın. $X$ parakompakt bir Hausdorff uzayı ve $(U_i)_{i \in I}$ bir açık örtü olsun.

1. Her $i$ için $\overline{V_i} \subseteq U_i$ olacak şekilde yerel sonlu bir $(V_i)_{i \in I}$ açık örtüsünün var olduğunu gösterin. (Kapanışları $U_i$ kümelerinden birinde kalan açık kümelerden oluşan bir örtüyü inceltin ve inceltmenin kümelerini indislerine göre gruplayın.)
2. Adım 1'i iki kez ve Urysohn lemmasını uygulayın, ispatı @thm:ury-partition içindeki gibi tamamlayın.
:::

::: exercise exr:metz-sigma-compact {level=3}
$X$, sayılabilir sayıda kompakt kümenin birleşimi olan yerel kompakt bir Hausdorff uzayı olsun. Birleşimi $X$ olan ve her $n$ için $K_n$ kümesinin $K_{n + 1}$ kümesinin içinde (iç noktalarının kümesinde) kaldığı $K_1 \subseteq K_2 \subseteq \dots$ kompakt kümelerinin var olduğunu gösterin. Bunları, @ex:metz-real-line içindeki gibi kullanarak $X$'in parakompakt olduğunu gösterin.
:::

::: exercise exr:metz-long-line {level=3}
$\alpha$ sayılabilir bir ordinal olsun ve $L_\alpha$, uzun doğrunun $(\alpha + 1, 0)$ noktasının altındaki noktalarının kümesi olsun. $L_\alpha$'nın $L$ içinde açık ve $[0, 1)$'e homeomorf olduğunu gösterin. ($L_\alpha$'nın en küçük elemanı olan, en büyük elemanı olmayan, sayılabilir bir yoğun kümesi ve en küçük üst sınırları bulunan yoğun bir sıralama olduğunu gösterin ve onu @thm:dfn-cantor yardımıyla $[0, 1)$ ile karşılaştırın.)
:::

::: exercise exr:metz-urysohn-paper {level=4 source=urysohn1925a}
Urysohn'un metriklenebilirlik problemi üzerine yazdığı makaleyi okuyun. Gömmesinin kullandığı sayılabilir fonksiyon ailesini bulun ve onu @thm:metz-urysohn içindeki iyi ikililerle karşılaştırın. Urysohn uzaya hangi varsayımı koyar ve Kısım 2'deki ispatın hangi adımı daha zayıf bir varsayımın aynı işi görmesini sağlar?
:::

::: exercise exr:metz-rudin-paper {level=4 source=rudin1969}
@thm:metz-stone teoreminin Kısım 4'teki ispatını veren M. E. Rudin'in notunu okuyun. Her sabit $n$ için $\{ V_{\alpha, n} \}_\alpha$ ailesinin ayrık olduğunu, nottaki kurulumdan hareketle ispatlayın. Her metriklenebilir uzayın, sayılabilir sayıda ayrık ailenin birleşimi olan bir tabana sahip olduğu sonucunu çıkarın. Bu, @thm:metz-bing teoreminin kolay yarısıdır.
:::

::: exercise exr:metz-bing-paper {level=4 source=bing1951}
Bing'in makalesi, kapalı kümelerin her ayrık $(F_s)_{s \in S}$ ailesi için $U_s \supseteq F_s$ olan ve birbiriyle kesişmeyen açık $U_s$ kümeleri varsa bir $T_1$ uzayına koleksiyon bakımından normal der. Her metriklenebilir uzayın koleksiyon bakımından normal olduğunu gösterin. ($x \in F_s$ için, $x$ noktasının $t \ne s$ olan $F_t$ kümelerinin birleşimine uzaklığını kullanın.) Sonra koleksiyon bakımından normal bir uzayın normal olduğunu gösterin.
:::
