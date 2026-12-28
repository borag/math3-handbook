---
title: Yeterli istatistikler
source: content/P7-mathematical-statistics/01-models-sufficiency/03-smod-sufficiency.md
source_hash: "717cf667"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eren'in @sec:smod-opening kısmındaki makinesi, parametreyi içermeyen bir koşullu dağılımdır. Yoğunluğu olan bir dağılım için bir koşullu olasılık yalnızca, $\theta$'ya bağlı olabilen sıfır kümeleri farkıyla belirlidir. Bu yüzden genel tanım, bütün $\theta$ değerleri için işe yarayan ortak bir [[probability-kernel|olasılık çekirdeği]] ister (@def:cexp-kernel). $T = T(X)$'in $P_\theta$ altındaki dağılımını $P_\theta^T$ ile yazarız.

## Bir vektörün koşullu dağılımları

Gerçek değerli bir rastgele değişkenin düzenli bir koşullu dağılımı vardır (@thm:cexp-regular-exists). Sıradaki lemma bir vektörü tek bir sayıya sığdırır.

::: lemma lem:smod-one-number (Bir vektör için tek bir sayı) {lean="none: Mathlib has the general statement for standard Borel spaces, MeasurableEquiv"}
Her $k \ge 1$ için, her $x \in \mathbb{R}^k$ için $L(J(x)) = x$ eşitliğini sağlayan Borel ölçülebilir $J \colon \mathbb{R}^k \to (0, 1)$ ve $L \colon (0, 1) \to \mathbb{R}^k$ dönüşümleri vardır.
:::

::: proof
$a(x) = 1/(1 + e^{-x})$ fonksiyonu $\mathbb{R}$'yi $(0, 1)$ üzerine birebir gönderir ve sürekli bir $a^{-1}(s) = \ln \frac{s}{1 - s}$ tersi vardır. Her $s \in (0, 1)$ sayısının, sonsuz çoklukta basamağı $1$ olan tam olarak bir $s = \sum_{i \ge 1} d_i(s) \, 2^{-i}$ ikili açılımı vardır. Bu açılımın basamakları $s$'nin ölçülebilir fonksiyonlarıdır, çünkü $\{d_i = 1\}$ aralıkların sonlu bir birleşimidir.

$x \in \mathbb{R}^k$ için $a(x_1), \ldots, a(x_k)$ biçimindeki $k$ sayının basamaklarını tek bir diziye dağıtın: $a(x_j)$'nin $i$ numaralı basamağı $(i - 1)k + j$ numaralı yere gider. $J(x)$, basamak dizisi bu olan sayı olsun. Dizide sonsuz çoklukta $1$ basamağı vardır, dolayısıyla dizi $J(x)$'in açılımıdır. $a(x_1) < 1$ olduğundan dizide bir $0$ basamağı da vardır, dolayısıyla $0 < J(x) < 1$ olur. $J$ dönüşümü ölçülebilir fonksiyonların bir serisidir, demek ki ölçülebilirdir.

$s \in (0, 1)$ için $s_j = \sum_{i \ge 1} d_{(i-1)k + j}(s) \, 2^{-i}$ olsun ve $L(s)$'nin $j$ numaralı koordinatı, $0 < s_j < 1$ ise $a^{-1}(s_j)$, aksi hâlde $0$ olsun. Bu dönüşüm ölçülebilirdir. $s = J(x)$ için $s_j = a(x_j)$ elde ederiz, dolayısıyla $L(J(x)) = x$ olur.
:::

::: lemma lem:smod-regular-vector (Bir vektörün koşullu dağılımı) {lean="none: Mathlib has it as ProbabilityTheory.condDistrib, for standard Borel spaces"}
$B$, $\mathbb{R}^k$'nin bir Borel alt kümesi, $X$ değerleri $B$'de olan bir rastgele vektör, $Y$ de ölçülebilir bir $(E, \mathcal{E})$ uzayının rastgele bir elemanı olsun. O zaman $X$'in $Y$ verildiğinde öyle bir $\kappa$ düzenli koşullu dağılımı vardır ki $\kappa(y, \cdot)$ her $y \in E$ için $B$ üzerinde bir olasılık ölçüsüdür. $X$'in $Y$ verildiğinde herhangi iki düzenli koşullu dağılımı, $\mathbb{P}_Y$'ye göre hemen her $y$ için aynıdır.
:::

