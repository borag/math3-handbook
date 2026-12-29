---
title: Ağırlıklı formlar
source: content/N15-several-complex-variables/05-l2-estimates/04-dbar-weights.md
source_hash: "7b1878ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi açık bir $\Omega \subseteq \mathbb{C}^n$ kümesi için Hilbert uzaylarını ve operatörleri seçiyoruz. Her uzay için bir tane olmak üzere üç ağırlık kullanıyoruz. İspatın sınırı olan bir bölge üzerinde yürümesini bu özgürlük sağlar.

## Uzaylar ve operatörler

$\Omega$ üzerinde bir $(0, q)$-form, bir $f = \sum_{\lvert J \rvert = q}' f_J \, d\bar z_J$ toplamıdır. Kesme işareti, $J = (j_1, \ldots, j_q)$'nun yalnızca artan çoklu indisleri taradığını belirtir. Her noktada şu tanımı yapalım:
$$ \lvert f \rvert^2 = {\sum_{\lvert J \rvert = q}}' \lvert f_J \rvert^2 , \qquad \text{özel olarak} \quad \lvert f \rvert^2 = \sum_{j=1}^n \lvert f_j \rvert^2 \ \text{ şunun için: } f = \sum_{j=1}^n f_j \, d\bar z_j . $$ {#eq:dbar-pointwise}

