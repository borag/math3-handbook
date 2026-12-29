---
title: "(p, q) tipinde formlar"
source: content/N15-several-complex-variables/01-holomorphic-functions/07-hsev-forms.md
source_hash: "116cdafd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\bar\partial_j f = 0$ denklemleri birbirine aittir. Diferansiyel formlar onları bir denklemde toplar. Karmaşık katsayılı formlara izin veririz: $\omega_1, \omega_2$, N2'deki gibi gerçek formlar olmak üzere $\omega = \omega_1 + i \omega_2$. Kama çarpımları, $d$ ve geri çekmeler $\mathbb{C}$ üzerinde doğrusallıkla genişler ve @prop:df-wedge-rules, @prop:df-d-product, @thm:d-squared-zero ve @thm:pullback-commutes-d kuralları doğru kalır.

## Tipler

$dz_j = dx_j + i \, dy_j$ ve $d\bar z_j = dx_j - i \, dy_j$ koyun. $\{1, \ldots, n\}$ içindeki $J = \{ j_1 < \cdots < j_p \}$ ve $K = \{ k_1 < \cdots < k_q \}$ için $dz_J = dz_{j_1} \wedge \cdots \wedge dz_{j_p}$ ve $d\bar z_K = d\bar z_{k_1} \wedge \cdots \wedge d\bar z_{k_q}$ koyun. $dx_j = \frac12 (dz_j + d\bar z_j)$ ve $dy_j = \frac{1}{2i} (dz_j - d\bar z_j)$ olduğundan, $p + q = k$ olan çarpımlar bütün $k$-formları üretir. Bunların sayısı $\sum_p \binom np \binom n{k-p} = \binom{2n}{k}$'dir. Bu, bir noktadaki $k$-formların uzayının boyutudur, dolayısıyla bu çarpımlar bir tabandır. $\Omega \subseteq \mathbb{C}^n$ açık kümesi üzerindeki her $k$-form tek türlü şöyle yazılır:
$$ \omega = \sum_{p + q = k} \; \sum_{\lvert J \rvert = p, \lvert K \rvert = q} f_{JK} \, dz_J \wedge d\bar z_K . $$ {#eq:hsev-form}

::: definition def:hsev-type ((p, q) tipinde formlar ve iki operatör) {lean="none: not in Mathlib"}
$\Omega$ üzerinde bir **$(p, q)$ tipinde form** (form of type $(p, q)$), yalnızca bu bir $(p, q)$ çiftine ait terimleri olan bir @eq:hsev-form formudur. $C^1$ sınıfından bir form için şunları koyun:
$$ \partial \omega = \sum_{J, K} \sum_{j=1}^n \partial_j f_{JK} \, dz_j \wedge dz_J \wedge d\bar z_K , \qquad \bar\partial \omega = \sum_{J, K} \sum_{j=1}^n \bar\partial_j f_{JK} \, d\bar z_j \wedge dz_J \wedge d\bar z_K . $$ {#eq:hsev-two-operators}
:::

Demek ki $\partial$, $p$'yi bir artırır, $\bar\partial$ ise $q$'yu bir artırır. Fonksiyonlar üzerinde, @eq:hsev-df gereğince, $\partial f + \bar\partial f = df$'dir. @fig:hsev-types, $n = 2$ için bütün tipleri gösterir.

::: figure fig:hsev-types {fig=n15-hsev-types width=0.6}
$\mathbb{C}^2$ üzerindeki tipler. Yukarı ok $\bar\partial$, sağa ok $\partial$'dir. $(p, q)$'daki sayı, taban formlarının sayısıdır. Aynı yönde iki adım 0 verir ve bir karenin çevresinden dolaşan iki yol birbirinden işaretle ayrılır.
:::

::: proposition prop:hsev-dbar (İki operatörün kuralları) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun.

1. $\Omega$ üzerinde $C^1$ sınıfından formlar için $d = \partial + \bar\partial$'dir. $\omega$'nın derecesi $k$ ise $\bar\partial (\omega \wedge \eta) = \bar\partial \omega \wedge \eta + (-1)^k \omega \wedge \bar\partial \eta$'dır ve aynısı $\partial$ için de geçerlidir.
2. $C^2$ sınıfından formlar için $\partial \partial = 0$, $\bar\partial \bar\partial = 0$ ve $\partial \bar\partial = - \bar\partial \partial$'dir.
3. $D \subseteq \mathbb{C}^m$ açık, $F \colon D \to \Omega$ holomorf ve $\omega$, $\Omega$ üzerinde $(p, q)$ tipinde ve $C^1$ sınıfından bir form olsun. O zaman $F^* \omega$'nın tipi $(p, q)$'dur ve $\bar\partial (F^* \omega) = F^* (\bar\partial \omega)$ ile $\partial (F^* \omega) = F^* (\partial \omega)$'dır.
4. $\Omega$ üzerinde $C^1$ sınıfından bir $f$ fonksiyonu ancak ve ancak $\bar\partial f = 0$ ise holomorftur.
:::

::: proof
İspat tipleri karşılaştırır. Bir form ancak ve ancak her tipten kısmı 0 ise 0'dır.

*Madde 1.* $dz_J \wedge d\bar z_K$ formlarının katsayıları sabittir, dolayısıyla $d(f \, dz_J \wedge d\bar z_K) = df \wedge dz_J \wedge d\bar z_K$'dir. $df = \partial f + \bar\partial f$ yazın. Çarpım kuralı için $\omega$'nın tipi $(p, q)$ ve $\eta$'nın tipi $(p', q')$ olsun. $d(\omega \wedge \eta) = d\omega \wedge \eta + (-1)^k \omega \wedge d\eta$ içinde $(p + p', q + q' + 1)$ ve $(p + p' + 1, q + q')$ tipinden kısımları alın. Genel durum toplayarak çıkar.

*Madde 2.* $(p, q)$ tipinde $\omega$ için $0 = d d \omega = \partial\partial \omega + (\partial\bar\partial + \bar\partial\partial) \omega + \bar\partial\bar\partial \omega$'dır. Üç terimin tipleri $(p+2, q)$, $(p+1, q+1)$ ve $(p, q+2)$'dir. Demek ki her biri 0'dır.

*Madde 3.* $\bar\partial F_j = 0$ olduğundan $F^* dz_j = dF_j = \sum_i \partial_i F_j \, dz_i$'dir. Bunun tipi $(1, 0)$'dır ve eşleniği $F^* d\bar z_j$'nin tipi $(0, 1)$'dir. Demek ki $F^* \omega$'nın tipi $(p, q)$'dur. Ayrıca $d F^* \omega = F^* d\omega = F^* \partial\omega + F^* \bar\partial\omega$'dır. $(p + 1, q)$ ve $(p, q + 1)$ tipinden kısımları alın.

*Madde 4.* $\bar\partial f$'nin katsayıları $\bar\partial_j f$'lerdir. @thm:hsev-equivalent kullanın.
:::

Madde 3, tiplerin ve $\bar\partial$'nin holomorf koordinatlara bağlı olmadığını söyler. Ama $F(z) = \bar z$, $\mathbb{C}$ üzerinde holomorf değildir: $F^* dz = d\bar z$'dir ve tip $(1, 0)$'dan $(0, 1)$'e değişir. $f(z) = z$ fonksiyonu için $\bar\partial f = 0$'dır, ama $\bar\partial (F^* f) = d\bar z$'dir.

## Bir bilinmeyen fonksiyon ve n denklem

$f = \sum_j f_j \, d\bar z_j$, $\Omega$ üzerinde $(0, 1)$ tipinde bir form olsun. $\bar\partial u = f$ denklemine **$\bar\partial$-denklemi** ($\bar\partial$-equation) denir; bu denklem şu koşulu sağlayan bir $u$ fonksiyonu ister:
$$ \bar\partial_j u = f_j \qquad \text{şunlar için: } j = 1, \ldots, n . $$ {#eq:hsev-dbar-equation}
Bir fonksiyon için $n$ denklem vardır. $f$, $C^1$ sınıfındansa ve $u$, $C^2$ sınıfından bir çözümse $\bar\partial f = \bar\partial\bar\partial u = 0$'dır. Koordinatlarla bu şudur:
$$ \bar\partial_k f_j = \bar\partial_j f_k \qquad \text{şunlar için: } j < k . $$ {#eq:hsev-compatible}
$\bar\partial f = 0$ olan bir forma *$\bar\partial$-kapalı* denir. $n = 1$ için koşul yoktur.

::: example ex:hsev-dbar (İki değişkenli uzayda iki form)
$f = \bar z \, d\bar z + \bar w \, d\bar w$ olsun. Bu form $\bar\partial$-kapalıdır ve $u = \frac12 (\bar z^2 + \bar w^2)$ bir çözümdür.

$f = \bar z \, d\bar w$ olsun. O zaman $\bar\partial f = d\bar z \wedge d\bar w \ne 0$'dır. Boş olmayan hiçbir $\Omega$ açık kümesi üzerinde, $C^1$ sınıfından bile, bir çözüm olmadığını gösteriyoruz. Bir $(a, b) \in \Omega$ noktası ve $\lvert z - a \rvert \le \rho$ ve $\lvert w - b \rvert < \rho$ için $(z, w) \in \Omega$ olacak biçimde $\rho > 0$ alın. $\bar\partial_1 u = 0$ ve $\bar\partial_2 u = \bar z$ olduğunu varsayın. O zaman $u$, $z$'ye göre holomorftur, dolayısıyla
$$ I(w) = \int_{\lvert z - a \rvert = \rho} u(z, w) \, dz = 0 \qquad \text{şunlar için: } \lvert w - b \rvert < \rho $$
eşitliği @thm:cint-cauchy-disc gereğince geçerlidir. $u$, $C^1$ sınıfından olduğundan, @thm:mct-parameter-derivative gereğince integralin içinde türev alabiliriz. Bu şunu verir:
$$ 0 = \bar\partial I(w) = \int_{\lvert z - a \rvert = \rho} \bar z \, dz = 2\pi i \rho^2 . $$
Bu yanlıştır, dolayısıyla çözüm yoktur.
:::

$u$ bir çözümse, @prop:hsev-dbar önermesinin 4 numaralı maddesi gereğince, öteki çözümler $h \in \mathcal{O}(\Omega)$ olmak üzere $u + h$'lerdir. Demek ki holomorf bir fonksiyonu iki adımda kurabiliriz: istenen değerleri olan pürüzsüz bir fonksiyon alın ve $\bar\partial$'yi onaran bir çözümü çıkarın. Hangi $\Omega$'lar için her kapalı formun bir çözümü olduğu, Bölüm 2, 5 ve 6'nın ana sorusudur.

::: check chk:hsev-forms
1. $\lvert z \rvert^2 = z \bar z$ olmak üzere, $\mathbb{C}^2$ üzerinde $\lvert z \rvert^2 w$'nin $\partial$'si ve $\bar\partial$'si nedir?
2. $\mathbb{C}^3$ üzerinde $(1, 1)$ tipinden kaç taban formu, kaç tane de taban 2-formu vardır?
3. $\mathbb{C}^2$ üzerinde $f = w \, d\bar z$ için $\bar\partial u = f$'nin bir çözümü var mıdır? Bir çözüm verin ya da çözüm olmadığını gösterin.
:::
