---
title: Hörmander teoremi
source: content/N15-several-complex-variables/05-l2-estimates/07-dbar-theorem.md
source_hash: "c2173c27"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi bölge, tüketme fonksiyonuyla devreye giriyor. Kestirimin sağ tarafıyla başlıyoruz.

## f'nin büyüklüğü

$\varphi \in C^\infty(\Omega)$, Levi formu her noktada pozitif tanımlı olan gerçek bir fonksiyon olsun. Tek değişkende kestirimin sağ tarafı $\lvert f \rvert^2 / \varphi_{z \bar z}$'nin integraliydi. Çok değişkende bir matrise böleriz. $\varphi^{j \bar k}$'ler, $\sum_k \varphi^{j \bar k} \varphi_{l \bar k} = \delta_{jl}$ olan sayılar olsun; burada $\delta_{jl}$, $j = l$ için 1, aksi hâlde 0'dır. Bir $f$ $(0, 1)$-formu için şu tanımı yapalım:
$$ \lvert f \rvert_\varphi^2 = \sum_{j,k=1}^n \varphi^{j \bar k} \, \bar f_j f_k . $$ {#eq:dbar-levi-norm}
$\varphi = t \lvert z \rvert^2$ için bu, $\lvert f \rvert^2 / t$'dir.

::: lemma lem:dbar-levi-norm (Bir Levi formu için norm) {lean="none: not in Mathlib"}
Her noktada ve bütün $g = (g_1, \ldots, g_n) \in \mathbb{C}^n$ için
$$ \Big\lvert \sum_{j=1}^n \bar f_j \, g_j \Big\rvert^2 \le \lvert f \rvert_\varphi^2 \; \sum_{j,k=1}^n \varphi_{j \bar k} \, g_j \bar g_k , $$ {#eq:dbar-levi-cauchy}
eşitsizliği geçerlidir ve $\lvert f \rvert_\varphi^2$, bu özelliği taşıyan en küçük sayıdır. $\Lambda$, $(\varphi_{j \bar k})$ matrisinin en büyük özdeğeri ise $\lvert f \rvert^2 \le \Lambda \, \lvert f \rvert_\varphi^2$'dir.
:::

::: proof
Levi formu, $\mathbb{C}^n$ üzerindeki $[v, g] = \sum_{j,k} \varphi_{j \bar k} \, g_j \bar v_k$ iç çarpımına aittir. $v$, $\bar v_k = \sum_l \varphi^{l \bar k} \bar f_l$ olan vektör olsun. O zaman $\sum_k \varphi_{j \bar k} \, \bar v_k = \bar f_j$'dir, dolayısıyla bütün $g$'ler için $[v, g] = \sum_j \bar f_j \, g_j$'dir. Ters matris de Hermitseldir, dolayısıyla $v_j = \sum_k \varphi^{j \bar k} f_k$ ve şu geçerlidir:
$$ [v, v] = \sum_{j=1}^n \bar f_j \, v_j = \lvert f \rvert_\varphi^2 . $$
Şimdi @eq:dbar-levi-cauchy, $\lvert [v, g] \rvert^2 \le [v, v] \, [g, g]$ Cauchy-Schwarz eşitsizliğidir. $g = v$ için iki taraf eşittir. $g = f$ için $\lvert f \rvert^4 \le \lvert f \rvert_\varphi^2 \, \Lambda \, \lvert f \rvert^2$ elde ederiz.
:::

Demek ki $\lvert f \rvert_\varphi^2$ aynı zamanda $g \ne 0$'lar üzerinde $\lvert \sum \bar f_j g_j \rvert^2 / L_\varphi(z; g)$'nin maksimumudur. Dolayısıyla Levi formu büyürse $\lvert f \rvert_\varphi$ küçülür.

## Teorem

::: theorem thm:dbar-hormander (Hörmander $L^2$ teoremi) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey olsun ve $\varphi \in C^\infty(\Omega)$, Levi formu her noktada pozitif tanımlı olan gerçek bir fonksiyon olsun. $f$, katsayıları ölçülebilir olan bir $(0, 1)$-form olsun ve @lem:dbar-levi-norm içindeki $\lvert f \rvert_\varphi$ ile şunları sağlasın:
$$ \int_\Omega \lvert f \rvert_\varphi^2 \, e^{-\varphi} \, d\lambda < \infty , \qquad \bar\partial f = 0 \ \text{ distribüsyonlar anlamında.} $$
O zaman distribüsyonlar anlamında $\bar\partial u = f$ olan ve şunu sağlayan bir $u \in L^2(\Omega, \varphi)$ vardır:
$$ \int_\Omega \lvert u \rvert^2 e^{-\varphi} \, d\lambda \le \int_\Omega \lvert f \rvert_\varphi^2 \, e^{-\varphi} \, d\lambda . $$ {#eq:dbar-hormander}
:::

Bu, **Hörmander $L^2$ teoremi**dir (Hörmander's $L^2$ theorem) [@hormander1965; @hormander1990]. $\Omega$ kümesinin bağlantılı ya da sınırlı olması gerekmez ve $\Omega = \mathbb{C}^n$ olabilir. $\Lambda$ ve $e^\varphi$ kompakt kümeler üzerinde sınırlı olduğundan @lem:dbar-levi-norm gereğince $f$'nin katsayıları $L^2_{\mathrm{loc}}(\Omega)$'dadır. Demek ki $\bar\partial f$ anlamlıdır. İspatın dört adımı vardır.

1. Pürüzsüz bir $p$ tüketme fonksiyonu, $\Omega_a = \{ z \in \Omega : p(z) < a \}$ kümeleri ve $\Omega_{a+1}$ üzerinde $\psi = 0$ olan kesme fonksiyonları alın.
2. $\varphi$ yerine $\varphi + \chi(p)$ koyun; burada $\chi$, @fig:dbar-layers içindeki gibi, $a$'ya kadar 0 olan ve ondan sonra hızlı büyüyen dışbükey bir fonksiyondur.
3. Temel kestirimi ve @lem:dbar-functional lemmasını kullanın. Bu, $\Omega$ üzerinde, $\Omega_a$ üzerinde bir sınırı olan bir $u_a$ çözümü verir.
4. $a \to \infty$ yapın ve bir zayıf limit alın.

::: figure fig:dbar-layers {fig=n15-dbar-layers width=0.8}
$\Omega$ içinde $\Omega_a$ ve $\Omega_{a+1}$ kümeleri. $\Omega_a$ üzerinde ağırlık $\varphi$'dir. $\Omega_a$'nın dışında $\chi(p)$ fonksiyonu büyür, $\Omega_{a+1}$'in dışında $\psi$ de pozitif olabilir.
:::

::: proof
$N^2$, @eq:dbar-hormander eşitsizliğinin sağ tarafı olsun ve önce $a > 0$ ile $\varepsilon > 0$'ı sabit tutalım.

**Adım 1.** @thm:plsh-exhaustion gereğince Levi formu pozitif tanımlı olan ve her $c$ için $\{ p \le c \}$'nin kompakt olduğu bir $p \in C^\infty(\Omega)$ vardır. $\eta_\nu$ ve $\psi$'yi, $K = \{ p \le a + 1 \}$ için, @lem:dbar-cutoffs lemmasından alalım. Demek ki, @fig:dbar-layers içindeki gibi, $\Omega_{a+1}$ üzerinde $\psi = 0$'dır.

**Adım 2.** $\Lambda(z)$, $(\varphi_{j \bar k}(z))$'nin en büyük özdeğeri ve $\mu(z) > 0$, $p$'nin matrisinin en küçük özdeğeri olsun. İkisi de süreklidir. $(-\infty, a]$ üzerinde $\chi = 0$ olan, $\chi' \ge 0$, $\chi'' \ge 0$ ve $p \ge a + 1$ olan bütün noktalarda şunları sağlayan bir $\chi \in C^\infty(\mathbb{R})$ arıyoruz:
$$ \chi(p) \ge 2 \psi + \log(1 + \Lambda) , \qquad \chi'(p) \, \mu \ge \Big( 1 + \frac1\varepsilon \Big) \lvert \partial \psi \rvert^2 . $$ {#eq:dbar-chi}
$t \in \mathbb{R}$ için $m(t)$, $2\psi + \log(1 + \Lambda)$'nın ve $(1 + \frac1\varepsilon) \lvert \partial \psi \rvert^2 / \mu$'nün kompakt $\{ p \le t \}$ kümesi üzerindeki maksimumlarının toplamı olsun; bu küme boşsa $m(t)$ 0 olsun. Bu, $t$'nin sonlu ve artan bir fonksiyonudur. $(-\infty, a]$ üzerinde $h = 0$ ve $t \ge a + \frac12$ için $h(t) \ge 2 m(t + 1)$ olan artan bir $h \in C^\infty(\mathbb{R})$ vardır: uzunluğu $\frac12$ olan her aralıkta bir tane olmak üzere pürüzsüz basamakları toplarız. $t \ge a$ için $\chi(t) = \int_a^t h(s) \, ds$ ve $t < a$ için 0 olsun. $t \ge a + 1$ için $\chi'(t) = h(t) \ge m(t)$ ve $\chi(t) \ge \int_{t - 1/2}^t h \ge m(t)$'dir. Bu, @eq:dbar-chi koşulunu verir.

$\Phi = \varphi + \chi(p)$ olsun. Şu ağırlıkları
$$ \varphi_1 = \Phi - 2 \psi , \qquad \varphi_2 = \Phi - \psi , \qquad \varphi_3 = \Phi $$
ve bunlar için, $q = 1$ ile, $T$ ve $S$ operatörlerini alıyoruz. @eq:plsh-levi-chi gereğince $\chi(p)$'nin Levi formu en az $\chi'(p) \, \mu \, \lvert w \rvert^2$'dir. $p < a + 1$ olan yerde $\psi = 0$ ve $\partial \psi = 0$'dır. Demek ki bütün $\Omega$ üzerinde şu geçerlidir:
$$ L_\Phi(z; w) - \Big( 1 + \frac1\varepsilon \Big) \lvert \partial \psi \rvert^2 \lvert w \rvert^2 \ge L_\varphi(z; w) \ge 0 . $$ {#eq:dbar-absorbed}

**Adım 3.** *$f$ formu $\ker S$'dedir.* $\{ p \ge a + 1 \}$ üzerinde, @eq:dbar-chi gereğince, $\lvert f \rvert^2 e^{-\varphi_2} \le \Lambda \, \lvert f \rvert_\varphi^2 \, e^{-\varphi} \, e^{\psi - \chi(p)} \le \lvert f \rvert_\varphi^2 \, e^{-\varphi}$'dir. Kompakt $\{ p \le a + 1 \}$ kümesi üzerinde $\Lambda$ fonksiyonu sınırlıdır. Demek ki $f \in L^2_{(0,1)}(\Omega, \varphi_2)$'dir ve $\bar\partial f = 0$, $f \in \operatorname{dom} S$ ve $S f = 0$ demektir.

*Dual eşitsizlik.* $g \in \operatorname{dom} T^* \cap \ker S$ olsun. $\Phi$ ağırlığı için @cor:dbar-estimate sonucunun 2. maddesi ve @eq:dbar-absorbed gereğince şu geçerlidir:
$$ \int_\Omega L_\varphi(z; g(z)) \, e^{-\Phi} \, d\lambda \le (1 + \varepsilon) \, \lVert T^* g \rVert_{\varphi_1}^2 . $$
$\Omega$ üzerinde $2\psi \le \chi(p)$ olduğundan $e^{-\varphi_2} = e^{-\varphi - \chi(p) + \psi} \le e^{-\varphi/2} \, e^{-\Phi/2}$'dir. @eq:dbar-levi-cauchy ve integraller için Cauchy-Schwarz eşitsizliğiyle şu elde edilir:
$$ \lvert (f, g)_{\varphi_2} \rvert^2 \le \left( \int_\Omega \lvert f \rvert_\varphi \, L_\varphi(z; g)^{1/2} \, e^{-\varphi/2} e^{-\Phi/2} \, d\lambda \right)^2 \le N^2 \int_\Omega L_\varphi(z; g) \, e^{-\Phi} \, d\lambda \le (1 + \varepsilon) \, N^2 \, \lVert T^* g \rVert_{\varphi_1}^2 . $$ {#eq:dbar-dual-hormander}
@lem:dbar-functional gereğince $\Omega$ üzerinde $\bar\partial u_a = f$ ve $\lVert u_a \rVert_{\varphi_1}^2 \le (1 + \varepsilon) N^2$ olan bir $u_a$ vardır. $\Omega_a$ üzerinde $\varphi_1 = \varphi$'dir, dolayısıyla şu geçerlidir:
$$ \int_{\Omega_a} \lvert u_a \rvert^2 e^{-\varphi} \, d\lambda \le (1 + \varepsilon) \, N^2 . $$ {#eq:dbar-local-bound}

**Adım 4.** $m = 1, 2, \ldots$ için $a = m$ ve $\varepsilon = \frac1m$ alalım ve çözüm için $u_m$ yazalım. $b \in \mathbb{N}$'yi sabit tutalım. $m \ge b$ için $u_m$ fonksiyonları, ayrılabilir $L^2(\Omega_b, \varphi)$ Hilbert uzayında sınırlıdır. @prop:wtop-sequential gereğince bir alt dizi orada zayıf yakınsar. Bir $(u_{m_i})$ köşegen dizisi bunu bütün $b$'ler için yapar. $b$ ve $b + 1$ için olan limitler $\Omega_b$ üzerinde uyuşur, dolayısıyla $\Omega$ üzerinde bir $u$ fonksiyonu oluştururlar. @cor:wtop-lower-semicontinuous gereğince şu geçerlidir:
$$ \int_{\Omega_b} \lvert u \rvert^2 e^{-\varphi} \, d\lambda \le \liminf_{i \to \infty} \int_{\Omega_b} \lvert u_{m_i} \rvert^2 e^{-\varphi} \, d\lambda \le N^2 . $$
$b \to \infty$ yapar ve @thm:mct-monotone teoremini kullanırız: bu, @eq:dbar-hormander eşitsizliğidir.

*Denklem.* $\beta \in C^\infty_c(\Omega)$ olsun. Desteği bir $\Omega_b$'nin içindedir ve $\bar\partial_j \beta$, $e^{-\varphi}$ ile $L^2(\Omega_b, \varphi)$'deki bir fonksiyonun çarpımıdır. Demek ki $- \int u_{m_i} \, \bar\partial_j \beta \, d\lambda = \int f_j \, \beta \, d\lambda$ eşitliği zayıf limit için de doğru kalır.
:::

@fig:dbar-limit içinde çözümler gittikçe büyüyen kümeler üzerinde sınırlıdır. @def:dbar-minimal tanımındaki minimal çözüm de sınırı sağlar.

::: figure fig:dbar-limit {fig=n15-dbar-limit width=0.75}
Bir taslak çizim: $\Omega$'yı temsil eden bir aralık üzerinde üç çözüm, $u_1, u_2, u_3$. $u_m$ çözümü $\Omega_m$'nin dışında büyük olabilir.
:::

## Dejenere bir Levi formu

Ağırlık yalnızca çoklu alt harmonikse Levi formu bazı yönlerde 0 olabilir ve bir ters matris yoktur. $\lvert f \rvert_\varphi^2$'nin ikinci betimlemesini kullanıyoruz.

::: corollary cor:dbar-degenerate (Levi formu yarı tanımlı olan bir ağırlık) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey ve $\varphi \in C^\infty(\Omega)$ çoklu alt harmonik olsun. $f$, katsayıları ölçülebilir olan bir $(0, 1)$-form olsun ve $H \ge 0$, $\Omega$ üzerinde, hemen her $z$ için şunu sağlayan ölçülebilir bir fonksiyon olsun:
$$ \Big\lvert \sum_{j=1}^n \bar f_j(z) \, w_j \Big\rvert^2 \le H(z) \sum_{j,k=1}^n \varphi_{j \bar k}(z) \, w_j \bar w_k \qquad \text{şu vektörlerin hepsi için: } w \in \mathbb{C}^n . $$ {#eq:dbar-h-condition}
$\int_\Omega H e^{-\varphi} d\lambda < \infty$ ise ve distribüsyonlar anlamında $\bar\partial f = 0$ ise şunları sağlayan bir $u \in L^2(\Omega, \varphi)$ vardır:
$$ \bar\partial u = f \qquad \text{ve} \qquad \int_\Omega \lvert u \rvert^2 e^{-\varphi} \, d\lambda \le \int_\Omega H \, e^{-\varphi} \, d\lambda . $$
:::

::: proof
$w = f(z)$ ile $\lvert f \rvert^2 \le \Lambda H$ elde ederiz. Demek ki katsayılar $L^2_{\mathrm{loc}}(\Omega)$'dadır. $s > 0$ için $\varphi_s = \varphi + s \lvert z \rvert^2$ olsun. Bunun Levi formu, $\varphi$'nin Levi formu ile $s \lvert w \rvert^2$'nin toplamıdır ve $\varphi$'nin Levi formu @prop:plsh-levi-form gereğince $\ge 0$'dır. Demek ki pozitif tanımlıdır ve @lem:dbar-levi-norm gereğince $\lvert f \rvert_{\varphi_s}^2 \le H$'dir. @thm:dbar-hormander, $\bar\partial u_s = f$ olan ve şunu sağlayan bir $u_s$ verir:
$$ \int_\Omega \lvert u_s \rvert^2 e^{-\varphi - s \lvert z \rvert^2} \, d\lambda \le \int_\Omega H \, e^{-\varphi - s \lvert z \rvert^2} \, d\lambda \le \int_\Omega H \, e^{-\varphi} \, d\lambda . $$
Demek ki $v_s = u_s \, e^{-s \lvert z \rvert^2 / 2}$ fonksiyonları $L^2(\Omega, \varphi)$'de sınırlıdır. Bir $s \to 0$ dizisi için bir $u$'ya zayıf yakınsarlar ve $u$'nun normunun sınırı aynıdır. $\beta \in C^\infty_c(\Omega)$ için $\int u_s \, \bar\partial_j \beta \, d\lambda = \int v_s \, e^{s \lvert z \rvert^2 / 2} \, \bar\partial_j \beta \, d\lambda \to \int u \, \bar\partial_j \beta \, d\lambda$'dır, çünkü $\beta$'nın desteği üzerinde $e^{s \lvert z \rvert^2/2} \to 1$ yakınsaması düzgündür. Demek ki $\bar\partial u = f$'dir.
:::

$(1, 1)$-formların diliyle @eq:dbar-h-condition koşulu $i \bar f \wedge f \le H \, i \partial \bar\partial \varphi$ der. $n = 1$ için bu, $\lvert f \rvert^2 \le H \varphi_{z \bar z}$'dir.

::: check chk:dbar-theorem
1. @thm:dbar-hormander teoreminin ispatı $\Omega$'nın sözde dışbükey olduğunu nerede kullanır?
2. @eq:dbar-chi içindeki $\log(1 + \Lambda)$ terimine neden ihtiyacımız var?
3. $n = 2$ ve $\varphi = \lvert z_1 \rvert^2 + 2 \lvert z_2 \rvert^2$ olsun. $f = 3 \, d\bar z_1 + 4 \, d\bar z_2$ için $\lvert f \rvert_\varphi^2$'yi hesaplayın.
4. $n = 2$ ve $\varphi = \lvert z_1 \rvert^2$ olsun. Hangi sabit $f$ formları için @cor:dbar-degenerate içindeki gibi bir $H$ fonksiyonu vardır?
:::
