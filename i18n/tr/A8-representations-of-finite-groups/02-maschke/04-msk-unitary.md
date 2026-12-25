---
title: "Değişmez iç çarpımlar"
source: content/A8-representations-of-finite-groups/02-maschke/04-msk-unitary.md
source_hash: "9b90555b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C}$ ve $\mathbb{R}$ üzerinde Maschke teoreminin ikinci bir ispatı vardır. Bu ispat bir izdüşümün yerine bir iç çarpımın ortalamasını alır ve daha fazlasını verir: sonlu bir grubun her temsilinin bir **değişmez iç çarpım**ı (invariant inner product) vardır.

::: theorem thm:msk-invariant-inner-product (Değişmez iç çarpım)
$V$, sonlu bir $G$ grubunun $\mathbb{C}$ üzerinde sonlu boyutlu bir temsili, $\langle \cdot , \cdot \rangle$ da $V$ üzerinde herhangi bir iç çarpım olsun (A2, @def:cip-hermitian-inner-product). O zaman
$$ \langle u, v \rangle_G = \frac{1}{|G|}\sum_{g \in G} \langle \rho(g)u, \rho(g)v \rangle $$ {#eq:msk-invariant-inner-product}
$V$ üzerinde bir iç çarpımdır ve bütün $h \in G$ ve $u, v \in V$ için $\langle \rho(h)u, \rho(h)v \rangle_G = \langle u, v \rangle_G$ olur.
:::

::: proof
Her terim $v$'ye göre doğrusal ve eşlenik simetriktir, dolayısıyla ortalama da öyledir. $v \neq 0$ için hiçbir $\rho(g)v$ $0$ değildir, dolayısıyla her $\langle \rho(g)v, \rho(g)v \rangle$ terimi pozitiftir ve $\langle v, v \rangle_G > 0$ olur. $h \in G$ için
$$ \langle \rho(h)u, \rho(h)v \rangle_G = \frac{1}{|G|}\sum_{g \in G} \langle \rho(gh)u, \rho(gh)v \rangle = \langle u, v \rangle_G , $$
olur, çünkü $g$, $G$'yi tararken $gh$ de tarar.
:::

::: lean thm:msk-invariant-inner-product
:::

$\mathbb{R}$ üzerinde aynı ispat değişmez bir gerçek iç çarpım verir.

::: definition def:msk-unitary (Üniter temsil)
$\rho$, $G$'nin karmaşık bir $V$ iç çarpım uzayı üzerinde bir temsili olsun. Her $\rho(g)$ üniter bir operatör ise (A2, @def:cip-unitary), yani $\langle \rho(g)u, \rho(g)v \rangle = \langle u, v \rangle$ ise $\rho$'ya $G$'nin bir **üniter temsil**i (unitary representation) denir. Bir matris temsili, her $g$ için $\rho(g)^*\rho(g) = I$ ise üniterdir.
:::

::: lean def:msk-unitary
:::

@thm:msk-invariant-inner-product gereğince $\mathbb{C}$ üzerindeki her temsil $\langle \cdot , \cdot \rangle_G$ için üniterdir. $\langle \cdot , \cdot \rangle_G$ için ortonormal olan bir tabanda matrisler, A2, @thm:cip-unitary-equivalent gereğince üniterdir. Böyle bir tabanı Gram-Schmidt yöntemi (A2, @alg:cip-gram-schmidt) bulur. Demek ki sonlu bir grubun $\mathbb{C}$ üzerindeki her matris temsili üniter bir temsile denktir.

::: corollary cor:msk-unitary-complement (Ortogonal tümleyenler)
$V$ üniter bir temsil ve $W$ bir alt temsil olsun. O zaman $W^{\perp}$ ortogonal tümleyeni bir alt temsildir ve $V = W \oplus W^{\perp}$ olur.
:::

::: proof
$u \in W^{\perp}$, $w \in W$ ve $g \in G$ olsun. O zaman $\rho(g)^{-1}w \in W$ olur; $\rho(g)^{-1}$'in üniter olmasını kullanarak $\langle w, \rho(g)u \rangle = \langle \rho(g)^{-1}w, u \rangle = 0$ buluruz. Demek ki $\rho(g)u \in W^{\perp}$ olur. $V = W \oplus W^{\perp}$ toplamı her iç çarpım uzayında geçerlidir.
:::

::: lean cor:msk-unitary-complement
:::

## Üniter yapılmış üçgen

Üçgenin $v_1, v_2$ tabanındaki tam sayılı matrisleri ortogonal değildir. $\rho(r) = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}$ matrisi $(0, 1)$'i daha uzun bir vektöre, $(-1, -1)$'e gönderir. $\rho(g)^{\mathsf{T}}\rho(g)$'nin altı matris üzerinden ortalamasını almak, $u^*v$ standart iç çarpımı için $\langle \cdot , \cdot \rangle_G$'nin matrisini verir:
$$ H = \frac{1}{6}\sum_{g} \rho(g)^{\mathsf{T}}\rho(g) = \begin{pmatrix} 4/3 & -2/3 \\ -2/3 & 4/3 \end{pmatrix}, \qquad \langle u, v \rangle_G = u^* H v . $$
@fig:msk-ellipse, $\rho(r)$'nin yerinden oynattığı birim çemberi ve altı matrisin hepsinin koruduğu $x^{\mathsf{T}}Hx = 4/3$ elipsini gösterir.

