---
title: Kompaktlık
source: content/N20-geometric-measure-theory/10-varifolds-allard/05-vrfd-compactness.md
source_hash: "dbcbe689"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Alanları sınırlı olan bir yüzeyler dizisinde birçok küçük delik ve kıvrım oluşabilir. Varifoldların uzayı, böyle her dizi için bir limit içerecek kadar büyüktür. İlk teorem yalnızca Radon ölçülerinin kompaktlığını gerektirir.

::: theorem thm:vrfd-compactness (Varifoldların kompaktlığı) {lean="none: Mathlib has no varifolds"}
$V_1, V_2, \dots$, $U$ içinde $m$ boyutlu varifoldlar olsun ve her kompakt $K \subset U$ için $\sup_j \lVert V_j \rVert(K) < \infty$ olsun.

1. Bir alt dizi, $U$ içinde bir $V$ varifolduna yakınsar.
2. $V_j \to V$ ise her $X \in C_c^1(U; \mathbb{R}^n)$ için $\delta V_j(X) \to \delta V(X)$ olur ve her açık $W \subset U$ için $|\delta V|(W) \le \liminf_j |\delta V_j|(W)$ olur.
3. $V_j \to V$ ise ve her $V_j$'nin ortalama eğriliği, $\Lambda_j \to \Lambda$ olmak üzere $\Lambda_j$ ile sınırlıysa, $V$'nin ortalama eğriliği $\Lambda$ ile sınırlıdır.
:::

::: proof
*Madde 1.* $V_j$'yi, $U \times \mathbb{R}^{n \times n}$ açık kümesi üzerinde, $U \times \mathbf{G}(n, m)$ kapalı alt kümesinde yaşayan bir Radon ölçüsü olarak görelim. Kompakt kümelerin kütleleri sınırlıdır, bu yüzden @thm:hcov-weak-compactness, zayıf yıldız limiti $V$ olan bir alt dizi verir. $U \times \mathbf{G}(n, m)$ kümesinin tümleyeni açıktır, bu yüzden @prop:hcov-weak-limits gereğince $V$ ona $0$ ölçüsünü verir.

*Madde 2.* $(x, S) \mapsto \operatorname{div}_S X(x)$ fonksiyonu süreklidir ve kompakt desteklidir. Bu, yakınsamayı verir. Desteği $W$ içinde olan ve $|X| \le 1$ koşulunu sağlayan $X$ için $\delta V(X) = \lim_j \delta V_j(X) \le \liminf_j |\delta V_j|(W)$ elde ederiz. $X$ üzerinden supremum alalım.

*Madde 3.* $|\delta V_j(X)| \le \Lambda_j \int |X| \, d\lVert V_j \rVert$ eşitsizliğinde $j \to \infty$ alalım. $|X|$ fonksiyonu sürekli ve kompakt desteklidir, bu yüzden sağ taraf da yakınsar. Bu, $V$ için @eq:vrfd-bounded-curvature koşuludur.
:::

Özel olarak, durağan varifoldların bir limiti durağandır. Sonlu çevreli kümeler ve akımlar için aynı adım yalnızca, alanı alanların limitinden daha küçük olabilen bir yüzey verir. Burada ise alanlar yakınsar.

Limit neye benzer? @ex:vrfd-zigzag doğrultulabilir olmayan bir limit verir, ama orada birinci varyasyonlar sınırlı değildir. Allard'ın iki teoremi, birinci varyasyon üzerindeki bir sınırın bunu dışladığını söyler. Bu teoremleri ifade ediyoruz. Bu ciltteki hiçbir ispat onları kullanmaz.

::: theorem thm:vrfd-rectifiability (Doğrultulabilirlik, Allard) {lean="none: Mathlib has no varifolds"}
$V$, $U$ içinde birinci varyasyonu yerel sınırlı olan bir varifold olsun ve $\lVert V \rVert$-hemen her $x$ için $\Theta^{*m}(\lVert V \rVert, x) > 0$ olsun. O zaman $V$ doğrultulabilirdir.
:::

::: theorem thm:vrfd-integral-compactness (İntegral varifoldların kompaktlığı, Allard) {lean="none: Mathlib has no varifolds"}
$V_1, V_2, \dots$, $U$ içinde integral varifoldlar olsun ve her açık $W \Subset U$ için $\sup_j ( \lVert V_j \rVert(W) + |\delta V_j|(W) ) < \infty$ olsun. O zaman bir alt dizi, $U$ içinde bir integral varifolda yakınsar.
:::

