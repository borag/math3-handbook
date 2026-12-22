---
title: Birinci temel form
source: content/G3-curves-and-surfaces/04-first-fundamental-form/01-ffm-definition.md
source_hash: "a560ecbc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yüzey, her teğet düzlemde $\mathbb{R}^3$ uzayının iç çarpımını miras alır. Bir haritada bu iç çarpım, fonksiyonlardan oluşan $2 \times 2$ boyutlu bir matris olur ve bu bölümdeki bütün ölçümler ondan gelir.

## Form ve katsayıları

@def:rsf-tangent-plane ile verilen $T_{\mathbf{p}}S$ teğet düzlemi, $\mathbb{R}^3$ içinde $\mathbf{0}$ noktasından geçen bir düzlemdir. Bu yüzden $\mathbb{R}^3$ uzayının [[inner-product|iç çarpımı]] $\langle \mathbf{w}_1, \mathbf{w}_2 \rangle = \mathbf{w}_1 \cdot \mathbf{w}_2$ ona kısıtlanabilir.

::: definition def:ffm-first-fundamental-form (Birinci temel form)
$S$ regüler bir yüzey ve $\mathbf{p} \in S$ olsun. $S$ yüzeyinin $\mathbf{p}$ noktasındaki **birinci temel form**u (first fundamental form), $T_{\mathbf{p}}S$ üzerinde $I_{\mathbf{p}}(\mathbf{w}) = \langle \mathbf{w}, \mathbf{w} \rangle = \lVert \mathbf{w} \rVert^2$ ile verilen [[quadratic-form|kuadratik form]]dur.
:::

::: lean def:ffm-first-fundamental-form
:::

$I_{\mathbf{p}}$ formu, $T_{\mathbf{p}}S$ üzerindeki iç çarpımı $2\langle \mathbf{w}_1, \mathbf{w}_2 \rangle = I_{\mathbf{p}}(\mathbf{w}_1 + \mathbf{w}_2) - I_{\mathbf{p}}(\mathbf{w}_1) - I_{\mathbf{p}}(\mathbf{w}_2)$ eşitliğiyle belirler. İkisine de birinci temel form deriz.

