---
title: Daha yüksek dereceli formlar
source: content/N15-several-complex-variables/05-l2-estimates/08-dbar-higher.md
source_hash: "30e81b5d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$q \ge 1$ olan $(0, q)$-formlar için yalnızca katsayıların cebiri değişir. $\varphi$'nin Levi formunun en az $c \lvert w \rvert^2$ olduğunu varsayıyoruz ve o zaman bir ters matrise ihtiyacımız kalmıyor.

## (0, q)-formlar için özdeşlik

Bir $(0, q)$-formun $f_J$ katsayılarını, uzunluğu $q$ olan bütün $J$ çoklu indislerine, iki indisin yeri değiştirildiğinde $f_J$'nin işareti değişecek biçimde genişletiyoruz. Özel olarak, bir indis iki kez geçiyorsa $f_J = 0$'dır. Uzunluğu $q - 1$ olan bir $K$ çoklu indisi için $jK = (j, k_1, \ldots, k_{q-1})$ olsun. $J$ ve $j \in J$ üzerinden bir toplamda her $f_J$ terimi, $K = J \setminus j$ ile, $\pm f_{jK}$'dir. Demek ki şu geçerlidir:
$$ {\sum_{\lvert K \rvert = q - 1}}' \sum_{j=1}^n \lvert f_{jK} \rvert^2 = q \, \lvert f \rvert^2 . $$ {#eq:dbar-q-count}

::: proposition prop:dbar-identity-q ($(0, q)$-formlar için temel özdeşlik) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık, $\varphi \in C^\infty(\Omega)$ gerçek ve $1 \le q \le n$ olsun. $f$, katsayıları $C^2(\Omega)$'da ve kompakt destekli olan bir $(0, q)$-form olsun. O zaman şu geçerlidir:
$$ {\sum_{\lvert K \rvert = q-1}}' \Big\lVert \sum_{j=1}^n \delta_j f_{jK} \Big\rVert_\varphi^2 + \lVert \bar\partial f \rVert_\varphi^2 = {\sum_{\lvert J \rvert = q}}' \sum_{k=1}^n \lVert \bar\partial_k f_J \rVert_\varphi^2 + {\sum_{\lvert K \rvert = q-1}}' \int_\Omega \sum_{j,k=1}^n \varphi_{j \bar k} \, f_{jK} \, \bar f_{kK} \, e^{-\varphi} \, d\lambda . $$ {#eq:dbar-identity-q}
:::

