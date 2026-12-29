---
title: Pürüzsüz formlar yoğundur
source: content/N15-several-complex-variables/05-l2-estimates/05-dbar-density.md
source_hash: "58976bbe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kompakt destekli pürüzsüz formlar için kısmi integrasyon yapabiliriz. @lem:dbar-functional ise $\operatorname{dom} T^* \cap \ker S$'deki bütün formlar için bir eşitsizlik gerektirir. Birinci sınıftan ikincisine geçmek için bir $f$ formuna, $T^* f$ ve $S f$ ile birlikte, yaklaşırız. @ex:dbar-boundary-condition gereğince bu, keyfî ağırlıklar için yapılamaz. Doğru seçilmiş üç ağırlık için yapılabilir.

## Kesme fonksiyonları ve bir $\psi$ fonksiyonu

::: lemma lem:dbar-cutoffs (Ortak bir sınırı olan kesme fonksiyonları) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık ve $K \subset \Omega$ kompakt olsun. Şu özellikleri taşıyan $\eta_1, \eta_2, \ldots \in C^\infty_c(\Omega)$ fonksiyonları ve bir $\psi \in C^\infty(\Omega)$ fonksiyonu vardır.

1. $0 \le \eta_\nu \le 1$'dir. Her kompakt $L \subset \Omega$ için öyle bir $\nu_0$ vardır ki bütün $\nu \ge \nu_0$'lar için $L$'nin bir komşuluğunda $\eta_\nu = 1$'dir.
2. $\psi \ge 0$'dır ve $K$ üzerinde $\psi = 0$'dır.
3. Bütün $\nu$'ler için $\Omega$ üzerinde $\lvert \bar\partial \eta_\nu \rvert^2 = \sum_j \lvert \bar\partial_j \eta_\nu \rvert^2 \le e^{\psi}$'dir.
:::

::: proof
@lem:pou-compact-exhaustion içindeki gibi, $\Omega$'da, birleşimi $\Omega$ olan ve her biri bir sonrakinin iç noktaları kümesinin içinde kalan kompakt $K = K_0, K_1, K_2, \ldots$ kümeleri vardır. @prop:pou-cutoff gereğince, $\nu \ge 1$ için, $0 \le \eta_\nu \le 1$ olan ve $K_\nu$'nün bir komşuluğunda $\eta_\nu = 1$ olan bir $\eta_\nu \in C^\infty_c(\Omega)$ seçelim.