Her ikisi de [@allard1972] içindedir ve Simon'ın ders notlarında da ispatlar vardır [@simon1983a]. İlk teorem için, hemen her noktada $V$'nin büyütülmüş resimlerinin sabit yoğunluklu bir düzleme yakınsadığı gösterilir ve sonra @thm:rcfb-measure uygulanır. De Philippis, De Rosa ve Ghiraldin teoremi, teğet düzlemin yönüne bağlı olan enerjilere genişletti [@dephilippisderosaghiraldin2018].

::: example ex:vrfd-two-planes (Limitte katlılık ortaya çıkar)
$V_j$, $\mathbb{R}^3$ içinde katlılığı $1$ olan iki paralel $\{ x_3 = \pm \frac1j \}$ düzleminden oluşsun. Bütün $V_j$'ler durağandır. Limit, katlılığı $2$ olan $\{ x_3 = 0 \}$ düzlemidir. @ex:vrfd-catenoid içindeki $M$ katenoidi için $\{ x : jx \in M \}$ katenoitlerinin limiti de aynıdır. Bunlar $0$ yakınında hiçbir $j$ için düzlem üzerinde grafik değildir. Demek ki düzlemin katlılığı $2$ ise, varifold olarak bir düzleme yakın olan bir yüzey grafik olmak zorunda değildir. Allard'ın teoreminde kütle üzerine bir koşul bulunmasının nedeni budur.
:::

## Tek yönlü varifoldlar

Sıradaki lemma, Allard'ın teoreminin limit durumudur. Bütün teğet düzlemler paraleldir ve kütle en çok bir diskinki kadardır. Yalnızca monotonluk formülünü ve test alanlarını kullanırız.

::: lemma lem:vrfd-one-direction (Tek yön ve az kütle) {lean="none: Mathlib has no varifolds"}
$V = \mu \otimes \delta_T$, $T \in \mathbf{G}(n, m)$ olmak üzere $B(0, 1)$ içinde durağan bir varifold olsun. $\mu(B(0, 1)) \le \omega_m$ olduğunu ve her $r \in (0, 1)$ için $\mu(B(0, r)) \ge \omega_m r^m$ olduğunu varsayalım. O zaman $\mu = \mathcal{H}^m \llcorner (T \cap B(0, 1))$ olur.
:::

::: proof
$r < 1$ için $r^{-m} \mu(B(0, r))$ oranı en az $\omega_m$'dir. @thm:vrfd-monotonicity gereğince bu oran en çok $r \to 1$ için limiti kadardır ve bu limit $\mu(B(0, 1)) \le \omega_m$'dir. Demek ki oran sabittir ve @eq:vrfd-increase integrali bütün $0 < \rho < \sigma < 1$ için $0$'dır. Var olan tek düzlem $T$'dir, bu yüzden $\mu$-hemen her $y$ için $P_{T^\perp} y = 0$ olur. Dolayısıyla $\mu$, $T \cap B(0, 1)$ üzerinde yaşar ve bu kümeyi $\mathbb{R}^m$'nin birim yuvarı olarak görürüz.

$e \in T$ ve $\zeta \in C_c^1(B(0, 1))$ olsun ve $X = \zeta e$ alanını alalım. O zaman $\operatorname{div}_T X = \partial_e \zeta$ olur, dolayısıyla
$$ \int \partial_e \zeta \, d\mu = 0 . $$ {#eq:vrfd-invariant}
$\rho_\varepsilon$, $T$ üzerinde çift bir yumuşatıcı olsun. $|z| < 1 - \varepsilon$ için $u_\varepsilon(z) = \int \rho_\varepsilon(z - y) \, d\mu(y)$ fonksiyonunun türevleri @eq:vrfd-invariant gereğince $0$'dır. Demek ki $u_\varepsilon$ bir $c_\varepsilon$ sabitidir. $\zeta \in C_c(T \cap B(0, 1))$ için, $\varepsilon \to 0$ iken $c_\varepsilon \int \zeta \, d\mathcal{H}^m = \int \rho_\varepsilon * \zeta \, d\mu \to \int \zeta \, d\mu$ elde ederiz. Demek ki $\mu = c \, \mathcal{H}^m \llcorner (T \cap B(0, 1))$ olur ve $\mu(B(0, r)) = \omega_m r^m$ eşitliği $c = 1$ verir.
:::

::: check chk:vrfd-compactness
1. $V_j \to V$ altında bir varifoldun alanı neden yakınsar da Bölüm 6'daki çevre yalnızca alttan yarı süreklidir?
2. @lem:vrfd-one-direction içindeki $\mu(B(0, 1)) \le \omega_m$ sınırını çıkarın. $\mu \ne \mathcal{H}^m \llcorner T$ olan bir örnek verin.
3. @thm:vrfd-integral-compactness teoreminin hangi varsayımı zikzaklar için sağlanmaz?
:::