::: proof
@eq:dbar-first-term eşitliğinin ispatı, sabit tutulan her $K$ için $f_j$ yerine $f_{jK}$ ile, birinci terimi, son terim ile $\sum_K' \sum_{j,k} (\bar\partial_j f_{kK}, \bar\partial_k f_{jK})_\varphi$'nin toplamı olarak verir. Demek ki şu noktasal formüle ihtiyacımız var:
$$ \lvert \bar\partial f \rvert^2 = {\sum_{\lvert J \rvert = q}}' \sum_{k=1}^n \lvert \bar\partial_k f_J \rvert^2 - {\sum_{\lvert K \rvert = q-1}}' \sum_{j,k=1}^n \overline{\bar\partial_j f_{kK}} \; \bar\partial_k f_{jK} . $$ {#eq:dbar-q-pointwise}

$M = (m_0, \ldots, m_q)$ artan olsun. $\bar\partial f$'de $d\bar z_M$'nin katsayısı $\sum_i (-1)^i \bar\partial_{m_i} f_{M \setminus m_i}$'dir. Bunun mutlak değerinin karesinde iki tür terim vardır.

*Eşit indisler.* Bütün $M$'lerin $\lvert \bar\partial_{m_i} f_{M \setminus m_i} \rvert^2$ terimlerinin toplamı $\sum_J' \sum_{k \notin J} \lvert \bar\partial_k f_J \rvert^2$'dir. @eq:dbar-q-pointwise içindeki ikinci toplamın $j = k$ olan terimleri, eksi işaretiyle, $\sum_J' \sum_{k \in J} \lvert \bar\partial_k f_J \rvert^2$'dir. Demek ki iki tarafın bu parçaları uyuşur.

*Farklı indisler.* $i \ne l$ için $k = m_i$, $j = m_l$ ve $K = M \setminus \{ j, k \}$ olsun. $l < i$ ise $f_{M \setminus k} = (-1)^l f_{jK}$ ve $f_{M \setminus j} = (-1)^{i-1} f_{kK}$'dir. $l > i$ ise işaretler $(-1)^{l-1}$ ve $(-1)^i$'dir. Her iki durumda da $(-1)^{i + l}$ ile çarpım $-1$'dir ve terim $- \bar\partial_k f_{jK} \; \overline{\bar\partial_j f_{kK}}$'dir. Bütün $j \ne k$ çiftleri ve ne $j$'yi ne de $k$'yi içeren bütün $K$'ler birer kez geçer. $j$ ya da $k$, $K$'deyse terim 0'dır.
:::

$\bar\partial_k$ yerine $a_k$ sayılarıyla aynı cebir, $a = \sum a_k \, d\bar z_k$ için, şunu verir:
$$ \lvert a \wedge f \rvert^2 = \lvert a \rvert^2 \lvert f \rvert^2 - {\sum_{\lvert K \rvert = q-1}}' \Big\lvert \sum_{j=1}^n \bar a_j \, f_{jK} \Big\rvert^2 . $$ {#eq:dbar-wedge}
Demek ki $\lvert a \wedge f \rvert^2$ de $K$ üzerinden toplam da en çok $\lvert a \rvert^2 \lvert f \rvert^2$'dir. $q = 1$ için bu, @eq:dbar-lagrange eşitliğidir.

Bütün $z$ ve $w$'ler için $L_\varphi(z; w) \ge c \, \lvert w \rvert^2$ olduğunu varsayalım. Bunu her $K$ için $w_j = f_{jK}$ vektörüyle kullanır ve @eq:dbar-q-count ile toplarız:
$$ {\sum_{\lvert K \rvert = q-1}}' \sum_{j,k=1}^n \varphi_{j \bar k} \, f_{jK} \, \bar f_{kK} \ge q \, c \, \lvert f \rvert^2 . $$ {#eq:dbar-qc}

## (0, q)-formlar için teorem

::: theorem thm:dbar-higher ($(0, q)$-formlar için kestirim) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey, $1 \le q \le n$ ve $c > 0$ olsun. $\varphi \in C^\infty(\Omega)$, $\varphi - c \lvert z \rvert^2$ çoklu alt harmonik olacak biçimde gerçek bir fonksiyon olsun. $f \in L^2_{(0,q)}(\Omega, \varphi)$, distribüsyonlar anlamında $\bar\partial f = 0$ olan bir form olsun. O zaman şunları sağlayan bir $u \in L^2_{(0,q-1)}(\Omega, \varphi)$ vardır:
$$ \bar\partial u = f \qquad \text{ve} \qquad \int_\Omega \lvert u \rvert^2 e^{-\varphi} \, d\lambda \le \frac{1}{q c} \int_\Omega \lvert f \rvert^2 e^{-\varphi} \, d\lambda . $$ {#eq:dbar-higher}
:::

::: proof
Kısım 5.4-5.7'yi izliyor ve değişiklikleri belirtiyoruz.

*Eşlenik.* $\bar\partial u$'da $d\bar z_J$'nin katsayısı $\sum_i (-1)^{i-1} \bar\partial_{j_i} u_{J \setminus j_i}$'dir ve $K = J \setminus j_i$ için $(-1)^{i-1} f_J = f_{j_i K}$'dir. Demek ki $\sum_J' \bar f_J \, (\bar\partial u)_J = \sum_K' \sum_j \bar f_{jK} \, \bar\partial_j u_K$'dir ve @prop:dbar-adjoint-formula içindeki gibi şu geçerlidir:
$$ (T^* f)_K = - e^{\varphi_1} \sum_{j=1}^n \partial_j \big( e^{-\varphi_2} f_{jK} \big) . $$
O önermenin 2. ve 3. maddeleri, $f_j$ yerine $f_{jK}$ ile, her $K$ için geçerlidir.

*Yoğunluk.* Kesmenin hataları $e^{\varphi_1 - \varphi_2} \sum_j (\partial_j \eta_\nu) \, f_{jK}$ ve $\bar\partial \eta_\nu \wedge f$'dir. @eq:dbar-wedge gereğince ikisi de @eq:dbar-error-t ve @eq:dbar-error-s içindeki sınırları sağlar. İkinci adım değişmez.

*Kestirim.* @eq:dbar-adjoint-psi içindeki gibi, $\sum_j \delta_j f_{jK} = - e^\psi (T^* f)_K - \sum_j (\partial_j \psi) f_{jK}$'dir. Kareleri $K$ üzerinden toplar ve son toplam için @eq:dbar-wedge eşitliğini kullanırız. Bu, @prop:dbar-identity-q ile birlikte @cor:dbar-estimate sonucunu verir; Levi formunun yerinde artık @eq:dbar-qc eşitsizliğinin sol tarafı vardır.

*Teoremin ispatı.* $\chi$'yi önceki gibi, ama $\log(1 + \Lambda)$ terimi olmadan seçiyoruz. $\Phi = \varphi + \chi(p)$ için Levi formu en az $\big( c + (1 + \frac1\varepsilon) \lvert \partial \psi \rvert^2 \big) \lvert w \rvert^2$'dir. $\Phi$ için @eq:dbar-qc gereğince, $g \in \operatorname{dom} T^* \cap \ker S$ için şu geçerlidir:
$$ q c \int_\Omega \lvert g \rvert^2 e^{-\Phi} \, d\lambda \le (1 + \varepsilon) \, \lVert T^* g \rVert_{\varphi_1}^2 . $$
$e^{-\varphi_2} \le e^{-\varphi/2} e^{-\Phi/2}$ olduğundan Cauchy-Schwarz eşitsizliği şunu verir:
$$ \lvert (f, g)_{\varphi_2} \rvert^2 \le \int_\Omega \lvert f \rvert^2 e^{-\varphi} \, d\lambda \cdot \int_\Omega \lvert g \rvert^2 e^{-\Phi} \, d\lambda \le \frac{1 + \varepsilon}{q c} \int_\Omega \lvert f \rvert^2 e^{-\varphi} \, d\lambda \cdot \lVert T^* g \rVert_{\varphi_1}^2 . $$
Ayrıca $\lvert f \rvert^2 e^{-\varphi_2} \le \lvert f \rvert^2 e^{-\varphi}$'dir, dolayısıyla $f \in \ker S$'dir. Gerisi, her katsayıda alınan zayıf limitlerle, önceki gibidir.
:::

::: example ex:dbar-sharp-q (1/q sabiti)
$\Omega = \mathbb{C}^n$, $\varphi = \lvert z \rvert^2$ ve $f = d\bar z_1 \wedge \cdots \wedge d\bar z_q$ olsun. Burada $c = 1$'dir ve teorem, $\int \lvert u \rvert^2 e^{-\varphi} \le \frac1q \pi^n$ olan bir çözüm verir. Bu büyüklükte bir çözüm şudur:
$$ u = \frac1q \sum_{i=1}^q (-1)^{i-1} \bar z_i \; d\bar z_1 \wedge \cdots \widehat{d\bar z_i} \cdots \wedge d\bar z_q , $$
Burada şapka, bu çarpanın atlandığını belirtir. Her terim $\bar\partial (\ldots) = \frac1q f$ verir ve $\int \lvert u \rvert^2 e^{-\varphi} d\lambda = \frac{1}{q^2} \cdot q \cdot \pi^n$'dir. @exr:dbar-exact-q, hiçbir çözümün integralinin daha küçük olmadığını gösterir.
:::

$(p, q)$ tipinde bir form, $f_I$'lar $(0, q)$-form olmak üzere, $\sum_I' dz_I \wedge f_I$'dır ve $\bar\partial$, $(-1)^p$ işareti farkıyla, her $f_I$ üzerinde etki eder. Demek ki teorem, aynı sabitle, bu formlar için de geçerlidir.

## Ağırlıksız

::: corollary cor:dbar-local ($L^2_{\mathrm{loc}}$'da çözümler) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey ve $1 \le q \le n$ olsun. $f$, katsayıları $L^2_{\mathrm{loc}}(\Omega)$'da olan ve distribüsyonlar anlamında $\bar\partial f = 0$'ı sağlayan bir $(0, q)$-form olsun. O zaman katsayıları $L^2_{\mathrm{loc}}(\Omega)$'da olan ve $\bar\partial u = f$'yi sağlayan bir $u$ $(0, q-1)$-formu vardır.
:::

::: proof
$p$, @thm:plsh-exhaustion teoremindeki fonksiyon ve $m \in \mathbb{Z}$ için $A_m$, $\lvert f \rvert^2$'nin $\{ m - 1 \le p < m \}$ üzerindeki integrali olsun. $\{ p \le 0 \}$ kompakt olduğundan $\int_{\{ p < 0 \}} \lvert f \rvert^2 < \infty$'dur. $\chi \ge 0$ olan ve $t \ge m - 1 \ge 0$ için $\chi(t) \ge \log(2^m (1 + A_m))$'yi sağlayan dışbükey, artan bir $\chi \in C^\infty(\mathbb{R})$ seçelim. $\varphi = \lvert z \rvert^2 + \chi(p)$ fonksiyonu, $c = 1$ ile, @thm:dbar-higher teoreminin varsayımını sağlar ve $\int_\Omega \lvert f \rvert^2 e^{-\varphi} \, d\lambda \le \int_{\{p < 0\}} \lvert f \rvert^2 d\lambda + \sum_{m \ge 1} 2^{-m} < \infty$'dur. $u$ çözümünün katsayıları $L^2_{\mathrm{loc}}(\Omega)$'dadır.
:::

$f$ pürüzsüzse $q \ge 2$ için $u$'nun pürüzsüz olması gerekmez. Pürüzsüz olmayan bir $v$ $(0, q-2)$-formu için $\bar\partial v$'yi ekleyebiliriz. $q = 1$ için sıradaki kısım bütün çözümlerin pürüzsüz olduğunu gösterir.

::: check chk:dbar-higher
1. @eq:dbar-wedge eşitliğini $n = 2$ ve $q = 2$ için açıkça yazın.
2. $n = q = 2$ ve $\varphi = \lvert z_1 \rvert^2 + 3 \lvert z_2 \rvert^2$ olsun. $f = f_{12} \, d\bar z_1 \wedge d\bar z_2$ için @eq:dbar-qc eşitsizliğinin sol tarafını hesaplayın. En iyi çarpan $q c$ midir?
3. @eq:dbar-higher bir çözüm için geçerliyse neden en küçük normlu her $u$ için de geçerlidir?
:::