::: figure fig:msk-ellipse {fig=a8-msk-ellipse width=0.95}
$v_1, v_2$ koordinatlarında üçgenin düzlemi. Solda: birim çember ve kesikli olarak $\rho(r)$ altındaki görüntüsü. Sağda: altı matrisin hepsinin koruduğu $x^{\mathsf{T}}Hx = 4/3$ elipsi.
:::

Üniter matrisler elde etmek için, $L = \begin{pmatrix} 2/\sqrt{3} & 0 \\ -1/\sqrt{3} & 1 \end{pmatrix}$ alt üçgen matrisiyle $H = LL^*$ yazın ve $P = L^*$ alın. O zaman $u^*Hv = (Pu)^*(Pv)$ olur; dolayısıyla $P$, $\langle \cdot , \cdot \rangle_G$'yi standart iç çarpıma taşır ve $U(g) = P\rho(g)P^{-1}$ üniterdir. $r$ dönmesi için bu şunu verir:
$$ U(r) = \begin{pmatrix} -1/2 & -\sqrt{3}/2 \\ \sqrt{3}/2 & -1/2 \end{pmatrix} , $$
Bu, $120^\circ$'lik dönmedir.

## Özdeğerler

::: proposition prop:msk-diagonalizable (Birim kökleriyle köşegenleştirilebilir)
$\rho$, $G$'nin $\mathbb{C}$ üzerinde bir temsili ve $g \in G$, mertebesi $n$ olan bir eleman olsun. O zaman $\rho(g)$ köşegenleştirilebilirdir ve özdeğerleri $n$. birim kökleridir.
:::

::: proof
$\rho(g)^n = \rho(g^n) = I$ olduğundan $\rho(g)$'nin minimal polinomu $x^n - 1$'i böler. Bu polinomun $\mathbb{C}$'de birbirinden farklı $n$ kökü, $e^{2\pi i j/n}$ sayıları, vardır. Demek ki minimal polinom, birbirinden farklı köklerle doğrusal çarpanlara ayrılır ve A2, @thm:minp-diagonalizable gereğince $\rho(g)$ köşegenleştirilebilirdir. Her özdeğer minimal polinomun bir köküdür, dolayısıyla bir $n$. birim köküdür.
:::

::: lean prop:msk-diagonalizable
:::

@fig:msk-eigen, $S_4$'ün $\mathbb{C}^4$ üzerindeki $24$ permütasyon matrisinin özdeğerlerini, her devir tipi için bir panelle gösterir. Her iz, sabit noktaların sayısıdır: bir $3$-devir için $1 + 1 + \omega + \omega^2 = 1$ olur. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ kayması köşegenleştirilebilir değildir; dolayısıyla $\mathbb{C}$ üzerinde hiçbir sonlu grup için $\rho(g)$ olamaz.

::: figure fig:msk-eigen {fig=a8-msk-eigen width=0.95}
$S_4$'ün permütasyon matrislerinin birim çember üzerindeki özdeğerleri; birim eleman, bir transpozisyon, bir çift transpozisyon, bir $3$-devir ve bir $4$-devir için. Küçük sayılar katlılıklardır. Bütün özdeğerler birim köküdür.
:::

## Üniter hile

