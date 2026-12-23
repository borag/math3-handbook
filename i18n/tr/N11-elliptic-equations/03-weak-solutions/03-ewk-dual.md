---
title: "Dual uzaydaki veriler"
source: content/N11-elliptic-equations/03-weak-solutions/03-ewk-dual.md
source_hash: "edbddfa7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hangi sağ taraflara izin vardır

@def:ewk-weak-solution içinde sağ taraf, $H_0^1(U)$ üzerinde sınırlı bir $\ell$ doğrusal fonksiyonelidir. Bu, anlamı olan en geniş sınıftır: $u \in H^1(U)$ ise $v \mapsto a(u, v)$, @eq:ewk-bounded gereğince böyle bir fonksiyoneldir. Demek ki $L$, $H^1(U)$'yu $H_0^1(U)$'nun dual uzayının içine gönderir.

::: definition def:ewk-dual ($H_0^1$'in dual uzayı)
$H^{-1}(U)$ **negatif mertebeli Sobolev uzayı** (negative Sobolev space), $H_0^1(U)$'nun şu normla birlikte dual uzayıdır:
$$ \lVert \ell \rVert_{H^{-1}(U)} = \sup \big\{ \ell(v) : v \in H_0^1(U), \ \lVert v \rVert_{H^1(U)} \le 1 \big\} . $$
:::

Bu uzayın elemanları neye benzer?

::: proposition prop:ewk-dual ($H^{-1}$'in elemanları)
1. $f_0 \in L^2(U)$ ve $F \in L^2(U; \mathbb{R}^n)$ olsun. O zaman
$$ \ell(v) = \int_U (f_0 v + F \cdot \nabla v) \, dx $$ {#eq:ewk-dual}
$H^{-1}(U)$'dadır ve $\lVert \ell \rVert_{H^{-1}(U)}^2 \le \lVert f_0 \rVert^2 + \lVert F \rVert^2$'dir. $\ell = f_0 - \operatorname{div} F$ yazarız.
2. Her $\ell \in H^{-1}(U)$, bir $f_0$ ve bir $F$ için bu biçimdedir ve normlar eşittir.
3. $U$ sınırlıysa her $\ell \in H^{-1}(U)$, $f_0 = 0$ ile bu biçimdedir.
:::

::: proof
*Madde 1*, $L^2(U; \mathbb{R}^{n+1})$'deki Cauchy-Schwarz eşitsizliğidir.

*Madde 2.* $H_0^1(U)$ Hilbert uzayındaki Riesz-Fréchet teoremi (@thm:hilb-riesz-frechet) gereğince $\ell(v) = \int_U (w v + \nabla w \cdot \nabla v) \, dx$ ve $\lVert w \rVert_{H^1(U)} = \lVert \ell \rVert_{H^{-1}(U)}$ olan bir $w \in H_0^1(U)$ vardır. $f_0 = w$ ve $F = \nabla w$ alın.

*Madde 3.* Bu, başka bir iç çarpımla aynı ispattır. @exr:ewk-dual onu ister.
:::

$f_0 - \operatorname{div} F$ adı, pürüzsüz $F$ için geçerli olan kuralla uyuşur: o zaman $v$ test fonksiyonları için $\int_U F \cdot \nabla v \, dx = -\int_U (\operatorname{div} F) \, v \, dx$'tir. $(f_0, F)$ ikilisi biricik değildir. Örneğin $U$ sınırlıysa $F$'ye herhangi bir sabit vektör eklenebilir.

::: example ex:ewk-surface-charge (Bir yüzey üzerindeki yük)
$U_1$, $U_1 \Subset U$ olan bir Lipschitz bölgesi, $\Gamma = \partial U_1$ ve $\sigma \in L^2(\Gamma)$ olsun. Şu fonksiyonel
$$ \ell(v) = \int_\Gamma \sigma \, v \, dS $$ {#eq:ewk-charge}
$H^{-1}(U)$'dadır, çünkü @thm:esb-trace gereğince $|\ell(v)| \le \lVert \sigma \rVert_{L^2(\Gamma)} \lVert Tv \rVert_{L^2(\Gamma)} \le C \lVert v \rVert_{H^1(U)}$'dur. Ama $\sigma = 0$ olmadıkça hiçbir $f \in L^2(U)$, $\ell$'yi vermez: $\Gamma$ dışındaki test fonksiyonları, hemen her yerde $f = 0$ olduğunu gösterir. $u$, $\Gamma$'nın iki yanında da pürüzsüzse ve $-\Delta u = \ell$'yi çözüyorsa @eq:ewk-jump şunu verir:
$$ \nabla u_1 \cdot \nu - \nabla u_2 \cdot \nu = \sigma \qquad \text{şunun üzerinde: } \Gamma . $$ {#eq:ewk-charge-jump}
Demek ki bir yüzey yükü potansiyelde bir köşe oluşturur. $B_2 \subset \mathbb{R}^3$ yuvarındaki birim küre ve $\sigma = 1$ için, $\partial B_2$ üzerinde $u = 0$ olan çözüm, kürenin içinde $u = \frac12$, dışında $u = \frac{1}{|x|} - \frac12$'dir. Eğim $0$'dan $-1$'e sıçrar (@fig:ewk-dual).
:::

::: figure fig:ewk-dual {fig=n11-ewk-dual width=0.95}
(a) Yarıçapı $2$ olan topraklanmış kürenin içinde, yük yoğunluğu $\sigma = 1$ olan birim küre, kesit olarak. Oklar $-\nabla u$'yu gösterir; bu, içeride $0$'dır. (b) Bir yarıçap boyunca $u$ potansiyeli ve $r = 1$'deki köşesi. (c) $-\sigma$ kadar sıçrayan $u_r$ eğimi.
:::

Tek bir noktadaki yük, $n \ge 2$ için fazladır. @exr:esb-point-capacity gereğince $v_j(0) = 1$ ve $\lVert v_j \rVert_{H^1} \to 0$ olan $v_j$ test fonksiyonları vardır, dolayısıyla $v \mapsto v(0)$ sınırlı değildir. $n = 1$ için sınırlıdır (@exr:esb-product).

## Gereğinden çok özdeşleştirmeyin

Bir Hilbert uzayı, Riesz-Fréchet teoremiyle, dual uzayıyla özdeşleştirilebilir. Burada iki Hilbert uzayımız var ve bunu yalnızca biri için yapabiliriz.

$L^2(U)$'yu her zaman dual uzayıyla özdeşleştiririz: $f$, $v \mapsto \int_U fv \, dx$ fonksiyonelidir. Bu seçimle
$$ H_0^1(U) \subset L^2(U) \subset H^{-1}(U) . $$ {#eq:ewk-triple}
İkinci içerme birebirdir, çünkü test fonksiyonları $L^2(U)$'da yoğundur. $w \in H_0^1(U)$'yu ayrıca $v \mapsto \int_U (wv + \nabla w \cdot \nabla v) \, dx$ fonksiyoneliyle özdeşleştirseydik $w$ aynı anda iki fonksiyonelin yerini tutardı: kendisinin ve $w - \Delta w$'nun.

::: pitfall pit:ewk-identify (Riesz burada bir operatördür)
$H_0^1(U)$'dan $H^{-1}(U)$'ya Riesz izomorfizması zararsız bir ad değişikliği değildir. $w \mapsto w - \Delta w$ diferansiyel operatörüdür ve tersi bir sınır değer problemini çözer.
:::

::: check chk:ewk-dual
1. $U = (-1, 1)$ ve $\ell(v) = v(0)$ olsun. $\ell(v) = \int_{-1}^1 F v' \, dx$ olan bir $F$ bulun ve $-u'' = \ell$'yi $u(\pm 1) = 0$ ile çözün.
2. $\ell(v) = \int |x|^{-a} v \, dx$'in her $v \in H_0^1(-1, 1)$ için yakınsaması gerekiyorsa, $n = 1$ için $|x|^{-a}$ fonksiyonu hangi $a$ sayıları için $H^{-1}(B_1)$'dedir?
3. $U$ sınırlı olmak üzere $u \in H_0^1(U)$ olsun. $\lVert \nabla u \rVert^2 \le \lVert \Delta u \rVert_{H^{-1}(U)} \lVert u \rVert_{H^1(U)}$ olduğunu gösterin.
:::
