---
title: Klasik teoremler
source: content/G4-manifolds/09-integration-stokes/06-stk-classical.md
source_hash: "ead24427"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S^2$ küresinin dış normalli üst yarım küresini $H$ ile gösterelim ve $z$ ekseni etrafında dönen $\mathbf{F} = (-y, x, 0)$ alanını alalım. Bu alanın rotasyoneli $(0, 0, 2)$ olur. Rotasyonelin $H$ içinden akısı $\iint_H 2 N_z \, dA$ ifadesidir ve $N_z \, dA$, $H$'nin $xy$ düzlemindeki gölgesinin alanıdır, bu yüzden akı $2\pi$ olur. Ekvator boyunca, yukarıdan bakıldığında saat yönünün tersine gidildiğinde, $\mathbf{F} \cdot d\mathbf{r} = (\sin^2 t + \cos^2 t) \, dt$ olur ve eğrisel integral de $2\pi$ eder. Bu, N2'deki Stokes teoremidir. Bu kısım, bunun @thm:stk-stokes olduğunu ve Green ile Gauss teoremlerinin de öyle olduğunu gösterir.

## Sözlük

$\mathbb{R}^3$ içindeki bir açık kümede Bölüm 8, bir $\mathbf{F}$ vektör alanını $\omega_{\mathbf{F}} = F_1 \, dx + F_2 \, dy + F_3 \, dz$ 1-formuyla ve $\Phi_{\mathbf{F}} = i_{\mathbf{F}} \, \mathrm{vol}$ 2-formuyla eşleştirdi. Bir $g$ fonksiyonunu da $g \, \mathrm{vol}$ 3-formuyla eşleştirdi. O zaman $d$, gradyan, rotasyonel ve diverjanstır (@prop:dfm-grad-curl-div). Bu formların integralleri, vektör analizinin integralleridir.

::: lemma lem:stk-dictionary (Eğrisel integraller ve akılar) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
1. Birim teğeti $\mathbf{T}$ olan yönlendirilmiş kompakt bir $C$ eğrisi için $\int_C \omega_{\mathbf{F}} = \int_C \mathbf{F} \cdot \mathbf{T} \, ds$ olur.
2. Yönlendirmesinin birim normali $\mathbf{N}$ olan yönlendirilmiş kompakt bir $S$ yüzeyi için $\iota^*\Phi_{\mathbf{F}} = (\mathbf{F} \cdot \mathbf{N}) \, dA$ olur. Burada $dA = \iota^*(i_{\mathbf{N}} \mathrm{vol})$ alan formudur. Demek ki $\int_S \Phi_{\mathbf{F}} = \iint_S \mathbf{F} \cdot \mathbf{N} \, dA$ olur, yani akı.
:::

::: proof
1. Pozitif bir $c(t)$ haritasında $c^*\omega_{\mathbf{F}} = \mathbf{F}(c) \cdot c' \, dt$ olur ve $c' = |c'| \mathbf{T}$ eşitliği vardır. $|c'| \, dt$ ise yay uzunluğudur.
2. $p \in S$ noktasında $\mathbf{F} = (\mathbf{F} \cdot \mathbf{N}) \mathbf{N} + \mathbf{T}$ yazın; burada $\mathbf{T} \in T_pS$ olur. $v, w \in T_pS$ için $(i_{\mathbf{T}} \mathrm{vol})(v, w) = \det(\mathbf{T}, v, w) = 0$ olur, çünkü bir düzlemin üç vektörü bağımlıdır. Böylece $\iota^*\Phi_{\mathbf{F}} = (\mathbf{F} \cdot \mathbf{N}) \, \iota^*(i_{\mathbf{N}} \mathrm{vol})$ olur. $\iota^*(i_{\mathbf{N}}\mathrm{vol})$ formu @prop:stk-level-set-orientable içindeki alan formudur ve pozitif bir $\psi$ haritasında $|\psi_u \times \psi_v| \, du \wedge dv$ olur, yani N2'deki alan elemanıdır.
:::

## Üç teorem

$\mathbb{R}^n$ içinde sınırı pürüzsüz kompakt bölge, $\mathbb{R}^n$ içinde sınırı olan bir $n$-manifold olan kompakt bir $D$ kümesidir. Kapalı yuvar, dairesel halka ve dolu simit buna örnektir. Bölge, $\mathbb{R}^n$'nin yönlendirmesini taşır ve sınırı kompakt bir hiperyüzeydir. @fig:stk-classical üç durumu yan yana gösterir.

