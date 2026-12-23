---
title: Geri çekme
source: content/N2-multivariable-calculus/16-differential-forms/05-df-pullback.md
source_hash: "a7a9fbbd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tek değişkenli yerine koyma kuralı şöyle yazılır: $\int_{\varphi(a)}^{\varphi(b)} f(y) \, dy = \int_a^b f(\varphi(x)) \, \varphi'(x) \, dx$. $y$ yerine $\varphi(x)$, $dy$ yerine $\varphi'(x) \, dx$ yazarız. Geri çekme, çok değişkenli formlar için aynı işi yapar.

## Tanım

$U \subseteq \mathbb{R}^m$ ve $V \subseteq \mathbb{R}^n$ açık olsun. $U$ üzerindeki koordinatlar $x_1, \dots, x_m$, $V$ üzerindeki koordinatlar $y_1, \dots, y_n$ olsun. $\boldsymbol{\varphi} = (\varphi_1, \dots, \varphi_n) \colon U \to V$ pürüzsüz olsun.

::: definition def:pullback-form (Bir formun geri çekmesi)
$V$ üzerindeki bir $\omega = \sum_I a_I \, dy_I$ $k$-formunun $\boldsymbol{\varphi}$ ile **geri çekme**si (pullback), $U$ üzerindeki şu $k$-formdur:
$$ \boldsymbol{\varphi}^{*} \omega = \sum_I (a_I \circ \boldsymbol{\varphi}) \; d\varphi_{i_1} \wedge \dots \wedge d\varphi_{i_k} , \qquad d\varphi_i = \sum_{j=1}^{m} \frac{\partial \varphi_i}{\partial x_j} \, dx_j . $$ {#eq:df-pullback}
$V$ üzerindeki bir $f$ fonksiyonu için $\boldsymbol{\varphi}^{*} f = f \circ \boldsymbol{\varphi}$ olur.
:::

::: lean def:pullback-form
:::

Yani katsayılarda $\mathbf{y} = \boldsymbol{\varphi}(\mathbf{x})$ yazarız ve $dy_i$ yerine $d\varphi_i$ koyarız. $d\varphi_i$'nin bir $\mathbf{v}$ vektöründeki değeri, $D\boldsymbol{\varphi}(\mathbf{x}) \, \mathbf{v}$ vektörünün $i$. koordinatıdır. @prop:df-wedge-rules önermesinin 3. maddesiyle bu, geri çekmenin anlamını verir:
$$ (\boldsymbol{\varphi}^{*} \omega)(\mathbf{x})(\mathbf{v}_1, \dots, \mathbf{v}_k) = \omega(\boldsymbol{\varphi}(\mathbf{x}))\big( D\boldsymbol{\varphi}(\mathbf{x}) \, \mathbf{v}_1, \dots, D\boldsymbol{\varphi}(\mathbf{x}) \, \mathbf{v}_k \big) . $$ {#eq:df-pullback-value}
Geri çekme, $\mathbf{x}$ noktasındaki vektörleri ölçmek için onları türevle ileri taşır ve görüntülerini $\omega$ ile ölçer (@fig:df-pullback). @eq:df-pullback denkleminden $\boldsymbol{\varphi}^{*}(\alpha \wedge \beta) = \boldsymbol{\varphi}^{*} \alpha \wedge \boldsymbol{\varphi}^{*} \beta$ çıkar. @eq:df-pullback-value denkleminden ve $D(\boldsymbol{\psi} \circ \boldsymbol{\varphi}) = D\boldsymbol{\psi} \, D\boldsymbol{\varphi}$ zincir kuralından (@thm:chain-rule-rn) $(\boldsymbol{\psi} \circ \boldsymbol{\varphi})^{*} \omega = \boldsymbol{\varphi}^{*}(\boldsymbol{\psi}^{*} \omega)$ çıkar.

::: figure fig:df-pullback {fig=n2-pullback width=0.95}
$\mathbf{P}(r, \theta) = (r \cos\theta, r \sin\theta)$ kutupsal dönüşümü. (a) Tanım kümesi, $(r, \theta) = (1.5, 0.6)$ noktasındaki $\mathbf{e}_1$, $\mathbf{e}_2$ vektörleri ve ızgaranın küçük bir hücresi. (b) Görüntü: hücre bir halka parçasına dönüşür ve $D\mathbf{P}$, $\mathbf{e}_1$ ile $\mathbf{e}_2$'yi $(\cos\theta, \sin\theta)$ ve $r(-\sin\theta, \cos\theta)$ vektörlerine götürür. Bunların paralelkenarının alanı $r = 1.5$'tir, bu yüzden $\mathbf{P}^{*}(dx \wedge dy) = r \, dr \wedge d\theta$.
:::

::: example ex:df-polar-pullback (Kutupsal koordinatlar)
@def:polar-map tanımındaki $\mathbf{P}$ kutupsal dönüşümü için, $x = r \cos\theta$ ve $y = r \sin\theta$ olmak üzere,
$$ \mathbf{P}^{*} dx = \cos\theta \, dr - r \sin\theta \, d\theta , \qquad \mathbf{P}^{*} dy = \sin\theta \, dr + r \cos\theta \, d\theta . $$
Bunların kama çarpımı $r \cos^2\theta \, dr \wedge d\theta - r \sin^2\theta \, d\theta \wedge dr = r \, dr \wedge d\theta$ olur. $r$ çarpanı, kutupsal integraldeki çarpandır (@thm:polar-integral).
:::

## Geri çekme ve d

::: theorem thm:pullback-commutes-d (Geri çekme d ile değişmelidir)
$\boldsymbol{\varphi} \colon U \to V$ dönüşümü $C^2$ sınıfından olsun ve $\omega$, $V$ üzerinde $C^1$ sınıfından bir $k$-form olsun. O zaman $\boldsymbol{\varphi}^{*}(d\omega) = d(\boldsymbol{\varphi}^{*} \omega)$ olur.
:::

::: proof
$V$ üzerindeki bir $f$ fonksiyonu için zincir kuralı şunu verir:
$$ \boldsymbol{\varphi}^{*}(df) = \sum_{i=1}^{n} \Big( \frac{\partial f}{\partial y_i} \circ \boldsymbol{\varphi} \Big) \sum_{j=1}^{m} \frac{\partial \varphi_i}{\partial x_j} \, dx_j = \sum_{j=1}^{m} \frac{\partial (f \circ \boldsymbol{\varphi})}{\partial x_j} \, dx_j = d(f \circ \boldsymbol{\varphi}) . $$
Şimdi $\omega = a \, dy_I$ olsun. O zaman $\boldsymbol{\varphi}^{*} \omega = (a \circ \boldsymbol{\varphi}) \, d\varphi_{i_1} \wedge \dots \wedge d\varphi_{i_k}$ olur. Her $d\varphi_i$ tamdır, bu yüzden @thm:d-squared-zero gereğince $d(d\varphi_i) = 0$ ve @eq:df-d-product çarpım kuralı $d(d\varphi_{i_1} \wedge \dots \wedge d\varphi_{i_k}) = 0$ verir. Çarpım kuralını bir kez daha uygulayıp fonksiyonlar için bulduğumuz sonucu kullanırsak,
$$ d(\boldsymbol{\varphi}^{*} \omega) = d(a \circ \boldsymbol{\varphi}) \wedge d\varphi_{i_1} \wedge \dots \wedge d\varphi_{i_k} = \boldsymbol{\varphi}^{*}(da) \wedge \boldsymbol{\varphi}^{*}(dy_I) = \boldsymbol{\varphi}^{*}(da \wedge dy_I) = \boldsymbol{\varphi}^{*}(d\omega) . $$
:::

::: lean thm:pullback-commutes-d
:::

## Değişken değiştirme

$m = n$ olsun. $V$ üzerindeki $n$ dereceli bir form $g \, dy_1 \wedge \dots \wedge dy_n$ biçimindedir. @prop:df-wedge-rules önermesinin 3. maddesini $\mathbf{e}_1, \dots, \mathbf{e}_n$ vektörlerine uygularsak $d\varphi_1 \wedge \dots \wedge d\varphi_n = \det D\boldsymbol{\varphi} \; dx_1 \wedge \dots \wedge dx_n$ buluruz ve böylece
$$ \boldsymbol{\varphi}^{*}\big( g \, dy_1 \wedge \dots \wedge dy_n \big) = (g \circ \boldsymbol{\varphi}) \, \det D\boldsymbol{\varphi} \; dx_1 \wedge \dots \wedge dx_n . $$ {#eq:df-pullback-det}
Kompakt bir Jordan ölçülebilir $D$ kümesi için $n$ dereceli bir formun integralini şöyle tanımlarız:
$$ \int_D g \, dx_1 \wedge \dots \wedge dx_n = \int_D g , $$ {#eq:df-integral-top}
burada sağdaki, Bölüm 10'daki integraldir. Çarpanların $x_1, \dots, x_n$ sırası önemlidir: $\int_D g \, dx_2 \wedge dx_1 \wedge \dots = -\int_D g$. Şimdi $\boldsymbol{\varphi}$, $U$ üzerinde $\det D\boldsymbol{\varphi} > 0$ olan bir difeomorfizma olsun. O zaman @thm:change-of-variables teoremi, @eq:df-pullback-det ile birlikte, $n$ dereceli her sürekli $\omega$ formu için şunu söyler:
$$ \int_{\boldsymbol{\varphi}(D)} \omega = \int_D \boldsymbol{\varphi}^{*} \omega $$ {#eq:df-cov-forms}
$U$ üzerinde $\det D\boldsymbol{\varphi} < 0$ ise sağ tarafa eksi işareti gelir. @eq:cov-formula denklemindeki mutlak değerin yerini determinantın işareti alır. Bu işaret, $\boldsymbol{\varphi}$'nin yönlendirmeyi koruduğunu mu yoksa tersine mi çevirdiğini söyler.

Boyut 1'de @eq:df-cov-forms formülü yerine koyma kuralıdır. Bir $\boldsymbol{\gamma} \colon [a, b] \to U$ eğrisi bir 1-formu $\boldsymbol{\gamma}^{*} \omega = \omega(\boldsymbol{\gamma}(t))(\boldsymbol{\gamma}'(t)) \, dt$ olarak geri çeker, bu yüzden @eq:df-line-integral denklemi $\int_{\boldsymbol{\gamma}} \omega = \int_{[a, b]} \boldsymbol{\gamma}^{*} \omega$ der. $(\boldsymbol{\gamma} \circ \varphi)^{*} = \varphi^{*} \boldsymbol{\gamma}^{*}$ kuralı ve yerine koyma kuralı birlikte, eğrisel integrallerin parametre değişimi altında değişmediğini verir (@thm:line-integral-reparametrization).

::: check chk:df-pullback
1. $\boldsymbol{\varphi}(u, v) = (u^2, uv)$ olsun. $\boldsymbol{\varphi}^{*}(x \, dy)$ ifadesini hesaplayın.
2. $\boldsymbol{\varphi}(u, v) = (u + v, u - v)$ olsun. $\boldsymbol{\varphi}^{*}(dx \wedge dy)$ ifadesini hesaplayın. $\boldsymbol{\varphi}$ yönlendirmeyi koruyor mu?
:::