@thm:msk-invariant-inner-product teoreminin ispatı yalnızca, $G$ üzerinden ortalama almanın, $h$ ile kaydırdığımızda değişmeyen bir yolunu gerektirir. Çember ya da $SU(2)$ gibi kompakt bir grup için bu görevi değişmez bir integral görür ve Weyl 1925'te böyle grupların sürekli temsillerinin tam indirgenebilir olduğunu göstermek için onu kullandı. Sonra $SL_2(\mathbb{C})$'ye ve başka karmaşık gruplara geçti; bu grupların holomorf temsilleri kompakt bir alt gruba kısıtlamalarıyla belirlenir. Bu geçişe **üniter hile** (unitary trick) denir. @exr:msk-weyl-compact çember grubunu ele alır.

## Üniter bir biçimi hesaplama

::: algorithm alg:msk-unitarize (Üniter biçim)
Girdi: bütün $g \in G$ için $\mathbb{C}$ üzerinde $\rho(g)$ matrisleri. Çıktı: $H$, tersinir bir $P$ ve $U(g) = P\rho(g)P^{-1}$ üniter matrisleri.

1. $H = \frac{1}{|G|}\sum_g \rho(g)^*\rho(g)$ alın.
2. $H$'yi, $L$ alt üçgen ve köşegeni pozitif olmak üzere $H = LL^*$ biçiminde çarpanlarına ayırın.
3. $P = L^*$ alın ve $H$, $P$ ve $U(g) = P\rho(g)P^{-1}$'i döndürün.
:::

@thm:msk-invariant-inner-product gereğince $H$ matrisi Hermitsel ve pozitif tanımlıdır, dolayısıyla 2. adım A1, @thm:cholesky teoremindeki Cholesky ayrışımıdır. Oradaki ispat gerçek simetrik matrisler içindir ve eşlenikler eklenince Hermitsel matrisler için de işler. Değişmezlik $\rho(g)^*H\rho(g) = H$ olduğunu söyler ve o zaman $U(g)^*U(g) = P^{-*}\rho(g)^*H\rho(g)P^{-1} = P^{-*}HP^{-1} = I$ olur. Maliyet $|G|$ matris çarpımı, bir ayrışım ve $2|G|$ çarpım daha eder.

```go file=examples/A8/maschke/maschke.go region=unitarize
H = make(CMat, n)
for i := range H {
    H[i] = make([]complex128, n)
}
for _, M := range mats {
    MM := cmul(Adjoint(M), M)
    for i := range H {
        for j := range H[i] {
            H[i][j] += MM[i][j] / complex(float64(len(mats)), 0)
        }
    }
}
L := make(CMat, n) // Cholesky: H = L L*, L lower triangular
for i := range L {
    L[i] = make([]complex128, n)
}
for j := 0; j < n; j++ {
    s := H[j][j]
    for k := 0; k < j; k++ {
        s -= L[j][k] * cmplx.Conj(L[j][k])
    }
    L[j][j] = complex(math.Sqrt(real(s)), 0)
    for i := j + 1; i < n; i++ {
        t := H[i][j]
        for k := 0; k < j; k++ {
            t -= L[i][k] * cmplx.Conj(L[j][k])
        }
        L[i][j] = t / L[j][j]
    }
}
P = Adjoint(L)
Pinv := upperInverse(P)
for _, M := range mats {
    U = append(U, cmul(cmul(P, M), Pinv))
}
```

Test bunu üçgenin altı matrisi üzerinde çalıştırır. $H$'yi $10^{-12}$ hatayla yukarıdaki gibi bulur, $U(g)^*U(g) = I$ eşitliğini $10^{-12}$ hatayla kontrol eder ve $U(r)$'nin $120^\circ$'lik dönme olduğunu kontrol eder.

::: check chk:msk-unitary
1. $C_2 = \{1, g\}$, $\mathbb{C}^2$ üzerinde $\rho(g) = \begin{pmatrix} 1 & 1 \\ 0 & -1 \end{pmatrix}$ ile etki etsin. $H = \frac{1}{2}(I + \rho(g)^*\rho(g))$'yi bulun.
2. $g$'nin mertebesi $6$ ise $\rho(g)$'nin özdeğerleri hangi sayılar olabilir?
3. $\mathbb{R}$ üzerinde $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ kayması neden ortogonal bir temsil için $\rho(g)$ olamaz?
:::