::: figure fig:stk-classical {fig=g4-stk-classical width=1.0}
Üç boyutta tek bir teorem. (a) $a$'dan $b$'ye bir eğri; $\int_C df = f(b) - f(a)$. (b) Delikli bir düzlem bölgesi; dış sınır saat yönünün tersine, iç sınır saat yönünde. Green teoremi için. (c) Sınırında dış normali olan katı bir bölge. Diverjans teoremi için. Her panelde sınır, @def:stk-boundary-orientation içindeki yönlendirmeyi taşır.
:::

::: proposition prop:stk-green (Green teoremi) {lean="none: Mathlib has the divergence theorem only for rectangles and boxes"}
$D \subseteq \mathbb{R}^2$ sınırı pürüzsüz kompakt bir bölge olsun ve $P$ ile $Q$, $D$'nin yakınında pürüzsüz olsun. O zaman şu eşitlik geçerlidir:
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dx \, dy , $$
burada $\partial D$, sınır yönlendirmesini taşır: her sınır eğrisi, $D$ solunda kalacak biçimde gider.
:::

::: proof
@thm:stk-stokes teoremini $\omega = P \, dx + Q \, dy$ formuna uygulayın; $d\omega = (Q_x - P_y) \, dx \wedge dy$ olur. Dışa doğru normali $N$ olan bir sınır noktasında, $(N, v)$ saat yönünün tersine dönüyorsa $v$ teğet vektörü pozitiftir. O zaman $v$, $N$'nin saat yönünün tersine $\pi/2$ döndürülmüşüdür ve $D$ solda kalacak biçimde sınır boyunca gösterir.
:::

Bu, sınırı pürüzsüz bölgeler için N2'deki @thm:green-general teoremidir: dış eğri saat yönünün tersine, iç eğriler saat yönünde gider, @fig:stk-boundary içindeki gibi.

