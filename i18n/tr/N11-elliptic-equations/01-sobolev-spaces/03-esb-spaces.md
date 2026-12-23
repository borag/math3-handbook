---
title: "Uzaylar"
source: content/N11-elliptic-equations/01-sobolev-spaces/03-esb-spaces.md
source_hash: "f9d9a777"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım ve tamlık

::: definition def:esb-sobolev-space (Sobolev uzayları)
$k \ge 0$ bir tam sayı ve $1 \le p \le \infty$ olsun.

1. $W^{k,p}(U)$ ile gösterilen, $U$ **açık küme üzerinde Sobolev uzayı** (Sobolev space on an open set), bütün $|\alpha| \le k$ için $\partial^\alpha u \in L^p(U)$ zayıf türevleri olan bütün $u \in L^p(U)$'ların kümesidir. Normu şudur:
$$ \lVert u \rVert_{W^{k,p}(U)} = \Big( \sum_{|\alpha| \le k} \lVert \partial^\alpha u \rVert_{L^p(U)}^p \Big)^{1/p} , $$ {#eq:esb-norm}
$p = \infty$ için ise $\lVert \partial^\alpha u \rVert_{L^\infty(U)}$ normlarının maksimumudur. $\sum_{|\alpha| \le k} \int_U \partial^\alpha u \, \partial^\alpha v \, dx$ iç çarpımıyla birlikte $H^k(U) = W^{k,2}(U)$ yazarız.
2. $p < \infty$ için **sınır değerleri sıfır olan Sobolev uzayı** (Sobolev space with zero boundary values) $W_0^{k,p}(U)$, $C_c^\infty(U)$'nun $W^{k,p}(U)$ içindeki kapanışıdır. $H_0^k(U) = W_0^{k,2}(U)$ yazarız.
:::

1\. madde gereğince zayıf türev var olmalı ve $L^p$'de olmalıdır. Elemanlar, hemen her yerde aynı olan fonksiyonların sınıflarıdır ve “$u$ süreklidir” sözü, sınıfın bir fonksiyonunun sürekli olduğu anlamına gelir. $W_0^{k,p}$'nin adı bir sözdür. $k = 1$ için bu sözü @thm:esb-trace-kernel tutar.

::: theorem thm:esb-complete (Sobolev uzayları tamdır)
1. $1 \le p \le \infty$ için $W^{k,p}(U)$ uzayı bir Banach uzayıdır ve $H^k(U)$ bir Hilbert uzayıdır.
2. $1 \le p < \infty$ için $W^{k,p}(U)$ uzayı ayrılabilirdir.
3. $1 < p < \infty$ için $W^{k,p}(U)$ uzayı refleksiftir.

Aynısı, $p < \infty$ iken, $W_0^{k,p}(U)$ kapalı alt uzayı için de geçerlidir.
:::

::: proof
Plan: $u$'nun türevlerini yan yana sıralayın; böylece $W^{k,p}(U)$ bir $L^p$ uzayının kapalı bir alt uzayı olur.

*Alt uzay.* $N$, $|\alpha| \le k$ olan $\alpha$ çoklu indislerinin sayısı ve $\tilde U$, her birinin üzerinde Lebesgue ölçüsüyle, $U$'nun $N$ ayrık kopyasının birleşimi olsun. $L^p(\tilde U)$'nun bir elemanı, $L^p(U)$'daki fonksiyonların bir $(g_\alpha)$ ailesidir. $W^{k,p}(U)$'dan $L^p(\tilde U)$'ya giden $Ju = (\partial^\alpha u)_{|\alpha| \le k}$ dönüşümü doğrusaldır ve normu korur.

*Görüntüsü kapalıdır.* $L^p(\tilde U)$'da $Ju_j \to (g_\alpha)$ olsun, yani her $\alpha$ için $L^p(U)$'da $\partial^\alpha u_j \to g_\alpha$ olsun. Bir $\varphi$ test fonksiyonu için Hölder eşitsizliği
$$ \int_U u_j \, \partial^\alpha \varphi \, dx = (-1)^{|\alpha|} \int_U \partial^\alpha u_j \, \varphi \, dx , $$
eşitliğinde limite izin verir ve sonuç $\int_U g_0 \, \partial^\alpha \varphi \, dx = (-1)^{|\alpha|} \int_U g_\alpha \varphi \, dx$'tir. Demek ki bütün $|\alpha| \le k$ için $g_\alpha = \partial^\alpha g_0$'dır. Buradan $g_0 \in W^{k,p}(U)$ ve $(g_\alpha) = Jg_0$'dır.

*Sonuçlar.* $L^p(\tilde U)$ tamdır (@thm:lsp-riesz-fischer) ve tam bir uzayın kapalı bir alt uzayı tamdır. $p < \infty$ için, köşeleri rasyonel kutular üzerindeki rasyonel değerli basamak fonksiyonları $L^p(\tilde U)$'nun ayrılabilir olduğunu gösterir (@thm:lsp-dense) ve ayrılabilir bir metrik uzayın her alt kümesi ayrılabilirdir. $1 < p < \infty$ için $L^p(\tilde U)$ uzayı refleksiftir (@prop:refl-ellp), kapalı alt uzayları da öyledir (@thm:refl-subspace). $H^k(U)$'nun normu iç çarpımdan gelir. Aynı gerekçeler $W^{k,p}(U)$'nun kapalı alt uzaylarına uygulanır.
:::

Tanımın nedeni ikinci adımdır. Zayıf türev $L^p$'deki limitler altında anlamını korur, klasik türev ise korumaz. Adım bundan da azını kullanır: $u_j$ ve $\partial^\alpha u_j$'nin zayıf limitleri yeterdi. Bunu tekrar tekrar kullanırız: *$H^1(U)$'daki sınırlı bir dizinin, $H^1(U)$'da zayıf yakınsayan bir alt dizisi vardır* (@thm:wtop-reflexive-ball).

::: remark rem:esb-whole-space (N8'in uzayları)
$U = \mathbb{R}^n$ için @def:esb-sobolev-space tanımının $H^k(\mathbb{R}^n)$ uzayı, @prop:tdis-sobolev-integer gereğince @def:tdis-sobolev tanımının uzayıdır. İki norm kullanılmaktadır. Plancherel teoremi gereğince
$$ \lVert u \rVert_{W^{1,2}(\mathbb{R}^n)}^2 = \int_{\mathbb{R}^n} (1 + 4\pi^2 |\xi|^2) \, |\hat u(\xi)|^2 \, d\xi , $$ {#eq:esb-plancherel}
N8'de ise ağırlık $1 + |\xi|^2$'dir. Demek ki N11'in normu, N8'in normu ile N8'in normunun $2\pi$ katı arasındadır. Bu kitapta norm @eq:esb-norm normudur.
:::

## Hangi kuvvetler uzaydadır

Tek bir kötü noktası olan fonksiyonlar, $W^{1,p}$ hakkındaki her önermenin ilk testidir.

::: proposition prop:esb-powers ($|x|$'in kuvvetleri)
$a \ne 0$ gerçek bir sayı ve $1 \le p < \infty$ olsun. $u(x) = |x|^{-a}$ fonksiyonunun $W^{1,p}(B_1)$'de olması, ancak ve ancak $(a + 1) p < n$ ise geçerlidir. O zaman $\nabla u = -a |x|^{-a-2} x$'tir.
:::

::: proof
$x \ne 0$ için gradyan $g(x) = -a |x|^{-a-2} x$'tir ve $|g| = |a| \, |x|^{-(a+1)}$'dir. @prop:cvar-power-integrable gereğince $g \in L^p(B_1)$ olması, ancak ve ancak $(a + 1) p < n$ ise geçerlidir ve o zaman $u \in L^p(B_1)$ de olur.

*Gereklilik.* $u \in W^{1,p}(B_1)$ olsun. $0$'ın yakınında $0$ olan test fonksiyonlarıyla, hemen her yerde $\nabla u = g$ olduğunu görürüz. Demek ki $g \in L^p(B_1)$'dir.

*Yeterlilik.* $(a + 1) p < n$, dolayısıyla $a + 1 < n$ olsun. Bir $\varphi$ test fonksiyonu ve $0 < \varepsilon < 1$ için $B_\varepsilon$'un dışında diverjans teoremi şunu verir:
$$ \int_{|x| > \varepsilon} u \, \partial_i \varphi \, dx = -\int_{|x| > \varepsilon} g_i \varphi \, dx - \int_{|x| = \varepsilon} u \varphi \, \frac{x_i}{|x|} \, dS . $$
Son integral en çok $n \omega_n \varepsilon^{n-1} \cdot \varepsilon^{-a} \max |\varphi|$'dir ve $n - 1 - a > 0$'dır. $\varepsilon \to 0$ için @eq:esb-weak-derivative eşitliğini elde ederiz.
:::

@fig:esb-powers $n = 3$ için $(a, p)$ çiftlerinin bölgesini gösteriyor.

::: figure fig:esb-powers {fig=n11-esb-powers width=0.7}
$n = 3$ iken $|x|^{-a}$'nın $W^{1,p}(B_1)$'de olduğu $(a, p)$ çiftleri, boyalı: $(a + 1) p < 3$. Kesikli eğri $ap = 3$'tür; bu, $L^p(B_1)$ için sınırdır. İki eğrinin arasında fonksiyon $L^p$'dedir, gradyanı ise değildir. $p = 2$ ile $a = 0.4$ ve $a = 0.6$ için olan noktalar farklı taraflardadır.
:::

::: example ex:esb-energy (Değeri sonsuz, enerjisi sonlu)
$n = 3$ ve $p = 2$ için koşul $a < \frac12$'dir. $0 < a < \frac12$ için $|x|^{-a}$ fonksiyonu $0$'da sonsuzdur ve şu geçerlidir:
$$ \int_{B_1} |\nabla u|^2 \, dx = 4\pi \int_0^1 a^2 r^{-2a-2} \, r^2 \, dr = \frac{4\pi a^2}{1 - 2a} . $$ {#eq:esb-power-energy}
$a = 0.4$ için bu $10.05$'tir. $a = \frac12$ için integral sonsuzdur.
:::

Yoğun bir kümenin $q_1, q_2, \dots$ noktalarının çevresinde böyle bir fonksiyonun küçük kopyalarıyla daha kötüsünü elde ederiz: $\sum_j 2^{-j} |x - q_j|^{-a}$, $H^1(B_1)$'dedir ve her açık alt küme üzerinde sınırsızdır. Düzlemde hiçbir $a > 0$ kuvvetinin enerjisi sonlu değildir, ama daha yavaş bir büyüme olanaklıdır.

::: example ex:esb-loglog (Düzlem)
$n = 2$ ve $B_1$ üzerinde $u(x) = \log \log \frac{e}{|x|}$ olsun. Bu, $0$'da $\infty$'a gider ve $|x| = 1$ için $u = 0$'dır. $s = \log \frac er$ ile $u_r = -\frac{1}{r s}$ elde ederiz ve şu geçerlidir:
$$ \int_{B_1} |\nabla u|^2 \, dx = 2\pi \int_0^1 \frac{r \, dr}{r^2 \log^2 \frac er} = 2\pi \int_1^\infty \frac{ds}{s^2} = 2\pi . $$
Fonksiyon o denli yavaş büyür ki $\varepsilon u(\varepsilon) \to 0$ olur ve @prop:esb-powers önermesindeki $\varepsilon \to 0$ için akıl yürütme yine işler. Demek ki $u \in H^1(B_1)$'dir. @fig:esb-loglog $u$'yu ve küçük disklerdeki enerjisini gösteriyor.
:::

::: figure fig:esb-loglog {fig=n11-esb-loglog width=0.95}
(a) $0 < r \le 1$ için $\log\log \frac er$ fonksiyonu. Sınırsızdır, ama $r = 10^{-6}$'da yalnızca $2.7$'dir. (b) $r$ yarıçaplı diskin içindeki enerjisi; bu, $\frac{2\pi}{\log(e/r)}$'dir. $r \to 0$ iken yavaşça $0$'a yakınsar.
:::

::: check chk:esb-spaces
1. $|x|$ hangi $p$'ler için $W^{1,p}(B_1)$'dedir? $n = 3$ için $W^{2,1}(B_1)$'de midir?
2. $n = 3$ için $|x|^{-a}$ hangi $a > 0$'lar için $W^{2,1}(B_1)$'dedir? İkinci türevlerin birinciler gibi davrandığını varsayın.
3. $L^2(U)$'da $u_j \to u$ ve bütün $j$'ler için $\lVert \nabla u_j \rVert_{L^2(U)} \le 1$ olsun. $u \in H^1(U)$ olduğunu gösterin.
:::