$\mathbf{x} \colon U \to S$, $\mathbf{x}(u, v) = \mathbf{p}$ olan bir parametrizasyon olsun. @thm:rsf-tangent-plane gereğince her $\mathbf{w} \in T_{\mathbf{p}}S$ vektörü tek bir $(a, b)$ ikilisi için $a\,\mathbf{x}_u + b\,\mathbf{x}_v$ biçimindedir ve
$$ I_{\mathbf{p}}(a\,\mathbf{x}_u + b\,\mathbf{x}_v) = E a^2 + 2F ab + G b^2 , \qquad E = \langle \mathbf{x}_u, \mathbf{x}_u \rangle , \quad F = \langle \mathbf{x}_u, \mathbf{x}_v \rangle , \quad G = \langle \mathbf{x}_v, \mathbf{x}_v \rangle . $$ {#eq:ffm-efg}
$U$ üzerindeki $E$, $F$, $G$ pürüzsüz fonksiyonları, $\mathbf{x}$ haritasında **birinci temel formun katsayıları**dır (coefficients of the first fundamental form). Matris biçiminde,
$$ I_{\mathbf{p}}(\mathbf{w}) = \begin{pmatrix} a & b \end{pmatrix} M \begin{pmatrix} a \\ b \end{pmatrix} , \qquad M = \begin{pmatrix} E & F \\ F & G \end{pmatrix} = J^{\mathsf{T}} J , $$ {#eq:ffm-matrix}
Burada $J$, sütunları $\mathbf{x}_u$ ve $\mathbf{x}_v$ olan $3 \times 2$ matristir. Sütunlar bağımsız olduğundan $M$ [[positive-definite|pozitif tanımlı]]dır. Determinantı şudur:
$$ EG - F^2 = \lVert \mathbf{x}_u \rVert^2 \lVert \mathbf{x}_v \rVert^2 - \langle \mathbf{x}_u, \mathbf{x}_v \rangle^2 = \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert^2 > 0 . $$ {#eq:ffm-gram}
Ortadaki eşitlik, [[cross-product|vektörel çarpım]] için Lagrange özdeşliğidir. @exr:ffm-lean bunu Lean ile kontrol eder. Klasik kitaplar formu $ds^2 = E\,du^2 + 2F\,du\,dv + G\,dv^2$ diye yazar. Bu, parametrelerdeki küçük bir $(du, dv)$ adımının uzunluğunun karesidir.

## İlk örnekler

::: example ex:ffm-plane (Düzlem ve silindir)
1. Bir düzlemin $\mathbf{x}(u, v) = \mathbf{p}_0 + u\,\mathbf{e}_1 + v\,\mathbf{e}_2$ haritasında, $\mathbf{e}_1$ ve $\mathbf{e}_2$ ortonormal olduğunda, $E = 1$, $F = 0$, $G = 1$ olur.
2. [[polar-coordinates|Kutupsal koordinatlar]]daki düzlemde, $r > 0$ için $\mathbf{x}(r, \theta) = (r\cos\theta, r\sin\theta, 0)$ ise $\mathbf{x}_r = (\cos\theta, \sin\theta, 0)$ ve $\mathbf{x}_\theta = (-r\sin\theta, r\cos\theta, 0)$ olur. Böylece $E = 1$, $F = 0$ ve $G = r^2$ bulunur.
3. $\mathbf{x}(u, v) = (\cos u, \sin u, v)$ silindirinde $\mathbf{x}_u = (-\sin u, \cos u, 0)$ ve $\mathbf{x}_v = (0, 0, 1)$ olur. Böylece $E = 1$, $F = 0$, $G = 1$ bulunur, yani düzlemdekiyle aynıdır.
:::

Düzlemin gösterdiği gibi, aynı yüzeyin farklı haritalarda katsayıları farklıdır. Düzlem ile silindirin gösterdiği gibi, iki farklı yüzeyin katsayıları aynı olabilir. İkinci olguyu @sec:ffm-isometries açıklar.

::: example ex:ffm-sphere (Küre)
Boylam $\theta$ ve enlem $\varphi$ ile verilen @eq:rsf-spherical haritasında $\mathbf{x}_\theta = (-\cos\varphi\sin\theta, \cos\varphi\cos\theta, 0)$ ve $\mathbf{x}_\varphi = (-\sin\varphi\cos\theta, -\sin\varphi\sin\theta, \cos\varphi)$ olur. Böylece şunu buluruz:
$$ E = \cos^2\varphi , \qquad F = 0 , \qquad G = 1 . $$ {#eq:ffm-sphere}
Bir meridyen boyunca $d\varphi$ adımının uzunluğu $d\varphi$'dir. Bir paralel boyunca $d\theta$ adımının uzunluğu ise $\cos\varphi\,d\theta$'dır, çünkü paralel, yarıçapı $\cos\varphi$ olan bir çemberdir. @eq:rsf-stereo-inverse stereografik haritasında, @eq:rsf-stereo-metric gereğince $E = G = 4/(1 + u^2 + v^2)^2$ ve $F = 0$ olur.
:::

## Dönel yüzeyler, helikoit ve katenoit

::: proposition prop:ffm-revolution (Dönel yüzeyler)
Profil eğrisi $(f(v), g(v))$ olan bir dönel yüzeyin @eq:rsf-revolution haritasında şunlar sağlanır:
$$ E = f^2 , \qquad F = 0 , \qquad G = f'^2 + g'^2 . $$
Profil eğrisi birim hızlıysa $G = 1$ olur.
:::

::: proof
$\mathbf{x}_u = (-f\sin u, f\cos u, 0)$ ve $\mathbf{x}_v = (f'\cos u, f'\sin u, g')$ elde ederiz. Böylece $E = f^2$, $F = -ff'\sin u\cos u + ff'\sin u\cos u = 0$ ve $G = f'^2 + g'^2$ olur.
:::

::: lean prop:ffm-revolution
:::

Küre, $f = \cos v$, $g = \sin v$ durumudur. $f = A + R\cos v$ ve $g = R\sin v$ olan [[torus|simit]]te $E = (A + R\cos v)^2$, $F = 0$ ve $G = R^2$ olur.

::: example ex:ffm-catenoid (Katenoit ve helikoit)
$\mathbf{x}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$ katenoidi, $f = \cosh v$ ve $g = v$ olan dönel yüzeydir. @prop:ffm-revolution gereğince $E = \cosh^2 v$, $F = 0$ ve $G = \sinh^2 v + 1 = \cosh^2 v$ olur.

$c = 1$ için @ex:rsf-ruled helikoidinde $v$ yerine $\sinh v$ parametresini alırsak $\mathbf{y}(u, v) = (\sinh v\cos u, \sinh v\sin u, u)$ elde ederiz. Kısmi türevleri şunlardır:
$$ \mathbf{y}_u = (-\sinh v\sin u, \ \sinh v\cos u, \ 1) , \qquad \mathbf{y}_v = (\cosh v\cos u, \ \cosh v\sin u, \ 0) . $$
Böylece $E = \sinh^2 v + 1 = \cosh^2 v$, $F = 0$ ve $G = \cosh^2 v$ olur. İki haritanın katsayıları aynıdır.
:::

## Harita değişimi

$\bar{\mathbf{x}} = \mathbf{x} \circ \boldsymbol{\phi}$ ikinci bir harita olsun. Burada $\boldsymbol{\phi}(\bar u, \bar v) = (u, v)$, @thm:rsf-change-of-parameters ile verilen parametre değişimidir ve [[jacobian-matrix|Jacobi matrisi]] $D\boldsymbol{\phi}$'dir. Zincir kuralı, kısmi türev matrisleri için $\bar J = J\,D\boldsymbol{\phi}$ verir. Bu yüzden @eq:ffm-matrix gereğince şunlar bulunur:
$$ \bar M = (D\boldsymbol{\phi})^{\mathsf{T}} M \, D\boldsymbol{\phi} , \qquad \bar E \bar G - \bar F^2 = (EG - F^2) \, (\det D\boldsymbol{\phi})^2 . $$ {#eq:ffm-change}
Düzlemde $\boldsymbol{\phi}(r, \theta) = (r\cos\theta, r\sin\theta)$, birim matris $M$'yi, köşegeni @ex:ffm-plane içindeki gibi $1, r^2$ olan matrise götürür. @eq:ffm-change içindeki ikinci formül, alanların haritaya bağlı olmamasının nedenidir (@sec:ffm-area).

::: check chk:ffm-definition
1. $\mathbf{x}(u, v) = (u, v, h(u, v))$ grafik haritası için $E$, $F$, $G$ değerlerini bulun.
2. $r > 0$ için $\mathbf{x}(r, \theta) = (r\cos\theta, r\sin\theta, r)$ konisi bir dönel yüzeydir. Katsayılarını bulun.
:::