::: proof
$\kappa'$, gerçek değerli $J(X)$ değişkeninin $Y$ verildiğinde düzenli bir koşullu dağılımı olsun (@thm:cexp-regular-exists). Bir $C \subseteq \mathbb{R}^k$ Borel kümesi için $\kappa''(y, C) = \kappa'(y, L^{-1}(C))$ alın. $X = L(J(X))$ olduğundan $X \in C$ olayı $J(X) \in L^{-1}(C)$ olayıdır. Bu yüzden her $D \in \mathcal{E}$ için şu geçerlidir:
$$ \mathbb{P}(X \in C, Y \in D) = \int_D \kappa''(y, C) \, \mathbb{P}_Y(dy) . $$
$C = B$ ve $D = E$ için sol taraf $1$'dir. Bu yüzden $E_0 = \{y : \kappa''(y, B) = 1\}$ kümesi için $\mathbb{P}(Y \in E_0) = 1$ olur. $y \in E_0$ için $\kappa(y, \cdot) = \kappa''(y, \cdot)$ olsun. $y \notin E_0$ için $\kappa(y, \cdot)$, $B$'nin sabit bir noktasındaki nokta kütlesi olsun.

$\kappa_1$ ve $\kappa_2$, $X$'in $Y$ verildiğinde iki düzenli koşullu dağılımı olsun. $J$'nin $\kappa_1(y, \cdot)$ ve $\kappa_2(y, \cdot)$ altındaki dağılımlarının ikisi de $J(X)$'in $Y$ verildiğinde düzenli koşullu dağılımlarıdır. @thm:cexp-regular-exists gereğince bunlar hemen her $y$ için aynıdır. Bu $y$ değerleri için $L \circ J$'nin dağılımları da aynıdır ve bunlar $\kappa_1(y, \cdot)$ ile $\kappa_2(y, \cdot)$'dir.
:::

## Tanım