Katsayılar kompakt kümeler üzerinde integrallenebilirse distribüsyondurlar. O zaman $\bar\partial f$, alışılmış formülden distribüsyon türevleriyle elde ettiğimiz, distribüsyonlardan oluşan $(0, q + 1)$-formdur. Demek ki bir $u$ fonksiyonu için $\bar\partial u = f$ denklemi, bütün $j$'ler için şu demektir:
$$ - \int_\Omega u \, \bar\partial_j \beta \, d\lambda = \int_\Omega f_j \, \beta \, d\lambda \qquad \text{şu fonksiyonların hepsi için: } \beta \in C^\infty_c(\Omega) . $$ {#eq:dbar-weak}
Bir $f$ $(0, 1)$-formu için, $\bar\partial f$'de $j < k$ olan $d\bar z_j \wedge d\bar z_k$'nin katsayısı $\bar\partial_j f_k - \bar\partial_k f_j$'dir. Distribüsyon türevleri değişmelidir, dolayısıyla @prop:hsev-dbar içindeki gibi $\bar\partial \bar\partial = 0$'dır.

::: definition def:dbar-weighted (Ağırlıklı uzaylar ve T ile S operatörleri) {lean="none: Mathlib has no differential forms with coefficients in weighted spaces"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun ve $\varphi \colon \Omega \to [-\infty, \infty)$, hemen her yerde sonlu ve $\Omega$'nın her kompakt alt kümesi üzerinde üstten sınırlı, ölçülebilir bir fonksiyon olsun. $L^2_{(0,q)}(\Omega, \varphi)$ **ağırlıklı $L^2$ form uzayı** (weighted $L^2$ space of forms), katsayıları ölçülebilir olan ve şunu sağlayan $f$ $(0, q)$-formlarından oluşur:
$$ \lVert f \rVert_\varphi^2 = \int_\Omega \lvert f \rvert^2 e^{-\varphi} \, d\lambda < \infty . $$
İç çarpımı $(g, f)_\varphi = \int_\Omega \sum_J' \bar g_J f_J \, e^{-\varphi} \, d\lambda$'dır. $q = 0$ için $L^2(\Omega, \varphi)$ yazıyoruz.

$\varphi_1, \varphi_2, \varphi_3 \in C^\infty(\Omega)$ gerçek ve $q \ge 1$ olsun. Şu iki operatörün
$$ L^2_{(0,q-1)}(\Omega, \varphi_1) \xrightarrow{\ T \ } L^2_{(0,q)}(\Omega, \varphi_2) \xrightarrow{\ S \ } L^2_{(0,q+1)}(\Omega, \varphi_3) $$ {#eq:dbar-complex}
ikisi de distribüsyonlar anlamında $\bar\partial$'dir. Burada $\operatorname{dom} T$, birinci uzayda olup $\bar\partial u$'su ikinci uzayda olan bütün $u$'ların kümesidir ve $\operatorname{dom} S$ aynı yolla tanımlanır.
:::

Uzay, $e^{-\varphi} \lambda$ ölçüsü için $L^2$ uzaylarının sonlu bir toplamıdır. Demek ki @thm:lsp-riesz-fischer gereğince bir Hilbert uzayıdır. Kompakt bir küme üzerinde $e^{-\varphi}$ en az pozitif bir sabit kadardır. Bu yüzden her $f \in L^2_{(0,q)}(\Omega, \varphi)$'nin katsayıları $L^2_{\mathrm{loc}}(\Omega)$'dadır, yani her kompakt $K \subset \Omega$ için $L^2(K)$'dedir.

::: proposition prop:dbar-closed (T ve S kapalıdır) {lean="none: not in Mathlib"}
$T$ ve $S$ operatörleri kapalı ve yoğun tanımlıdır ve $\operatorname{ran} T \subseteq \ker S$'dir.
:::

::: proof
Ağırlıklı uzaylarda $u_k \to u$ ve $T u_k \to g$ olsun. O zaman katsayılar her kompakt $K$ için $L^2(K)$'de yakınsar ve @eq:dbar-weak içinde, $u_k$ ve $T u_k$ ile, ya da bir formun katsayıları için aynı denklemde, limite geçebiliriz. Demek ki $\bar\partial u = g$'dir ve $T$ kapalıdır. $S$ için ispat aynıdır.

Katsayıları $C^\infty_c(\Omega)$'da olan her form tanım kümesindedir. Bu formlar yoğundur: $g$, $L^2_{(0,q-1)}(\Omega, \varphi_1)$'de bunların hepsine ortogonalse bütün $\beta \in C^\infty_c(\Omega)$ için $\int \bar g_J \beta \, e^{-\varphi_1} d\lambda = 0$'dır ve @prop:lcvx-function-determined gereğince hemen her yerde $g_J = 0$'dır. Son iddia $\bar\partial \bar\partial = 0$'dır.
:::

::: definition def:dbar-minimal (Minimal çözüm) {lean="none: not in Mathlib"}
$f$, katsayıları $L^2_{\mathrm{loc}}(\Omega)$'da olan bir $(0, q)$-form olsun ve $\bar\partial u = f$'nin $L^2_{(0,q-1)}(\Omega, \varphi)$'de bir çözümü olduğunu varsayalım. $\varphi$ ağırlığı için **$\bar\partial$-denkleminin minimal çözümü** (minimal solution of the $\bar\partial$-equation), bu uzayda olup $\bar\partial h = 0$ olan bütün $h \in L^2_{(0,q-1)}(\Omega, \varphi)$'lere ortogonal olan $u$ çözümüdür.
:::

Bu çözüm vardır ve başkası yoktur. $\bar\partial h = 0$ olan $h$ formları, son ispattaki akıl yürütmeyle, kapalı bir $Z$ alt uzayı oluşturur. $v$ herhangi bir çözüm ve $P$, $Z$ üzerine izdüşüm ise $u = v - P v$, $Z$'ye ortogonal bir çözümdür. Bütün çözümler, $h \in Z$ olmak üzere, $u + h$'dir ve $\lVert u + h \rVert^2 = \lVert u \rVert^2 + \lVert h \rVert^2$'dir. Demek ki $Z$'ye ortogonal olan çözüm yalnızca $u$'dur ve en küçük normlu çözüm de odur. Bu norm, $v$'nin $Z$'ye uzaklığıdır. $q = 1$ için $Z$ uzayı, @lem:dbar-weyl gereğince, $L^2(\Omega, \varphi)$'deki holomorf fonksiyonlardan oluşur. $\varphi = \lvert z \rvert^2$ ile $\mathbb{C}$ üzerinde $\bar z$ fonksiyonu, $f = d\bar z$ için minimal çözümdür.

## T'nin eşleniği

::: proposition prop:dbar-adjoint-formula (Eşlenik için formül) {lean="none: not in Mathlib"}
$q = 1$ ve $f \in L^2_{(0,1)}(\Omega, \varphi_2)$ olsun.

1. $f \in \operatorname{dom} T^*$ ise distribüsyonlar anlamında şu geçerlidir:
$$ T^* f = - e^{\varphi_1} \sum_{j=1}^n \partial_j \big( e^{-\varphi_2} f_j \big) . $$ {#eq:dbar-adjoint-formula}
2. $f_j$'ler $C^1$ sınıfındansa ve destekleri $\Omega$'da kompaktsa $f \in \operatorname{dom} T^*$'dır.
3. $f \in \operatorname{dom} T^*$ ise ve $\eta \in C^\infty_c(\Omega)$ gerçekse $\eta f \in \operatorname{dom} T^*$'dır ve şu geçerlidir:
$$ T^*(\eta f) = \eta \, T^* f - e^{\varphi_1 - \varphi_2} \sum_{j=1}^n (\partial_j \eta) \, f_j . $$ {#eq:dbar-adjoint-cutoff}
:::

::: proof
Madde 1. $\beta \in C^\infty_c(\Omega)$ ve $u = \bar\beta$ olsun. $(T^* f, u)_{\varphi_1} = (f, T u)_{\varphi_2}$'nin karmaşık eşleniği şudur:
$$ \int_\Omega (T^* f) \, \beta \, e^{-\varphi_1} \, d\lambda = \sum_{j=1}^n \int_\Omega f_j \, (\partial_j \beta) \, e^{-\varphi_2} \, d\lambda , $$
çünkü $\bar\partial_j \bar\beta$, $\partial_j \beta$'nın karmaşık eşleniğidir. Sağ taraf, $- \sum \partial_j(e^{-\varphi_2} f_j)$ distribüsyonunun $\beta$'daki değeridir. İddia budur.

Madde 2. $u \in \operatorname{dom} T$ olsun. $\beta_j = \bar f_j \, e^{-\varphi_2}$ fonksiyonları $C^1$ sınıfındandır ve kompakt desteklidir. Yumuşatılmış $\beta_j * \kappa_\varepsilon$ fonksiyonları, birinci türevleriyle birlikte, düzgün olarak $\beta_j$'ye yakınsar (@thm:lcvx-mollifier-density). Demek ki @eq:dbar-weak, $\beta_j$ için geçerlidir ve şu elde edilir:
$$ (f, T u)_{\varphi_2} = \sum_{j=1}^n \int_\Omega \beta_j \, \bar\partial_j u \, d\lambda = - \int_\Omega u \sum_{j=1}^n \bar\partial_j \beta_j \, d\lambda . $$
Son integraldeki toplam sınırlıdır ve kompakt desteklidir, dolayısıyla integral en çok $C \, \lVert u \rVert_{\varphi_1}$'dir.

Madde 3. $u \in \operatorname{dom} T$ olsun. O zaman $\eta u \in \operatorname{dom} T$'dir, çünkü $\bar\partial(\eta u) = \eta \, \bar\partial u + u \, \bar\partial \eta$'dır ve $\eta$ kompakt desteklidir. Demek ki şu geçerlidir:
$$ (\eta f, T u)_{\varphi_2} = (f, T(\eta u))_{\varphi_2} - (f, u \, \bar\partial \eta)_{\varphi_2} = (\eta \, T^* f, u)_{\varphi_1} - \int_\Omega \sum_{j=1}^n \bar f_j \, (\bar\partial_j \eta) \, u \, e^{-\varphi_2} \, d\lambda . $$
$\bar\partial_j \eta$ fonksiyonu, $\partial_j \eta$'nın karmaşık eşleniğidir. Demek ki son integral, $e^{\varphi_1 - \varphi_2} \sum (\partial_j \eta) f_j$ ile $u$'nun $L^2(\Omega, \varphi_1)$'deki çarpımıdır. $\eta$ kompakt destekli olduğundan bu fonksiyonun normu sonludur.
:::

Formül gerekli bir koşuldur, yeterli değildir. @eq:dbar-adjoint-formula eşitliğinin sağ tarafı $L^2(\Omega, \varphi_1)$'de olan bir formun $\operatorname{dom} T^*$'da olması gerekmez.

::: example ex:dbar-boundary-condition (Bir sınır koşulu)
$\mathbb{C}$'de $\Omega = \Delta$ olsun, bütün ağırlıklar 0 olsun ve $f = d\bar z$ olsun. Formül $- \partial 1 = 0$ verir. $f$, $\operatorname{dom} T^*$'da olsaydı bütün $u \in \operatorname{dom} T$ için $(f, T u) = (0, u) = 0$ olurdu. Ama $u = \bar z$ için $(f, T u) = \int_\Delta 1 \, d\lambda = \pi$'dir. Demek ki $f \notin \operatorname{dom} T^*$'dır.
:::

Demek ki $\operatorname{dom} T^*$, $\Omega$'nın sınırında formülün göstermediği bir koşul içerir. Bu güçlüklerin ortadan kalktığı ağırlıklar seçeceğiz.

::: check chk:dbar-weights
1. $n = 2$ ve $f = \bar z_2 \, d\bar z_1$ olsun. $\lvert f \rvert^2$, $\bar\partial f$ ve $\lvert \bar\partial f \rvert^2$'yi hesaplayın.
2. $\varphi_1 = \varphi_2 = \lvert z \rvert^2$ olsun. Katsayıları $C^1$'de olan bir $f$ formu için @eq:dbar-adjoint-formula eşitliğinin sağ tarafını yazın.
3. @ex:dbar-boundary-condition içinde $f = (1 - \lvert z \rvert^2) \, d\bar z$ alın. Formül ne verir ve $(f, T \bar z)$ nedir?
:::
