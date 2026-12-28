---
title: İz ve boyut
source: content/F14-monoidal-categories/06-rigid-categories/06-rgpv-trace.md
source_hash: "1616fee3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir matrisin izi $\sum_i e^i(f(e_i))$'dir. Sağdan okunursa bu şudur: $\sum_i e_i \otimes e^i$'yi oluşturun, birinci çarpana $f$'yi uygulayın ve büzün. $V$'nin ipi, üzerinde $f$ kutusu olan kapalı bir ilmek olur. Ama $f$'den sonra $V$ nesnesi $V^*$'ın solunda durur ve $\operatorname{ev}$ onu sağda ister. Takas yoksa ilmek nasıl kapanabilir?

## İlmeği kapatmak

$X^*$'ın dualinin değerlendirmesi $\operatorname{ev}_{X^*} \colon X^{**} \otimes X^* \to I$'dır. Demek ki $X$'ten $X^{**}$'a giden bir yola ihtiyacımız var. Her nesnesinin bir sol duali olan bir kategoride $X \mapsto X^{**}$, $f \mapsto f^{**}$ ile bir funktördür. @prop:rgpv-mates içindeki madde 3 iki kez kullanılırsa $X^{**} \otimes Y^{**}$, $(X \otimes Y)^*$'ın bir sol dualidir ve onu $(X \otimes Y)^{**}$ ile özdeşleştiririz.