$m \ge 2$ için $c_m$, $\nu < m$ olan $\lvert \bar\partial \eta_\nu \rvert^2$ fonksiyonlarının $\Omega$ üzerindeki maksimumu olsun. Bu fonksiyonlar kompakt destekli olduğundan $c_m$ sonludur. Değerleri $[0, 1]$'de olan, $K_{m-2}$ üzerinde $\theta_m = 0$ ve $K_{m-1}$'in iç noktaları kümesinin dışında $\theta_m = 1$ olan bir $\theta_m \in C^\infty(\Omega)$ seçelim. Şu tanımı yapalım:
$$ \psi = \sum_{m=2}^\infty \theta_m \, \log(1 + c_m) . $$ {#eq:dbar-psi}
$K_l$ üzerinde yalnızca $m < l + 2$ olan terimler 0'dan farklı olabilir. Demek ki toplam yerel sonludur, $\psi$ pürüzsüzdür ve $K_0 = K$ üzerinde $\psi = 0$'dır.

3\. özellik için $z \in \Omega$ olsun ve $m \ge 0$, $z \in K_m$ olan en küçük indis olsun. $\nu \ge m$ ve $\nu \ge 1$ için $\eta_\nu$ fonksiyonu $z$ yakınında 1'dir. Demek ki yalnızca $\nu < m$ önemlidir ve o zaman $m \ge 2$'dir. $z \notin K_{m-1}$ olduğundan $\theta_m(z) = 1$ ve $\lvert \bar\partial \eta_\nu(z) \rvert^2 \le c_m \le e^{\psi(z)}$'dir.
:::

@fig:dbar-cutoffs içinde $\psi$ fonksiyonu $\Omega$'nın sınırının yakınında büyür; orada $\eta_\nu$'ler 1'den 0'a gittikçe daha kısa yollar üzerinde iner.

::: figure fig:dbar-cutoffs {fig=n15-dbar-cutoffs width=0.85 panels=2}
Solda: 0'dan 1'e kadar olan aralıkta üç kesme fonksiyonu, $\eta_1, \eta_2, \eta_3$; burada 1, $\Omega$'nın bir sınır noktasıdır. Sağda: bunların eğimlerinin kareleri ve hepsinin üstünde kalan, $K$ kümesi üzerinde 1 olan bir $e^\psi$ fonksiyonu.
:::

Gerçek bir $\varphi \in C^\infty(\Omega)$ fonksiyonu için şu üç ağırlığı alıyoruz:
$$ \varphi_1 = \varphi - 2 \psi , \qquad \varphi_2 = \varphi - \psi , \qquad \varphi_3 = \varphi . $$ {#eq:dbar-three-weights}

## Friedrichs lemması

Bir $\kappa_\varepsilon$ yumuşatıcısıyla evrişim, katsayıları pürüzsüz yapar. $\partial_j$ ile değişmelidir, ama bir fonksiyonla çarpma ile değişmeli değildir. Sıradaki lemma, hatanın küçük olduğunu söyler. Lemma, $D_j = \frac{\partial}{\partial x_j}$ ile gerçek $x \in \mathbb{R}^N$ koordinatları için ifade edilmiştir; $\partial_j$ ve $\bar\partial_j$ için bileşimler alırız.

::: lemma lem:dbar-friedrichs (Komütatörler üzerine Friedrichs lemması) {lean="none: not in Mathlib"}
$a \in C^\infty_c(\mathbb{R}^N)$ olsun, $\kappa$ bir yumuşatıcı ve $1 \le j \le N$ olsun. $v \in L^2(\mathbb{R}^N)$ için şu tanımı yapalım:
$$ R_\varepsilon v = a \, D_j (v * \kappa_\varepsilon) - (a \, D_j v) * \kappa_\varepsilon , $$ {#eq:dbar-commutator}
Burada $D_j v$, distribüsyon anlamındaki türevdir. O zaman $R_\varepsilon v \in L^2(\mathbb{R}^N)$'dir ve $\varepsilon \to 0$ iken $\lVert R_\varepsilon v \rVert \to 0$ olur.
:::

::: proof
Bir distribüsyonun $\kappa_\varepsilon$ ile evrişiminin $x$'teki değeri, distribüsyonun $y \mapsto \kappa_\varepsilon(x - y)$ test fonksiyonundaki değeridir. Demek ki $(a \, D_j v) * \kappa_\varepsilon (x)$, $- \int v(y) \, \frac{\partial}{\partial y_j} \big( a(y) \, \kappa_\varepsilon(x - y) \big) dy$'dir ve şu geçerlidir:
$$ R_\varepsilon v(x) = \int v(y) \Big( \big( a(x) - a(y) \big) \, (D_j \kappa_\varepsilon)(x - y) + (D_j a)(y) \, \kappa_\varepsilon(x - y) \Big) dy . $$ {#eq:dbar-commutator-kernel}

*Düzgün bir sınır.* $M = \sup \lvert \nabla a \rvert$ olsun. İntegrandın 0 olmadığı yerde $\lvert x - y \rvert \le \varepsilon$ ve $\lvert a(x) - a(y) \rvert \le M \varepsilon$'dur. Demek ki $k_\varepsilon = M \varepsilon \, \lvert D_j \kappa_\varepsilon \rvert + M \kappa_\varepsilon$ ile $\lvert R_\varepsilon v \rvert \le \lvert v \rvert * k_\varepsilon$'dur. $D_j \kappa_\varepsilon(x) = \varepsilon^{-N-1} (D_j \kappa)(x / \varepsilon)$ olduğundan $k_\varepsilon$'un integrali bütün $\varepsilon$'lar için $C = M \int \lvert D_j \kappa \rvert + M$'dir. Cauchy-Schwarz eşitsizliği gereğince $(\lvert v \rvert * k_\varepsilon)^2 \le C \, (\lvert v \rvert^2 * k_\varepsilon)$'dur. $x$ üzerinden integral alırsak $\lVert R_\varepsilon v \rVert \le C \, \lVert v \rVert$ elde ederiz.

*Pürüzsüz fonksiyonlar.* $w \in C^\infty_c(\mathbb{R}^N)$ olsun. $R_\varepsilon w$'nin iki terimi de düzgün olarak $a \, D_j w$'ye yakınsar ve $\varepsilon \le 1$ için ortak bir kompakt kümenin dışında 0'dır. Demek ki $\lVert R_\varepsilon w \rVert \to 0$'dır.

*Bütün fonksiyonlar.* $v$ ve $\delta > 0$ verilsin; @thm:lcvx-mollifier-density gereğince $\lVert v - w \rVert < \delta$ olan bir $w \in C^\infty_c(\mathbb{R}^N)$ seçelim. O zaman $\lVert R_\varepsilon v \rVert \le C \delta + \lVert R_\varepsilon w \rVert$'dir ve son terim küçük $\varepsilon$'lar için $\delta$'dan küçüktür.
:::

Bu sonuca **komütatörler üzerine Friedrichs lemması** (Friedrichs' lemma on commutators) denir [@friedrichs1944]. @eq:dbar-commutator içindeki terimlerin her biri tek başına $L^2$'de sınırlı olmayabilir. Yalnızca farkları küçüktür.

## Yaklaşım

::: proposition prop:dbar-density (Pürüzsüz formlar yoğundur) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık ve $\varphi \in C^\infty(\Omega)$ gerçek olsun. $\eta_\nu$ ve $\psi$, @lem:dbar-cutoffs içindeki gibi olsun; $T$ ve $S$ de, $q = 1$ ve @eq:dbar-three-weights ağırlıkları için, @def:dbar-weighted tanımındaki operatörler olsun. O zaman her $f \in \operatorname{dom} T^* \cap \operatorname{dom} S$ için, katsayıları $C^\infty_c(\Omega)$'da olan ve $i \to \infty$ iken şunu sağlayan $g_i$ $(0, 1)$-formları vardır:
$$ \lVert g_i - f \rVert_{\varphi_2} + \lVert T^* g_i - T^* f \rVert_{\varphi_1} + \lVert S g_i - S f \rVert_{\varphi_3} \to 0 . $$ {#eq:dbar-graph-norm}
:::

::: proof
**Adım 1: kesme.** $\nu \to \infty$ iken $\eta_\nu f$'nin @eq:dbar-graph-norm koşulunu sağladığını gösterelim. @prop:dbar-adjoint-formula önermesinin 3. maddesi gereğince $\eta_\nu f \in \operatorname{dom} T^*$'dır ve şu geçerlidir:
$$ \lVert T^*(\eta_\nu f) - \eta_\nu T^* f \rVert_{\varphi_1}^2 = \int_\Omega \Big\lvert \sum_{j=1}^n (\partial_j \eta_\nu) \, f_j \Big\rvert^2 e^{\varphi_1 - 2 \varphi_2} \, d\lambda \le \int_\Omega \lvert \bar\partial \eta_\nu \rvert^2 \, \lvert f \rvert^2 e^{- \varphi} \, d\lambda , $$ {#eq:dbar-error-t}
çünkü $2(\varphi_1 - \varphi_2) - \varphi_1 = \varphi_1 - 2 \varphi_2 = - \varphi$'dir ve gerçek bir fonksiyon için $\lvert \partial_j \eta_\nu \rvert = \lvert \bar\partial_j \eta_\nu \rvert$'dür. Ayrıca $\bar\partial(\eta_\nu f) = \eta_\nu \, \bar\partial f + \bar\partial \eta_\nu \wedge f$'dir. $a_j$ ve $f_j$ sayıları için şu geçerlidir:
$$ \sum_{j < k} \lvert a_j f_k - a_k f_j \rvert^2 = \lvert a \rvert^2 \lvert f \rvert^2 - \Big\lvert \sum_{j=1}^n \bar a_j f_j \Big\rvert^2 \le \lvert a \rvert^2 \lvert f \rvert^2 , $$ {#eq:dbar-lagrange}
çarpımları açarsak bunu görürüz. Demek ki $\eta_\nu f \in \operatorname{dom} S$'dir ve şu geçerlidir:
$$ \lVert S(\eta_\nu f) - \eta_\nu S f \rVert_{\varphi_3}^2 \le \int_\Omega \lvert \bar\partial \eta_\nu \rvert^2 \, \lvert f \rvert^2 e^{- \varphi} \, d\lambda . $$ {#eq:dbar-error-s}

Şimdi $\lvert \bar\partial \eta_\nu \rvert^2 e^{-\varphi} \le e^{\psi - \varphi} = e^{-\varphi_2}$'dir. Demek ki iki hatadaki integrandlar da en çok $\lvert f \rvert^2 e^{-\varphi_2}$'dir ve bu, integrallenebilirdir. Her noktada, büyük $\nu$'ler için 0'dırlar. @thm:mct-dominated gereğince iki hata da 0'a yakınsar. Aynı yolla, üç uzayda $\eta_\nu f \to f$, $\eta_\nu T^* f \to T^* f$ ve $\eta_\nu S f \to S f$ olur.

**Adım 2: yumuşatma.** Adım 1 gereğince $f$'nin kompakt bir $L \subset \Omega$ kümesinin dışında 0 olduğunu varsayabiliriz. Küçük $\varepsilon$'lar için, evrişimin her katsayıda alındığı $f * \kappa_\varepsilon$ formları pürüzsüzdür ve $\Omega$'nın ortak bir kompakt alt kümesinin dışında 0'dır. Orada bütün ağırlıklar sınırlıdır, dolayısıyla ağırlıklı normlardaki yakınsama $L^2$'deki yakınsamadır. @prop:lsp-mollify gereğince $f * \kappa_\varepsilon \to f$ olur.

@eq:dbar-adjoint-formula gereğince $T^*$, katsayıları pürüzsüz olan birinci mertebeden bir operatördür ve bu katsayıları bir kesme fonksiyonuyla çarpabiliriz. Türev içeren her terim için @lem:dbar-friedrichs gereğince $T^*(f * \kappa_\varepsilon) - (T^* f) * \kappa_\varepsilon \to 0$ olur. Sıfırıncı mertebeden $b f_j$ terimleri için $b \, (f_j * \kappa_\varepsilon)$ ve $(b f_j) * \kappa_\varepsilon$'un ikisi de $b f_j$'ye yakınsar. $(T^* f) * \kappa_\varepsilon \to T^* f$ olduğundan $T^*(f * \kappa_\varepsilon) \to T^* f$ elde ederiz. $S$ operatörünün katsayıları sabittir, dolayısıyla $S(f * \kappa_\varepsilon) = (S f) * \kappa_\varepsilon \to S f$ olur.
:::

Üç ağırlık iki hata terimi için yapılmıştır: $\lvert \bar\partial \eta_\nu \rvert^2$ çarpanını $\varphi_2$ ile $\varphi$ arasındaki fark karşılar. Bunun bedeli, $\psi$'nin ağırlıklarda kalmasıdır.

::: check chk:dbar-density
1. @prop:dbar-density önermesinin ispatı, bütün $\nu$'ler için aynı $\psi$ ile $\lvert \bar\partial \eta_\nu \rvert^2 \le e^\psi$ olduğunu nerelerde kullanır?
2. $a \in C^\infty_c(\mathbb{R}^N)$ yerine sabit bir $a$ fonksiyonu için @eq:dbar-commutator içindeki $R_\varepsilon v$'yi hesaplayın.
3. $\eta_\nu$'yü önceki gibi alırsak, $\varphi_1 = \varphi_2 = \varphi_3 = 0$ ve $\Omega = \Delta$ ile @eq:dbar-graph-norm içindeki üç terimden hangisi sorun çıkarır?
:::
