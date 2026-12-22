---
title: "Pontryagin dualitesi"
source: content/N8-fourier-analysis/10-pontryagin-duality/07-pont-duality.md
source_hash: "0b375718"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\hat G$ duali bir LCA grubudur, dolayısıyla onun da bir $\hat{\hat G}$ duali vardır. $x \in G$ için şöyle olsun:
$$ e_x \colon \hat G \to \mathbb{T} , \qquad e_x(\chi) = \chi(x) . $$ {#eq:pont-evaluation}
Bu, $\hat G$'deki çarpımın tanımı gereğince bir homomorfizmadır. Süreklidir, çünkü $\chi \in W(\{x\}, \varepsilon)$ ise $|e_x(\chi) - 1| < \varepsilon$ olur. Demek ki $e_x$, $\hat G$'nin bir karakteridir ve $e_{x+y} = e_x e_y$'dir. @fig:pont-double-dual içindeki resim $\chi(x)$ değerlerinin iki rolünü de gösteriyor.

::: figure fig:pont-double-dual {fig=n8-pont-double-dual width=0.95}
$\mathbb{Z}/8\mathbb{Z}$ için $\chi_k(j) = e^{2\pi i jk/8}$ değerleri; her biri, $e^{2\pi i jk/8}$ yönünü gösteren bir ibre olarak çizilmiştir. $k = 3$ satırı, grubun $\chi_3$ karakteridir. $j = 2$ sütunu, dual grubun $e_2$ karakteridir.
:::

::: theorem thm:pont-duality (Pontryagin dualitesi) {lean="none: Mathlib has the Pontryagin dual but not the duality theorem"}
$G$ bir LCA grubu olsun. $x \mapsto e_x$ dönüşümü, $G$'den $\hat{\hat G}$ üzerine bir topolojik grup izomorfizmasıdır.
:::

Buna **Pontryagin dualite teoremi** (Pontryagin duality theorem) denir. Onu şu gruplar için ispatlarız:
$$ G = \mathbb{R}^n \times \mathbb{T}^m \times \mathbb{Z}^k \times F \qquad (F \text{ sonlu}) . $$ {#eq:pont-elementary}

::: proof
Önce $G$, @thm:pont-dual-examples teoreminin dört grubundan biri olsun.

- $G = \mathbb{R}$. Burada $\hat G$, $\mathbb{R}$'dir ve $e_x$, $\xi \mapsto e^{2\pi i x \xi}$ fonksiyonudur. İddia, teoremin bu ikinci doğruya uygulanan 1. maddesidir.
- $G = \mathbb{T}$. Burada $\hat G$, $\mathbb{Z}$'dir ve $e_\theta$, $n \mapsto e^{in\theta}$ fonksiyonudur. İddia, teoremin 3. maddesidir.
- $G = \mathbb{Z}$. Burada $\hat G$, $\mathbb{T}$'dir ve $e_n$, $\theta \mapsto e^{in\theta}$ fonksiyonudur. İddia 2. maddedir.
- $G = \mathbb{Z}/N\mathbb{Z}$. Burada $\hat G$, $\mathbb{Z}/N\mathbb{Z}$'dir ve $e_j$, $k \mapsto e^{2\pi i jk/N}$ fonksiyonudur. İddia 4. maddedir.

Şimdi iddianın $G$ ve $H$ için geçerli olduğunu varsayalım. İki kez kullanılan @prop:pont-dual-product gereğince $\widehat{G \times H} \cong \hat G \times \hat H$'nin duali $\hat{\hat G} \times \hat{\hat H}$'dir. $(e_x, e_y)$ çifti $e_{(x, y)}$'ye karşılık gelir, çünkü $(\chi \otimes \psi)(x, y) = \chi(x) \psi(y)$'dir. Demek ki iddia $G \times H$ için geçerlidir. Sonlu değişmeli bir grup devirli grupların bir çarpımıdır ve @eq:pont-elementary tümevarımla çıkar.
:::

Genel $G$ için teoremi ispatsız ifade ederiz. Pontryagin onu kompakt gruplar ve ayrık gruplar için, sayılabilir bir taban varsayarak ispatladı [@pontryagin1934], van Kampen ise LCA gruplarına genişletti [@vankampen1935]. Weil'in kitabında integralle bir ispat vardır [@weil1940]. Klasik bir ispat yapı teoremini kullanır: her LCA grubunun, $K$ kompakt olmak üzere $\mathbb{R}^n \times K$'ye izomorf açık bir alt grubu vardır.

Dualite, @thm:pont-compact-discrete teoremini bir denkliğe çevirir: $\hat G$ ayrık ise $G \cong \hat{\hat G}$ kompakttır ve $\hat G$ kompakt ise $G$ ayrıktır. Ters çevirmedeki işareti de açıklar. $f$ ve $\hat f$ integrallenebilir ise hemen her $x$ için
$$ \hat{\hat f}(e_x) = \int_{\hat G} \hat f(\chi) \, \overline{\chi(x)} \, d\chi = f(-x) $$ {#eq:pont-twice}
olur.

## Alt gruplar ve bölümler

$H$, $G$'nin kapalı bir alt grubu ve $\pi \colon G \to G/H$ izdüşüm olsun. $G/H$ bölümü bir LCA grubudur: $H$ kapalı olduğundan Hausdorff'tur ve açık $\pi$ dönüşümü kompakt komşulukları kompakt komşuluklara götürür. $H$'nin sıfırlayanı
$$ H^\perp = \{ \chi \in \hat G : \chi(x) = 1 \text{ şu noktaların hepsinde: } x \in H \} , $$ {#eq:pont-annihilator}
kümesidir; bu, $\hat G$'nin kapalı bir alt grubudur.

::: proposition prop:pont-subgroups (Alt gruplar ve bölümler) {lean="none: Mathlib has no annihilators of closed subgroups in the Pontryagin dual"}
$H$, $G$ LCA grubunun kapalı bir alt grubu olsun.

1. $\omega \mapsto \omega \circ \pi$ dönüşümü, topolojik grupların bir $\widehat{G/H} \cong H^\perp$ izomorfizmasıdır.
2. $G$'nin, her $\chi \in H^\perp$'in $1$ olduğu noktaları $H$'nin noktalarıdır, dolayısıyla $\hat{\hat G}$'yi $G$ ile özdeşleştirdiğimizde $(H^\perp)^\perp = H$ olur. Karakterlerin $H$'ye kısıtlaması bir $\hat G / H^\perp \cong \hat H$ izomorfizması verir.
:::

::: proof
1. $G$'nin $H$ üzerinde $1$ olan bir karakteri $\pi$ üzerinden çarpanlanır ve bölüm topolojisi gereğince bu çarpan süreklidir. Demek ki dönüşüm birebir örten bir homomorfizmadır. Kompakt $K \subseteq G$ için $\omega \circ \pi \in W(K, \varepsilon)$ olması $\omega \in W(\pi(K), \varepsilon)$ demektir. Demek ki her kompakt $C \subseteq G/H$, kompakt bir $K$ için $\pi(K)$ ise topolojiler çakışır. $0$'ın kompakt bir $L$ komşuluğunun görüntüsünün sonlu sayıda ötelemesi, diyelim ki $\pi(x_1), \dots, \pi(x_r)$ ile olanlar, $C$'yi örter. O zaman $K = \pi^{-1}(C) \cap \bigcup_i (x_i + L)$ kompakttır ve $\pi(K) = C$'dir.
2. Bu madde @thm:pont-duality teoremini $G$, $G/H$ ve $\hat G / H^\perp$ için kullanır, dolayısıyla burada yalnızca o teoremin ispatlandığı durumlarda ispatlanmış olur. $x \notin H$ olsun. O zaman $\pi(x) \ne 0$'dır ve $G/H$ için dualite gereğince bir $\omega$ karakteri için $\omega(\pi(x)) \ne 1$ olur. Demek ki $\omega \circ \pi \in H^\perp$, $x$'te $1$ değildir ve birinci iddia geçerlidir. Şimdi 1. maddeyi $\hat G$'nin $H^\perp$ alt grubuna uygulayın. $\hat G / H^\perp$'in duali $(H^\perp)^\perp = H$ sıfırlayanıdır; burada $x \in H$, $\chi H^\perp \mapsto \chi(x)$ karakteridir. Yeniden dual alırsak, $\hat G / H^\perp$ için dualiteden bu grubun $\hat H$ olduğunu ve $\chi H^\perp$'in, $\chi$'nin $H$'ye kısıtlamasına karşılık geldiğini elde ederiz.
:::

@fig:pont-subgroups içindeki resim, iki maddenin de ispatlanmış olduğu sonlu bir durumu gösteriyor.

::: figure fig:pont-subgroups {fig=n8-pont-subgroups width=0.9}
Solda: bir çember üzerinde $G = \mathbb{Z}/12\mathbb{Z}$ ve $H = \{0, 3, 6, 9\}$ alt grubu (dolu noktalar). Sağda: $\hat G = \mathbb{Z}/12\mathbb{Z}$ duali ve $H^\perp = \{0, 4, 8\}$ sıfırlayanı (dolu noktalar). Her çokgen bir yan kümenin noktalarını birleştirir, dolayısıyla $G/H$'nin $H^\perp$ gibi $3$ elemanı, $\hat G/H^\perp$'in ise $H$ gibi $4$ elemanı vardır.
:::

::: example ex:pont-subgroups (Kafesler)
$G = \mathbb{R}^n$ ve $L$ bir kafes olsun. $e^{2\pi i x \cdot \xi}$ karakteri ancak ve ancak $\xi$, $L^*$ dual kafesinde (@def:psum-lattice-dual) ise $L$ üzerinde $1$'dir, dolayısıyla $L^\perp = L^*$'dır. $\mathbb{R}^n / L$ torunun duali $L^*$, $L$'nin duali ise $\mathbb{R}^n / L^*$'dır. Poisson toplama formülünde (@thm:psum-lattice) $f$'nin $L$ üzerinden toplamı, ölçülerin çarpanı farkıyla, $\hat f$'nin $L^\perp$ üzerinden toplamıdır.
:::

::: check chk:pont-duality
1. $G = \mathbb{T}$ için $e_x$ nedir ve $e_x$ karakterleri üzerindeki grup işlemi nedir?
2. $G = \mathbb{Z}$ ve $H = 5\mathbb{Z}$ olsun. $H^\perp \subseteq \mathbb{T}$'yi ve $\hat G / H^\perp$'i bulun.
3. $\mathbb{Q}$ ayrık topolojiyi taşımak üzere, $\hat G \cong \mathbb{Q}$ olan bir $G$ LCA grubu var mıdır ve bu grup kompakt mıdır?
:::