::: definition def:smod-sufficient (Yeterli istatistik)
$\{P_\theta : \theta \in \Theta\}$, $\mathcal{X}$ üzerinde bir model, $T$ de değerleri ölçülebilir bir $\mathcal{T}$ uzayında olan bir istatistik olsun. $T$'nin model için [[sufficient-statistic|yeterli]] olması şu demektir: $\mathcal{T}$'den $\mathcal{X}$'e giden ve her $P_\theta$ altında $X$'in $T$ verildiğinde düzenli bir koşullu dağılımı olan ortak bir $\kappa$ olasılık çekirdeği vardır, yani bütün ölçülebilir $B \subseteq \mathcal{X}$ ve $C \subseteq \mathcal{T}$ kümeleri için
$$ P_\theta(X \in B, \, T \in C) = \int_C \kappa(t, B) \, P_\theta^T(dt) \qquad (\theta \in \Theta) $$ {#eq:smod-sufficient}
eşitliği sağlanır.
:::

P2'deki tanım (@def:pest-sufficient) her $B$ kümesi için bir $q_B$ fonksiyonu ister. $\mathbb{R}^m$'nin bir Borel alt kümesi üzerindeki baskın ölçülü bir model için iki tanım aynı şeyi söyler: $P^*$ altında düzenli bir $\kappa$ koşullu dağılımı alın.

::: example ex:smod-ordered (Sıralanmış örneklem)
$X_1, \ldots, X_n$, hepsi aynı $P$ dağılımına sahip, bağımsız gerçek değişkenler olsun ve $P$, $\mathbb{R}$ üzerinde herhangi bir olasılık ölçüsü olsun. *Sıralanmış örneklem*, $X_{(1)} \le \cdots \le X_{(n)}$ olmak üzere $T = (X_{(1)}, \ldots, X_{(n)})$'dir. $\kappa(t, B)$, $t$ vektörünün $n!$ yeniden sıralanışından $B$'de olanların payı olsun. Her $\sigma$ permütasyonu için $X_\sigma = (X_{\sigma(1)}, \ldots, X_{\sigma(n)})$ vektörü $X$ ile aynı dağılıma ve aynı sıralanmış örnekleme sahiptir. Dolayısıyla şu geçerlidir:
$$ P(X \in B, \, T \in C) = \frac{1}{n!} \sum_\sigma P(X_\sigma \in B, \, T \in C) = \int_C \kappa(t, B) \, P^T(dt) . $$
Demek ki sıralanmış örneklem, baskın ölçülü olmayan bu model için yeterlidir.
:::

$\kappa(t, \cdot)$ çekirdeği, @fig:smod-orbits içindeki resimde olduğu gibi, $T = t$ kümesi üzerinde bir dağılımdır.

::: figure fig:smod-orbits {fig=p7-smod-orbits width=0.85 panels=2}
(a) İki atışın dört sonucu; $1$ turayı gösterir. Tura sayısı bunları üç kümeye ayırır. Ortadaki kümede her sonucun koşullu olasılığı $\frac12$'dir. (b) $N(0, \sigma^2)$ dağılımından iki değer, $x_1$ ve $x_2$. $x_1^2 + x_2^2$ istatistiği her çember üzerinde sabittir. Yoğunluk da orada sabittir, bu yüzden her $\sigma$ için bir çember üzerindeki koşullu dağılım düzgün dağılımdır.
:::

## İstatistikten yeni veri

::: proposition prop:smod-simulate ($T$'den yeni bir örneklem) {lean="none: Mathlib has no sufficient statistics"}
$\mathcal{X}$, $\mathbb{R}^m$'nin bir Borel alt kümesi olsun ve $T$, $\kappa$ çekirdeğiyle yeterli olsun. O zaman şu özelliği taşıyan ölçülebilir bir $r \colon \mathcal{T} \times (0, 1) \to \mathcal{X}$ dönüşümü vardır. $U$, $(0, 1)$ üzerinde düzgün dağılımlı ve $X$'ten bağımsız olsun, $X' = r(T(X), U)$ olsun. O zaman her $P_\theta$ altında $(X', T(X))$ ikilisi $(X, T(X))$ ile aynı dağılıma sahiptir. Özel olarak $X'$'nin dağılımı $P_\theta$'dır.
:::

::: proof
$J$, @lem:smod-one-number içinde $k = m$ alınarak elde edilen dönüşüm olmak üzere $F(t, s) = \kappa(t, \{x : J(x) \le s\})$ olsun. Sabit bir $t$ için bu, $J$'nin $\kappa(t, \cdot)$ altındaki dağılım fonksiyonudur. $q(t, u) = \inf\{s : F(t, s) \ge u\}$ onun kantil fonksiyonu olsun. $J$'nin değerleri $(0, 1)$ içindedir, dolayısıyla $0 < q(t, u) < 1$ olur. $q(t, u) \le s$ koşulu $F(t, s) \ge u$ demek olduğundan $q$ dönüşümü $(t, u)$ ikilisine göre ölçülebilirdir. Sabit bir $t$ için $q(t, U)$'nun dağılım fonksiyonu $F(t, \cdot)$'dir (@prop:omeas-quantile), dolayısıyla $L(q(t, U))$'nun dağılımı $\kappa(t, \cdot)$'dir. $L(q(t, u))$ noktası $\mathcal{X}$ içindeyse $r(t, u) = L(q(t, u))$ olsun, aksi hâlde $r(t, u)$, $\mathcal{X}$'in sabit bir noktası olsun. İkinci durumun olasılığı her $t$ için $0$'dır. $U$, $T(X)$'ten bağımsız olduğundan Tonelli teoremi (@thm:fub-tonelli) şunu verir:
$$ P_\theta(X' \in B, \, T \in C) = \int_C \mathbb{P}(r(t, U) \in B) \, P_\theta^T(dt) = \int_C \kappa(t, B) \, P_\theta^T(dt) , $$
Bu ise @eq:smod-sufficient gereğince $P_\theta(X \in B, T \in C)$'dir.
:::

## Çarpanlara ayırma teoremi

Baskın ölçülü bir modelde $T$'nin yeterli olup olmadığını yoğunluk gösterir. İspat $P^*$ üzerinden gider.

::: lemma lem:smod-star ($P^*$'a göre yoğunluklar) {lean="none: Mathlib has no sufficient statistics"}
$\{P_\theta\}$, $\mathbb{R}^m$'nin bir $\mathcal{X}$ Borel alt kümesi üzerinde baskın ölçülü bir model olsun, $P^* = \sum_j 2^{-j} P_{\theta_j}$, @lem:smod-halmos-savage içindeki gibi olsun ve $T$ bir istatistik olsun. $T$ ancak ve ancak her $\theta$ için şu koşulu sağlayan ölçülebilir bir $g_\theta \colon \mathcal{T} \to [0, \infty)$ varsa yeterlidir:
$$ \frac{dP_\theta}{dP^*} = g_\theta(T) \qquad P^*\text{-hemen hemen kesin olarak} . $$ {#eq:smod-star}
:::

::: proof
$T$, $\kappa$ çekirdeğiyle yeterli olsun. @eq:smod-sufficient eşitliğini her $\theta_j$ için alın, $2^{-j}$ ile çarpın ve toplayın. Böylece $\kappa$, $P^*$ altında da $X$'in $T$ verildiğinde düzenli bir koşullu dağılımıdır. Her $P^*$-sıfır kümesi bir $P_\theta$-sıfır kümesidir, dolayısıyla $P_\theta^T \ll P^{*T}$ olur. $g_\theta$, $P_\theta^T$'nin $P^{*T}$'ye göre bir yoğunluğu olsun. $P^*$ ve $g_\theta(t) \mathbf{1}_B(x)$ fonksiyonu için @thm:cexp-disintegration, her ölçülebilir $B$ için şunu verir:
$$ P_\theta(B) = \int \kappa(t, B) \, g_\theta(t) \, P^{*T}(dt) = \int_B g_\theta(T) \, dP^* $$
Bu, @eq:smod-star eşitliğidir.

Tersine, @eq:smod-star sağlansın. @lem:smod-regular-vector gereğince $X$'in $P^*$ altında $T$ verildiğinde düzenli bir $\kappa$ koşullu dağılımı vardır. İspatın $\mathbb{R}^m$'nin bir Borel alt kümesine ihtiyaç duyduğu tek yer burasıdır. Ölçülebilir $C \subseteq \mathcal{T}$ için @eq:smod-star, $P_\theta(T \in C) = \int_C g_\theta \, dP^{*T}$ verir; dolayısıyla $g_\theta$, $P_\theta^T$'nin $P^{*T}$'ye göre bir yoğunluğudur. Yine @thm:cexp-disintegration gereğince şu geçerlidir:
$$ \begin{aligned} P_\theta(X \in B, \, T \in C) &= \int \mathbf{1}_B(X) \mathbf{1}_C(T) \, g_\theta(T) \, dP^* \\ &= \int_C \kappa(t, B) \, g_\theta(t) \, P^{*T}(dt) = \int_C \kappa(t, B) \, P_\theta^T(dt) . \end{aligned} $$
$\kappa$ çekirdeği, herhangi bir $\theta$'dan önce $P^*$ altında seçilmişti, dolayısıyla her $\theta$ için iş görür.
:::

::: theorem thm:smod-factorization (Çarpanlara ayırma teoremi, baskın ölçülü modeller) {lean="none: Mathlib has no sufficient statistics"}
$\{P_\theta\}$, $\mathbb{R}^m$'nin bir $\mathcal{X}$ Borel alt kümesi üzerinde, σ-sonlu bir $\mu$ ölçüsüne göre yoğunlukları $p_\theta$ olan bir model olsun ve $T$, değerleri $\mathcal{T}$'de olan bir istatistik olsun. $T$ ancak ve ancak her $\theta \in \Theta$ için şu eşitliği sağlayan ölçülebilir $h \colon \mathcal{X} \to [0, \infty)$ ve $g_\theta \colon \mathcal{T} \to [0, \infty)$ fonksiyonları varsa yeterlidir:
$$ p_\theta(x) = g_\theta(T(x)) \, h(x) \qquad \text{şu noktalar için: } \mu\text{-hemen her } x . $$ {#eq:smod-factorization}
İstisnai sıfır kümesi $\theta$'ya bağlı olabilir. $h$ fonksiyonu bağlı değildir.
:::

::: proof
$P^*$, @lem:smod-halmos-savage içindeki gibi olsun ve $p^* = \frac{dP^*}{d\mu}$, değerleri $[0, \infty)$ içinde olacak şekilde alınsın. Zincir kuralı (@prop:radn-chain-rule), $\mu$'ye göre hemen her yerde $p_\theta = \frac{dP_\theta}{dP^*} \, p^*$ olduğunu söyler. $T$ yeterliyse @eq:smod-star, $h = p^*$ ile @eq:smod-factorization eşitliğini verir. Burada $P^*$'ın istisnai bir kümesi, bir $\mu$-sıfır kümesi ile $p^* = 0$ olan noktaların birleşimidir ve bu noktalarda iki taraf da $0$'dır.

Tersine, @eq:smod-factorization sağlansın. Değerleri $[0, \infty]$ içinde olan $g^*(t) = \sum_j 2^{-j} g_{\theta_j}(t)$ fonksiyonunu alın. Sayılabilir çoklukta sıfır kümesini birleştirince, $\infty \cdot 0 = 0$ kabulüyle, $\mu$'ye göre hemen her yerde $p^* = \sum_j 2^{-j} p_{\theta_j} = g^*(T) \, h$ elde ederiz. $0 < g^*(t) < \infty$ olan yerde $g_\theta'(t) = g_\theta(t)/g^*(t)$, başka yerlerde $g_\theta'(t) = 0$ olsun. Her $\theta$ için şunu iddia ediyoruz:
$$ p_\theta = g_\theta'(T) \, p^* \qquad \mu\text{-hemen her yerde} . $$ {#eq:smod-claim}
$0 < g^*(T) < \infty$ olan yerde sağ taraf $g_\theta(T) \, h = p_\theta$'dır. $\{g^*(T) = 0\}$ kümesinde hemen her yerde $p^* = 0$'dır, dolayısıyla bu bir $P^*$-sıfır kümesidir. Demek ki bir $P_\theta$-sıfır kümesidir ve üzerinde hemen her yerde $p_\theta = 0$ olur. $g^*(T) = \infty$ olan yerde $p^*$'ın sonlu olması hemen her yerde $h = 0$ olmasını zorunlu kılar, dolayısıyla $p_\theta = g_\theta(T) \, h = 0$ olur. Bu, iddiayı ispatlar. @eq:smod-claim gereğince her $B$ için $P_\theta(B) = \int_B g_\theta'(T) \, dP^*$ olur ve $T$, @lem:smod-star gereğince yeterlidir.
:::

P2 bunu sayılabilir uzaylar için ispatlar (@thm:pest-factorization).

::: example ex:smod-uniform-interval (Bir parametre için iki sayı)
$X_1, \ldots, X_n$, $\theta \in \mathbb{R}$ olmak üzere, $(\theta - \frac12, \theta + \frac12)$ üzerindeki düzgün dağılımdan bir örneklem olsun. $\mathbb{R}^n$ üzerindeki Lebesgue ölçüsüne göre yoğunluk şudur:
$$ p_\theta(x) = \mathbf{1}\big\{ x_{(n)} - \tfrac12 < \theta < x_{(1)} + \tfrac12 \big\} . $$ {#eq:smod-interval-density}
Demek ki $T(x) = (x_{(1)}, x_{(n)})$, $h = 1$ ile yeterlidir.
:::

::: pitfall pit:smod-larger-model (Hangi model için yeterli?)
$N(\theta, 1)$'den alınan bir örneklem için $\sum_i X_i$ toplamı yeterlidir, çünkü $\sum_i (x_i - \theta)^2 = \sum_i x_i^2 - 2\theta \sum_i x_i + n\theta^2$ olur ve yalnızca ortadaki terim hem $x$'i hem $\theta$'yı içerir. Şimdi varyans da bilinmesin. Toplam verildiğinde $\sum_i (X_i - \bar X)^2$'nin dağılımı $\sigma$'ya bağlıdır, dolayısıyla $n \ge 2$ için toplam daha büyük modelde yeterli değildir.
:::

::: check chk:smod-sufficiency
1. $X_1, \ldots, X_n$, iki parametresi de bilinmeyen $N(m, \sigma^2)$ dağılımından bir örneklem olsun. İki bileşenli bir yeterli istatistik ile $g_\theta$ ve $h$ fonksiyonlarını bulun.
2. $T(x) = x$ yeterli midir? Çekirdeği nedir ve @prop:smod-simulate ne verir?
3. Modelin yalnızca bir dağılımı, $N(0, 1)$ olsun ve $T$ sabit olsun. $T$'nin yeterli olduğunu gösterin. Hangi yoğunluk $T$'nin bir fonksiyonudur: $P^*$'a göre olan mı, yoksa Lebesgue ölçüsüne göre olan mı?
:::