::: definition def:rgpv-pivotal (Pivotal kategori)
$\mathcal{C}$, her nesnesinin bir sol duali olan bir monoidal kategori olsun. $\mathcal{C}$ üzerinde bir *pivotal yapı*, bileşenleri $a_X \colon X \to X^{**}$ olan ve bütün $X$ ve $Y$ nesneleri için
$$ a_{X \otimes Y} = a_X \otimes a_Y $$ {#eq:rgpv-pivotal}
sağlayan bir doğal izomorfizmadır. Bir **pivotal kategori** (pivotal category), bir pivotal yapıyla birlikte böyle bir kategoridir. Şöyle yazarız:
$$ \widetilde{\operatorname{ev}}_X = \operatorname{ev}_{X^*} \circ (a_X \otimes 1_{X^*}) \colon X \otimes X^* \to I , \qquad \widetilde{\operatorname{coev}}_X = (1_{X^*} \otimes a_X^{-1}) \circ \operatorname{coev}_{X^*} \colon I \to X^* \otimes X . $$ {#eq:rgpv-other-turns}
:::

Bu ikisi, öbür yöndeki dönüşlerdir. $X \cong X^{**}$, $X^*$'ın bir sol duali olduğundan, $X^*$'ı $X$'in bir sağ duali yaparlar. Demek ki bir pivotal kategori rijittir.

::: definition def:rgpv-trace (İz ve boyut)
$f \colon X \to X$, bir pivotal kategorinin bir morfizması olsun. $f$'nin sağ ve sol **kategorik iz**i (categorical trace), $\operatorname{End}(I)$ içindeki şu skalerlerdir:
$$ \operatorname{tr}_r(f) = \widetilde{\operatorname{ev}}_X \circ (f \otimes 1_{X^*}) \circ \operatorname{coev}_X , \qquad \operatorname{tr}_l(f) = \operatorname{ev}_X \circ (1_{X^*} \otimes f) \circ \widetilde{\operatorname{coev}}_X $$ {#eq:rgpv-trace}
$X$'in sağ ve sol **kategorik boyut**u (categorical dimension) $\dim_r X = \operatorname{tr}_r(1_X)$ ve $\dim_l X = \operatorname{tr}_l(1_X)$'tir.
:::

İndis, ipin $f$'nin hangi yanından geri döndüğünü belirtir (@fig:rgpv-traces). Başka kitaplar iki yan için başka adlar kullanır.

::: figure fig:rgpv-traces {fig=f14-rgpv-traces width=0.8}
$f$'nin iki izi. Solda: sağ iz; ip $f$'den geçerek aşağı iner ve sağda $X^*$ olarak geri döner. Sağda: sol iz; ip solda geri döner. İşaretli dönüşler $\widetilde{\operatorname{ev}}_X$ ve $\widetilde{\operatorname{coev}}_X$'tir ve pivotal yapıyı içerirler.
:::

Bir düzlemde hiçbir hamle geri dönen ipi $f$'nin sağ yanından sol yanına getirmez. Bir küre üzerinde ilmek arka taraftan geçebilir.

::: definition def:rgpv-spherical (Küresel kategori)
Bir **küresel kategori** (spherical category), her nesnenin her $f$ endomorfizması için $\operatorname{tr}_l(f) = \operatorname{tr}_r(f)$ olan bir pivotal kategoridir. O zaman $\operatorname{tr} f$ ve $\dim X$ yazarız.
:::

## Simetrik durum

::: theorem thm:rgpv-symmetric-pivotal (Simetrik kategoriler küreseldir)
$\mathcal{C}$ bir kompakt kapalı kategori olsun. Her $X$ nesnesi için şu eşitliği sağlayan tam olarak bir $a_X \colon X \to X^{**}$ morfizması vardır:
$$ \operatorname{ev}_{X^*} \circ (a_X \otimes 1_{X^*}) = \operatorname{ev}_X \circ \sigma_{X, X^*} . $$ {#eq:rgpv-canonical}
Bu morfizmalar bir pivotal yapıdır ve $\mathcal{C}$ bu yapıyla bir küresel kategoridir. İz şudur:
$$ \operatorname{tr} f = \operatorname{ev}_X \circ \sigma_{X, X^*} \circ (f \otimes 1_{X^*}) \circ \operatorname{coev}_X . $$ {#eq:rgpv-symmetric-trace}
:::

::: proof
Plan şudur: $a_X$'i duallerin biricikliğinden elde ederiz. Sonra doğallığı ve @eq:rgpv-pivotal eşitliğini bir değerlendirmeyle bileşke aldıktan sonra test ederiz; orada bunlar simetri hakkında önermelere dönüşür.

*Varlık.* @prop:rgpv-braided-duals gereğince $X$, $\operatorname{ev}_X \circ \sigma_{X, X^*}$ ve $\sigma_{X, X^*} \circ \operatorname{coev}_X$ ile $X^*$'ın bir sol dualidir. $X^{**}$ da öyledir. @prop:rgpv-dual-unique gereğince @eq:rgpv-canonical eşitliğini sağlayan tam olarak bir $a_X$ vardır. Bu bir izomorfizmadır ve
$$ \widetilde{\operatorname{ev}}_X = \operatorname{ev}_X \circ \sigma_{X, X^*} , \qquad \widetilde{\operatorname{coev}}_X = \sigma_{X, X^*} \circ \operatorname{coev}_X . $$ {#eq:rgpv-symmetric-turns}

*Doğallık.* $f \colon X \to Y$ olsun. $f^*$ için @eq:rgpv-slide gereğince, sonra $X$ için @eq:rgpv-canonical ve $\sigma$'nın doğallığı gereğince,
$$ \begin{aligned} \operatorname{ev}_{Y^*} \circ (f^{**} a_X \otimes 1_{Y^*}) &= \operatorname{ev}_{X^*} \circ (a_X \otimes f^*) = \operatorname{ev}_X \circ \sigma_{X, X^*} \circ (1_X \otimes f^*) \\ &= \operatorname{ev}_X \circ (f^* \otimes 1_X) \circ \sigma_{X, Y^*} = \operatorname{ev}_Y \circ (1_{Y^*} \otimes f) \circ \sigma_{X, Y^*} \\ &= \operatorname{ev}_Y \circ \sigma_{Y, Y^*} \circ (f \otimes 1_{Y^*}) = \operatorname{ev}_{Y^*} \circ (a_Y f \otimes 1_{Y^*}) . \end{aligned} $$
@thm:rgpv-dual-adjunction gereğince $k \mapsto \operatorname{ev}_{Y^*} \circ (k \otimes 1_{Y^*})$ birebirdir. Demek ki $f^{**} a_X = a_Y f$ olur.

*Tensör çarpımları.* $Y^* \otimes X^*$ için @eq:rgpv-dual-tensor gereğince $X^{**} \otimes Y^{**}$'ın değerlendirmesi $\operatorname{ev}_{X^*} \circ (1 \otimes \operatorname{ev}_{Y^*} \otimes 1)$'dir. İlk iki çarpanda $a_X \otimes a_Y$'den sonra bu şudur:
$$ (\operatorname{ev}_X \sigma_{X, X^*}) \circ (1_X \otimes \operatorname{ev}_Y \sigma_{Y, Y^*} \otimes 1_{X^*}) \colon X \otimes Y \otimes Y^* \otimes X^* \to I . $$
$a_{X \otimes Y}$'den sonra ise @eq:rgpv-canonical gereğince $\operatorname{ev}_Y \circ (1 \otimes \operatorname{ev}_X \otimes 1) \circ \sigma_{X \otimes Y, Y^* \otimes X^*}$'dır. Doğallık gereğince önce bütün simetrileri yapabiliriz. O zaman her iki morfizma da dört çarpanı $X^* \, X \, Y^* \, Y$ sırasına koyan bir permütasyon ve ardından $\operatorname{ev}_X \otimes \operatorname{ev}_Y$'dir. Permütasyon aynıdır, dolayısıyla @cor:brcr-symmetric-coherence gereğince eşittirler. Önceki gibi, $a_{X \otimes Y} = a_X \otimes a_Y$ olur.

*Küresel.* @eq:rgpv-symmetric-trace formülü, @eq:rgpv-symmetric-turns ile $\operatorname{tr}_r(f)$'nin tanımıdır. $\sigma$'nın doğallığı gereğince $\operatorname{ev}_X \circ (1_{X^*} \otimes f) \circ \sigma_{X, X^*} \circ \operatorname{coev}_X = \operatorname{tr}_l(f)$'ye eşittir.
:::

::: example ex:rgpv-super-trace (Uzaylar ve süper uzaylar)
Takasla birlikte sonlu boyutlu bir uzay için @eq:rgpv-symmetric-trace, $\sum_i e^i(f(e_i))$'dir, yani @prop:tp-trace-contraction içindeki alışılmış $\operatorname{Tr}(f)$ izidir.

$V = V_0 \oplus V_1$, $\dim V_0 = p$ ve $\dim V_1 = q$ olan bir süper vektör uzayı olsun. Bir $f \colon V \to V$ morfizması dereceleri korur, dolayısıyla paritesi çift olan bir $f_0$ kısmı ve paritesi tek olan bir $f_1$ kısmı vardır. $e^i$ fonksiyonelinin derecesi $e_i$'nin derecesidir ve $\sigma(e_i \otimes e^i) = (-1)^{\lvert e_i \rvert} \, e^i \otimes e_i$ olur. Demek ki
$$ \operatorname{tr} f = \operatorname{Tr}(f_0) - \operatorname{Tr}(f_1) , \qquad \dim V = p - q . $$ {#eq:rgpv-super}
$p = q = 1$, $f_0 = 5$ ve $f_1 = 3$ için, $V \neq 0$ olmasına karşın, $\operatorname{tr} f = 2$ ve $\dim V = 0$ elde ederiz.
:::

Boyut bir skalerdir. Vektörleri saymaz. Karakteristik $3$'te $K^3$ uzayının boyutu da $0$'dır.

## İzler için kurallar

::: proposition prop:rgpv-trace-rules (İzler için kurallar)
$\mathcal{C}$ bir pivotal kategori olsun.

1. $f \colon X \to Y$ ve $g \colon Y \to X$ için $\operatorname{tr}_r(g f) = \operatorname{tr}_r(f g)$ ve $\operatorname{tr}_l(g f) = \operatorname{tr}_l(f g)$ olur.
2. $\mathcal{C}$ ayrıca $\operatorname{End}(I) = K$ olan, $K$ üzerinde bir doğrusal monoidal kategori olsun ya da $\mathcal{C}$ küresel olsun. $f \colon X \to X$ ve $g \colon Y \to Y$ için $\operatorname{tr}_r(f \otimes g) = \operatorname{tr}_r(f) \operatorname{tr}_r(g)$ ve $\operatorname{tr}_l(f \otimes g) = \operatorname{tr}_l(f) \operatorname{tr}_l(g)$ olur. Demek ki küresel durumda $\dim(X \otimes Y) = \dim X \cdot \dim Y$ olur.
:::

::: proof
*Madde 1.* $g$ ve $f$'yi ilmeğin çevresinde bir kez kaydırırız. @eq:rgpv-slide gereğince $(f \otimes 1_{X^*}) \circ \operatorname{coev}_X = (1_Y \otimes f^*) \circ \operatorname{coev}_Y$ olur. $a$'nın doğallığı ve $g^*$ için @eq:rgpv-slide gereğince
$$ \widetilde{\operatorname{ev}}_X \circ (g \otimes 1_{X^*}) = \operatorname{ev}_{X^*} \circ (g^{**} a_Y \otimes 1_{X^*}) = \operatorname{ev}_{Y^*} \circ (a_Y \otimes g^*) = \widetilde{\operatorname{ev}}_Y \circ (1_Y \otimes g^*) . $$ {#eq:rgpv-slide-back}
$g^* f^* = (f g)^*$ olduğundan şunu elde ederiz:
$$ \operatorname{tr}_r(g f) = \widetilde{\operatorname{ev}}_Y \circ (1_Y \otimes g^* f^*) \circ \operatorname{coev}_Y = \widetilde{\operatorname{ev}}_Y \circ (f g \otimes 1_{Y^*}) \circ \operatorname{coev}_Y = \operatorname{tr}_r(f g) , $$
burada ikinci adım, $f g$ için @eq:rgpv-slide eşitliğidir. Sol iz için aynı argüman, $\operatorname{ev}_X \circ (1_{X^*} \otimes g) = \operatorname{ev}_Y \circ (g^* \otimes 1_Y)$ eşitliğini ve $a$'nın doğallığından çıkan $(1_{X^*} \otimes f) \circ \widetilde{\operatorname{coev}}_X = (f^* \otimes 1_Y) \circ \widetilde{\operatorname{coev}}_Y$ eşitliğini kullanır.

*Madde 2.* @eq:rgpv-dual-tensor ve @eq:rgpv-pivotal gereğince $X \otimes Y$'nin dönüşleri iç içedir ve $X$ dışarıdadır:
$$ \operatorname{coev}_{X \otimes Y} = (1_X \otimes \operatorname{coev}_Y \otimes 1_{X^*}) \circ \operatorname{coev}_X , \qquad \widetilde{\operatorname{ev}}_{X \otimes Y} = \widetilde{\operatorname{ev}}_X \circ (1_X \otimes \widetilde{\operatorname{ev}}_Y \otimes 1_{X^*}) . $$
Demek ki $g$'nin ilmeği $f$'nin ilmeğinin içindedir (@fig:rgpv-trace-tensor). $s = \operatorname{tr}_r(g)$ skaleriyle bu şudur:
$$ \operatorname{tr}_r(f \otimes g) = \widetilde{\operatorname{ev}}_X \circ (f \otimes s \otimes 1_{X^*}) \circ \operatorname{coev}_X = \operatorname{tr}_r(f \otimes s) , $$
burada $f \otimes s$ bir $X \to X$ morfizmasıdır. $\mathcal{C}$ doğrusalsa ve $c \in K$ için $s = c \cdot 1_I$ ise $f \otimes s = c f$ olur ve sonuç $c \operatorname{tr}_r(f)$'dir. $\mathcal{C}$ küreselse $\operatorname{tr}_r(f \otimes s) = \operatorname{tr}_l(f \otimes s)$ olur. Sol izde $s$ bütün ilmeğin sağında durur, dolayısıyla bu $\operatorname{tr}_l(f) \, s = \operatorname{tr}_r(f) \, s$'dir. $\operatorname{tr}_l(f \otimes g)$ için içteki ilmek $f$'nin ilmeğidir ve argümanın ayna görüntüsü uygulanır.
:::

::: figure fig:rgpv-trace-tensor {fig=f14-rgpv-trace-tensor width=0.95}
$f \otimes g$'nin izi. Solda: iç içe iki ilmek üzerinde iki kutu. Ortada: içteki ilmek, $X$ ve $X^*$ iplerinin arasında duran $\operatorname{tr}(g)$ skalerine büzülür. Sağda: skaler $f$'nin ilmeğinin yanında durur. Bu adım bir pivotal yapıdan daha fazlasını gerektirir.
:::

@pit:strd-scalar gereğince bir skaler genel olarak bir ipin öbür yanına geçmez, dolayısıyla son adım için bir pivotal yapı yeterli değildir.

## Boyut olarak karakterler

::: proposition prop:rgpv-pivotal-graded (Dereceli uzaylar üzerinde pivotal yapılar)
$G$ bir grup ve $\mathcal{C}$, $\mathsf{Vect}_K(G)$'nin sonlu boyutlu nesnelerinin kategorisi olsun. $\mathcal{C}$ üzerindeki pivotal yapılar $d \colon G \to K^\times$ homomorfizmalarına karşılık gelir. $d$ için ve $V$'nin, $V_g$'ye kısıtlanışı $f_g$ olan bir $f$ endomorfizması için
$$ \operatorname{tr}_r(f) = \sum_{g \in G} d(g) \operatorname{Tr}(f_g) , \qquad \operatorname{tr}_l(f) = \sum_{g \in G} d(g)^{-1} \operatorname{Tr}(f_g) . $$ {#eq:rgpv-graded-trace}
Demek ki $g$ derecesindeki doğrunun boyutları $d(g)$ ve $d(g)^{-1}$'dir ve kategori ancak ve ancak bütün $g \in G$ için $d(g)^2 = 1$ ise küreseldir.
:::

::: proof
$V^*$ duali dual uzaydır; burada $V_g$ dışında $0$ olan bir fonksiyonelin derecesi $g^{-1}$'dir. $\iota_V \colon V \to V^{**}$, $\iota_V(v)(f) = f(v)$ değerlendirme dönüşümü olsun. Dereceleri korur, doğaldır ve $\iota_{V \otimes W} = \iota_V \otimes \iota_W$ olur. Demek ki $\iota$ bir pivotal yapıdır ve her başka pivotal yapı, $\theta_{V \otimes W} = \theta_V \otimes \theta_W$ sağlayan bir $\theta \colon 1 \Rightarrow 1$ doğal izomorfizmasıyla $a = \iota \circ \theta$ biçimindedir.

$K_g$ doğrusu üzerinde $\theta$ dönüşümü bir $d(g) \in K^\times$ ile çarpmadır. Her $v \in V_g$, bir $K_g \to V$ morfizmasının görüntüsündedir, dolayısıyla doğallık gereğince $\theta_V$, $V_g$ üzerinde $d(g)$ ile çarpmadır. O zaman $\theta_{V \otimes W} = \theta_V \otimes \theta_W$ ancak ve ancak bütün $g, h \in G$ için $d(gh) = d(g) d(h)$ ise geçerlidir. Tersine her $d$ homomorfizması böyle bir $\theta$ verir.

$e_1, \dots, e_n$, $V$'nin $V_{g_1}, \dots, V_{g_n}$ elemanlarından oluşan bir tabanı olsun. @eq:rgpv-other-turns gereğince $\widetilde{\operatorname{ev}}(e_i \otimes e^j)$, $i = j$ için $d(g_i)$, değilse $0$'dır ve $\widetilde{\operatorname{coev}}(1) = \sum_i d(g_i)^{-1} \, e^i \otimes e_i$ olur. Bu, @eq:rgpv-graded-trace eşitliklerini verir. Bütün $g$ için $d(g)^2 = 1$ ise iki iz aynıdır. Aynıysalar doğrular $d(g) = d(g)^{-1}$ verir.
:::

::: example ex:rgpv-not-spherical (Küresel olmayan bir kategori)
$G = \mathbb{Z}/3$ olsun ve $\zeta \neq 1$, $K$ içinde bir birim küpkök olsun. $d(k) = \zeta^k$ ile, $1$ derecesindeki doğru için $\dim_r = \zeta$ ve $\dim_l = \zeta^2$ olur. $K = \mathbb{F}_7$ içinde $\zeta = 2$ alabiliriz. O zaman iki boyut $2$ ve $4$'tür ve çarpımları $1$'dir. $d = 1$ ile aynı monoidal kategori küreseldir. Demek ki küresel olmak pivotal yapının bir özelliğidir.
:::

::: check chk:rgpv-trace
1. @ex:rgpv-not-spherical içinde $V = K_0 \oplus K_1 \oplus K_2$ için $\dim_r V$ ve $\dim_l V$'yi hesaplayın.
2. $\mathbb{Z}/2$ üzerindeki hangi $d$ homomorfizması bir süper vektör uzayının $p - q$ boyutunu verir?
3. $X$ ve $Y$, bir pivotal kategorinin, $X \cong Y$ olan nesneleri olsun. Neden $\dim_r X = \dim_r Y$ olur?
:::