::: proposition prop:stk-gauss (Gauss diverjans teoremi) {lean="none: Mathlib has the divergence theorem only for rectangles and boxes"}
$D \subseteq \mathbb{R}^3$ sınırı pürüzsüz kompakt bir bölge olsun ve dış birim normali $\mathbf{N}$ olsun. $\mathbf{F}$ de $D$'nin yakınında pürüzsüz bir vektör alanı olsun. O zaman
$$ \iiint_D \operatorname{div} \mathbf{F} \, dV = \iint_{\partial D} \mathbf{F} \cdot \mathbf{N} \, dA . $$ {#eq:stk-gauss}
:::

::: proof
@thm:stk-stokes teoremini $\Phi_{\mathbf{F}}$ formuna uygulayın; $d\Phi_{\mathbf{F}} = (\operatorname{div} \mathbf{F}) \, \mathrm{vol}$ olur. Sınır yönlendirmesi dış normali ilk sıraya koyar, yani bu, $\partial D$'nin $\mathbf{N}$ ile yönlendirmesidir. @lem:stk-dictionary da $\int_{\partial D} \Phi_{\mathbf{F}}$ integralini akıya çevirir.
:::

Bu, N2'deki @thm:gauss-general teoremini sınırı pürüzsüz bölgeler için yeniden elde eder. Küp gibi ayrıtlı bölgeler, @sec:stk-stokes içindeki gibi köşeli manifoldlardır.

::: proposition prop:stk-classical-stokes (Yüzeyler için Stokes teoremi) {lean="none: the proof needs the Stokes theorem on manifolds, which Mathlib does not have"}
$S \subseteq \mathbb{R}^3$ sınırı olan, kompakt, yönlendirilmiş bir yüzey olsun ve yönlendirmesinin birim normali $\mathbf{N}$ olsun. $\mathbf{F}$ de $S$'nin yakınında pürüzsüz bir vektör alanı olsun. O zaman şu eşitlik geçerlidir:
$$ \iint_S (\operatorname{curl} \mathbf{F}) \cdot \mathbf{N} \, dA = \int_{\partial S} \mathbf{F} \cdot \mathbf{T} \, ds , $$
burada $\mathbf{T}$, sınır yönlendirmesinin birim teğetidir: $\mathbf{N} \times \mathbf{T}$, $S$'nin içine doğru gösterir.
:::

::: proof
@thm:stk-stokes teoremini $S$ üzerinde $\iota^*\omega_{\mathbf{F}}$ formuna uygulayın; $d\omega_{\mathbf{F}} = \Phi_{\operatorname{curl} \mathbf{F}}$ olur. İki tarafta da @lem:stk-dictionary sonucunu kullanın. $p \in \partial S$ noktasında $\mathbf{n}$, $S$'nin dışa doğru vektörü olsun ve $S$'ye teğet olsun. $(\mathbf{n}, \mathbf{T})$, $T_pS$ içinde pozitifse $\mathbf{T}$ pozitiftir. Bu da $\det(\mathbf{N}, \mathbf{n}, \mathbf{T}) > 0$ demektir, yani $\mathbf{T} = \mathbf{N} \times \mathbf{n}$ olur. O zaman $\mathbf{N} \times \mathbf{T} = -\mathbf{n}$ olur ve $S$'nin içine doğru gösterir.
:::

Bu, N2'deki @thm:stokes-surface teoremidir, yani sağ el kuralıdır: başınız $\mathbf{N}$ yönünde olacak biçimde $\partial S$ boyunca yürüyün; $S$ solunuzda kalır. Green, Gauss ve Stokes teoremleri ile gradyanların eğrisel integrali için temel teorem, formlar hakkında tek bir teoremdir.

## Her iki taraf bilgisayarla

::: algorithm alg:stk-stokes-check (Stokes teoreminin her iki tarafı)
girdi: $\mathbb{R}^3$ üzerinde bir polinom vektör alanı $\mathbf{F}$; bir bölge: üst yarım küre, $x^2 + y^2 = 1$, $0 \le z \le h$ silindirinin yan yüzü ya da $R > r$ yarıçaplı dolu simit.

1. $\operatorname{curl} \mathbf{F}$ ve $\operatorname{div} \mathbf{F}$ ifadelerini polinomlar olarak kesin biçimde hesaplayın.
2. Sol taraf: $d\omega$ formunun geri çekmesinin, ölçüsü sıfır olan bir kümeyi dışarıda bırakan bir haritada integralini alın (@lem:stk-null-sets). Yarım küre ve silindir için küresel ve silindirik haritada $d\omega_{\mathbf{F}} = \Phi_{\operatorname{curl} \mathbf{F}}$ olur. Dolu simit için Jacobi determinantı $\rho(R + \rho \cos v)$ olan $(\rho, u, v)$ haritasında $d\Phi_{\mathbf{F}} = (\operatorname{div} \mathbf{F}) \, \mathrm{vol}$ olur.
3. Sağ taraf: $\omega$ formunun her sınır bileşeni üzerinde, sınır yönlendirmesiyle integralini alın. Ekvator, yukarıdan bakıldığında saat yönünün tersine gider. Silindirin alt çemberi saat yönünün tersine, üst çemberi saat yönünde gider. Simit için $\mathbf{F}$ alanının dış normalle akısını alın.

çıktı: her iki taraf; bunlar, kuadratür hatası farkıyla eşittir.
:::

```go file=examples/G4/integrate/integrate.go region=stokes
// HemisphereStokes returns both sides of Stokes's theorem for the 1-form F . dx on the upper hemisphere z >= 0 of
// S^2 with the outward normal (alg:stk-stokes-check): the integral of d(F . dx) = Phi_{curl F} over the hemisphere,
// in spherical coordinates, and the integral of F . dx along the equator run counterclockwise seen from above.
func HemisphereStokes(F PolyField, m, n int) (lhs, rhs float64) {
    G := F.Curl().Field()
    lhs = Quad2(func(phi, th float64) float64 {
        p := Vec{math.Sin(phi) * math.Cos(th), math.Sin(phi) * math.Sin(th), math.Cos(phi)}
        return G(p).Dot(p) * math.Sin(phi)
    }, 0, math.Pi/2, 0, 2*math.Pi, m, n)
    c, dc := circle(1, 0)
    rhs = LineIntegral(F.Field(), c, dc, 0, 2*math.Pi, m, n)
    return
}
```

Bileşenleri en çok $4$. dereceden polinom olan üç rastgele alan için iki taraf, her üç bölgede ve ayrıca bir diski çıkarılmış simitte de $10^{-10}$ hassasiyetle eşit çıkar (@exr:stk-compute). $(-y, x, 0)$ alanı için yarım kürede her iki taraf $2\pi$ olur.

::: check chk:stk-classical
1. @prop:stk-gauss sonucunu kullanarak $\mathbf{F} = (x, y, z)$ alanının birim küreden akısını bulun.
2. Dışa doğru normalli silindirin yan yüzünde (@alg:stk-stokes-check), üst çember yukarıdan bakıldığında neden saat yönünde gider?
3. $\frac{1}{2}(x \, dy - y \, dx)$ formunun sınır integralinden yararlanarak birim disk $D$ için $\iint_D dx \, dy$ değerini hesaplayın.
:::
