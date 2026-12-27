---
title: "Alıştırmalar"
source: content/N13-harmonic-analysis/11-restriction/exercises.md
source_hash: "b13fe715"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hrs-end-points {level=1}
Stein-Tomas teoreminin $p = \frac{2(n+1)}{n+3}$ uç noktasını ve onun eşlenik üssünü $n = 5$ ve $n = 7$ için verin.
:::

::: exercise exr:hrs-cap {level=1}
$n = 3$ ve $S_\delta$, birim kürenin $|\xi - e_3| \le \delta$, $0 < \delta \le 1$ olan takkesi olsun. $\sigma(S_\delta) = \pi\delta^2$ olduğunu ve takke üzerinde $1 - \xi_3 \le \frac{\delta^2}{2}$ olduğunu gösterin. Kısım 11.3'ün $|x'| \le \frac{1}{12\delta}$, $|x_3| \le \frac{1}{6\delta^2}$ tüpünün hacmini hesaplayın.
:::

::: exercise exr:hrs-radius {level=1}
$C$, birim küre için @eq:hrs-restriction içindeki en iyi sabit olsun. $\sigma_r$, $|\xi| = r$ küresinin yüzey ölçüsü olsun. $\sigma_r$ için en iyi sabitin $r^{(n-1)/q - n/p'} \, C$ olduğunu gösterin. $q = 2$ ise bu sabit hangi $p$ için $r$'ye bağlı değildir?
:::

::: exercise exr:hrs-antipodes {level=1}
$|k| = 5$ üzerindeki $12$ tam sayı noktasının, $k + l = 0$ olan bütün $\{k, l\}$ çiftlerini yazın. Bütün katsayılar $1$ ise $m = (8, 4)$ için ve $m = (8, 6)$ için $b_m$'yi bulun.
:::

::: exercise exr:hrs-hyperplane {level=2}
@prop:hrs-hyperplane önermesini ispatlayın.
:::

::: exercise exr:hrs-tt-star {level=2}
@lem:hrs-tt-star lemmasını ispatlayın.
:::

::: exercise exr:hrs-constant {level=2}
$n \ge 2$ olsun. @eq:hos-sphere formülünü kullanarak, birim küre üzerindeki $1$ sabitinin $E1$ genişletilmişinin ancak ve ancak $q > \frac{2n}{n-1}$ ise $L^q(\mathbb{R}^n)$'de olduğunu gösterin.
:::

::: exercise exr:hrs-knapp {level=2}
@prop:hrs-knapp önermesini ispatlayın. $\hat f$'nin, biri teğet yönlerde $\delta$ ölçeğinde, biri de normal yönünde $\delta^2$ ölçeğinde olan tümseklerin çarpımı olduğu bir $f$ fonksiyonu kullanın.
:::

::: exercise exr:hrs-scaling {level=2}
$q \in [1, \infty)$ olsun ve bütün $f \in \mathcal{S}(\mathbb{R}^n)$ için $\lVert u \rVert_{L^q(\mathbb{R}^{n+1})} \le C \lVert f \rVert_2$ olduğunu varsayalım; burada $u$, $\partial_t u = i\Delta u$'nun $u(\cdot, 0) = f$ olan çözümüdür. $q = \frac{2(n+2)}{n}$ olduğunu gösterin.
:::

::: exercise exr:hrs-gaussian {level=3}
$n = 1$ ve $\alpha \in \mathbb{C}$, $\operatorname{Re} \alpha > 0$ ile $f(x) = e^{-\alpha x^2}$ olsun. $C = 1$ ile @eq:hrs-strichartz eşitsizliğinin iki tarafını hesaplayın ve oranlarının böyle her $\alpha$ için $12^{-1/12}$ olduğunu gösterin.
:::

::: exercise exr:hrs-paraboloid {level=3}
$S = \{(\xi, -2\pi|\xi|^2) : \xi \in \mathbb{R}^n\}$ olsun. $S$'nin $|\xi| \le 1$ olan parçası için $\mathbb{R}^{n+1}$'de @thm:hrs-stein-tomas teoremini kullanarak @thm:hrs-strichartz teoreminin ikinci bir ispatını verin.
:::

::: exercise exr:hrs-cone {level=3}
$S = \{\xi \in \mathbb{R}^3 : \xi_3 = |(\xi_1, \xi_2)|, \ 1 < \xi_3 < 2\}$, bir koninin bir parçası olsun ve $\psi \ge 0$ pürüzsüz, $S$'de kompakt destekli ve özdeş olarak $0$ olmayan bir fonksiyon olmak üzere $\mu = \psi\sigma$ olsun. $|\hat\mu(\xi)| \le C(1 + |\xi|)^{-1/2}$ olduğunu gösterin. @thm:hrs-stein-tomas teoreminin ispatı hangi $p$'ler için $L^p(\mathbb{R}^3)$'ten $L^2(\mu)$'ye bir sınır verir?
:::

::: exercise exr:hrs-equal {level=3}
$\Lambda$, $0$ merkezli ve $\rho > 0$ yarıçaplı bir çember üzerindeki bütün tam sayı noktalarının kümesi olsun. $N$ bunların sayısı olsun ve $N \ge 2$ olduğunu varsayalım. $P = \sum_{k \in \Lambda} e^{2\pi i k \cdot x}$ için $\lVert P \rVert_4^4 = 3N^2 - 3N$ olduğunu gösterin. Merkezi, $2z \notin \mathbb{Z}^2$ olan bir $z$ noktası olan bir çember için ne değişir?
:::

::: exercise exr:hrs-critical {level=3}
$n \ge 2$, $a \ge 0$ ve $1 \le p < 2$ olsun ve bütün $f \in \mathcal{S}(\mathbb{R}^n)$ için $\lVert B_1^a f \rVert_p \le C \lVert f \rVert_p$ olduğunu varsayalım. $K_a \in L^p$ olduğunu ve $a > \frac np - \frac{n+1}{2}$ olduğunu gösterin. İkinci iddia için $\int_{|x| > \varepsilon R} |K_a|^2 \, dx$'i, $m_a$'nın mertebesi $M > a + \frac12$ olan farklarıyla alttan sınırlayın.
:::

::: exercise exr:hrs-foschi {level=4 source=foschi2007}
$n = 1$ için $12^{-1/12}$'nin ve $n = 2$ için $2^{-1/2}$'nin @eq:hrs-strichartz içindeki en iyi sabitler olduğunu gösterin. $u^3$'ü ya da $u^2$'yi frekanslar üzerinden bir integral olarak yazın. Sonra uzayda ve zamanda Plancherel teoremini kullanın.
:::

::: exercise exr:hrs-carleson-sjolin {level=4 source=carlesonsjolin1972}
$n = 2$ olsun. Carleson ve Sjölin'in ispatladığı gibi, $B_1^a$'nın her $a > 0$ için $L^4(\mathbb{R}^2)$ üzerinde sınırlı olduğunu varsayalım. $B_1^a$'nın bütün $1 \le p \le \infty$ ve $a > \max(a(p), 0)$ için $L^p(\mathbb{R}^2)$ üzerinde sınırlı olduğunu gösterin.
:::

::: exercise exr:hrs-compute {level=2 compute=true}
$1 \le M \le 10^4$ için $N(M)$, $|k|^2 = M$ çemberi üzerindeki tam sayı noktalarının sayısı olsun. Bütün bu çemberler için, bütün katsayılar $1$'e eşitken, $\lVert P \rVert_4^4 / \lVert P \rVert_2^4$'ü hesaplayın ve $3 - \frac3N$ ile karşılaştırın. En büyük değer nedir ve hangi $M$ için ortaya çıkar? Başka katsayılar bu çemberlerden birinde daha büyük bir değer verebilir mi?
:::

::: exercise exr:hrs-lean {level=2 lean=true}
$\mathbb{R}^2$'de yarıçapları aynı olan iki farklı çemberin en çok iki ortak noktası olduğunu Lean'de gösterin. Şu biçimi kullanın: $k$ ve $l$ her iki çemberin de üzerindeyse ve $k \ne l$ ise her ortak nokta ya $k$ ya da $l$'dir. Sonra @ex:hrs-circle-five içindeki $396$ sayısını `decide` ile hesaplayın.
:::

::: lean exr:hrs-lean
:::

## Konuşalım

- $\hat f$'nin bir küreye kısıtlaması, bir $p > 1$ ile $f \in L^p$ için anlamlıdır, ama bir hiperdüzlem için anlamlı değildir. İki yüzey için farklı olan nedir? Önce yüzeyin küçük bir parçası için sözcüklerle, sonra ispatta anlatın.
- @thm:hrs-plane ve @thm:hrs-zygmund teoremlerinin ispatlarının ikisi de kare alır. Bu yolla hangi üslere ulaşılabilir ve yöntem simit üzerinde $p' = 5$ için neden aynı biçimde işe yaramaz?
- Biri, yayılan bir dalganın kütle kaybetmesi gerektiğini söylüyor. $\lVert u(\cdot, t) \rVert_2$ ve @thm:hrs-strichartz bu konuda ne söyler?
