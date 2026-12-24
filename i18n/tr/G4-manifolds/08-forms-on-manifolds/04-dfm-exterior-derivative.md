---
title: Dış türev
source: content/G4-manifolds/08-forms-on-manifolds/04-dfm-exterior-derivative.md
source_hash: "bc9a61b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ içindeki bir açık kümede N2, dış türevi koordinatlardaki formülüyle tanımlamıştı (@def:exterior-derivative):
$$ d\Big( \sum_I \omega_I \, dx^I \Big) = \sum_I d\omega_I \wedge dx^I = \sum_I \sum_{j=1}^n \frac{\partial \omega_I}{\partial x^j} \, dx^j \wedge dx^I . $$ {#eq:dfm-d-coordinates}
$\mathbb{R}^3$ üzerinde bu formül gradyanı, rotasyoneli ve diverjansı verir. Bir manifold üzerinde aynı formülü bir haritada kullanmak isteriz ve bu kısım, hiçbir haritayı adlandırmayan bir $d$ tarifiyle iki haritanın aynı sonucu verdiğini gösterir.

## $\mathbb{R}^3$ içinde üç örnek

$f = x^2 y + z$ alın. O zaman şu bulunur:
$$ df = 2xy \, dx + x^2 \, dy + dz , \qquad d(df) = (2x - 2x) \, dx \wedge dy = 0 , $$
çünkü $dx \wedge dz$ ve $dy \wedge dz$ içeren terimlerin katsayısı $0$'dır. Dönme alanının iş formu $-y \, dx + x \, dy$ için $d(-y \, dx + x \, dy) = -dy \wedge dx + dx \wedge dy = 2 \, dx \wedge dy$ bulunur. @eq:dfm-area-form-r3 içindeki $\Phi = x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$ formu için şu bulunur:
$$ d\Phi = dx \wedge dy \wedge dz + dy \wedge dz \wedge dx + dz \wedge dx \wedge dy = 3 \, dx \wedge dy \wedge dz . $$ {#eq:dfm-d-phi}
@fig:dfm-table bu üç hesabı vektör analizinin işlemleriyle birlikte tek bir tabloya yerleştirir.

::: figure fig:dfm-table {fig=g4-dfm-table width=1.0}
$\mathbb{R}^3$ üzerinde dış türev. Üst satır, $\mathbb{R}^3$ üzerindeki formların $\Omega^0 \to \Omega^1 \to \Omega^2 \to \Omega^3$ zinciridir. Her okun üzerinde $d$, altında gradyan, rotasyonel ve diverjans vardır. Alt satırların her biri bir formu zincir boyunca izler. Birincisi $x^2 y + z$ fonksiyonudur, diferansiyelinin $d$'si $0$'dır. İkincisi dönme alanının iş formu $-y \, dx + x \, dy$'dir, bunun $d$'si $2 \, dx \wedge dy$ olur ve bu, $(0, 0, 2)$ rotasyonelinin akı formudur. Üçüncüsü konum alanının akı formu $x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$'dir, bunun $d$'si $3 \, dx \wedge dy \wedge dz$ olur.
:::

## Manifold üzerinde dış türev

Bir manifold üzerinde $d$, üç özelliğiyle belirlenir.

::: theorem thm:dfm-exterior-derivative (d'nin varlığı ve tekliği) {lean="none: Mathlib has the exterior derivative only for forms on normed spaces"}
$M$ pürüzsüz bir manifold olsun. $k \ge 0$ için şu özellikleri sağlayan tek bir doğrusal dönüşüm ailesi $d \colon \Omega^k(M) \to \Omega^{k+1}(M)$ vardır:

1. bir $f$ fonksiyonu için $df$, $f$'nin diferansiyelidir;
2. $\alpha \in \Omega^k(M)$ ve $\beta \in \Omega^l(M)$ için $d(\alpha \wedge \beta) = d\alpha \wedge \beta + (-1)^k \, \alpha \wedge d\beta$;
3. bir $f$ fonksiyonu için $d(df) = 0$.

Her haritada $d$, @eq:dfm-d-coordinates ile verilir.
:::

::: proof
$d$, üç özelliği sağlayan doğrusal dönüşümlerden oluşan bir aile olsun. Önce $d$ yereldir: bir $U$ açık kümesinde $\omega = 0$ ise $U$ üzerinde $d\omega = 0$ olur. $p \in U$ için, $p$ yakınında $1$ olan ve desteği $U$ içinde bulunan bir $\psi$ tümsek fonksiyonu alın (@def:pou-bump). O zaman $\psi \omega = 0$ olur, yani $\omega = (1 - \psi) \omega$. $k = 0$ için özellik 2 gereğince $d\omega = d(1 - \psi) \wedge \omega + (1 - \psi) \, d\omega$ olur. $\omega_p = 0$ ve $\psi(p) = 1$ olduğundan iki terim de $p$ noktasında sıfırdır.

Sonra $d$, her $(U, (x^i))$ haritasında @eq:dfm-d-coordinates formülüne uyar. $p \in U$ ve yukarıdaki gibi bir $\psi$ tümsek fonksiyonu seçin. $0$ ile genişletilen $\psi x^i$ ve $\psi \omega_I$ fonksiyonları $M$ üzerinde pürüzsüzdür. $\tilde{\omega} = \sum_I (\psi \omega_I) \, d(\psi x^{i_1}) \wedge \dots \wedge d(\psi x^{i_k})$ formu $p$ yakınında $\omega$'ya eşittir, dolayısıyla $p$ yakınında $d\omega = d\tilde{\omega}$ olur. Özellik 2 ve 3 ile $k$ üzerinden tümevarımla, $g^j$ fonksiyonları için $d\big( dg^1 \wedge \dots \wedge dg^k \big) = 0$ olur. Sonra özellik 2, $d\big( f \, dg^1 \wedge \dots \wedge dg^k \big) = df \wedge dg^1 \wedge \dots \wedge dg^k$ verir. $p$ yakınında $\psi = 1$ olduğundan $(d\omega)_p = \sum_I (d\omega_I)_p \wedge dx^I|_p$ olur. Bu, tekliği ispatlar.

Varlık için, her haritada $\Omega(U)$ üzerinde $d_U$'yu @eq:dfm-d-coordinates ile tanımlayın. @eq:tgt-df-coordinates, N2'nin çarpım kuralı (@prop:df-d-product) ve ikinci kısmi türevlerin simetrisi gereğince $d_U$, $U$ üzerinde üç özelliği sağlar. İkinci bir $V$ haritası için $d_U$ ve $d_V$ ikisi de $U \cap V$ üzerinde üç özelliği sağlar. Bu yüzden, $U \cap V$ manifolduna uygulanan teklik gereğince orada aynıdırlar. Böylece $p$ noktasındaki herhangi bir $U$ haritası için $(d\omega)_p = (d_U \omega)_p$ iyi tanımlıdır. Bu form pürüzsüzdür ve üç özellik haritalarda kontrol edilebildiği için onları sağlar.
:::

::: definition def:dfm-exterior-derivative (Dış türev) {lean="none: Mathlib has the exterior derivative only for forms on normed spaces"}
@thm:dfm-exterior-derivative içindeki $d \colon \Omega^k(M) \to \Omega^{k+1}(M)$ dönüşümleri ailesine, $M$ için **manifold üzerinde dış türev** (exterior derivative on a manifold) denir.
:::

$d(df) = 0$ kuralı bütün formlara genişler.

::: theorem thm:dfm-dd-zero (d'den sonra d sıfırdır) {lean="none: Mathlib has the exterior derivative only for forms on normed spaces"}
$M$ üzerindeki her $k$-form $\omega$ için $d(d\omega) = 0$ olur.
:::

::: proof
Bir haritada çalışın; orada $d\omega = \sum_I d\omega_I \wedge dx^I$ olur. Özellik 2 gereğince $d(d\omega) = \sum_I \big( d(d\omega_I) \wedge dx^I - d\omega_I \wedge d(dx^I) \big)$ bulunur. İlk terim özellik 3 gereğince $0$'dır. İkinci terim için, özellik 2 ve $d(dx^i) = 0$ gereğince $d(dx^I) = 0$ olur.
:::

$\mathbb{R}^n$ üzerinde özellik 3, @thm:d-squared-zero ispatındaki gibi, ikinci türevlerin $\partial_i \partial_j f = \partial_j \partial_i f$ simetrisidir.

## d geri çekmeyle değişmelidir

Formülün haritaya bağlı olmamasının ikinci bir nedeni daha vardır. Harita değişimi, $\mathbb{R}^n$ içindeki açık kümeler arasında bir $\tau$ difeomorfizmasıdır ve iki haritadaki bileşenler $\tau^*$ geri çekmesiyle ilişkilidir. N2, geri çekmenin $d$ ile değişmeli olduğunu ispatlamıştı (@thm:pullback-commutes-d). Bu yüzden bir haritadaki formül, diğer haritadaki formüle geri çekilir. Aynı şey manifoldların bütün pürüzsüz dönüşümleri için geçerlidir.

::: theorem thm:dfm-pullback-d (Geri çekme d ile değişmelidir) {lean="none: Mathlib has the exterior derivative only for forms on normed spaces"}
$F \colon M \to N$ pürüzsüz ve $\omega \in \Omega^k(N)$ olsun. O zaman $F^*(d\omega) = d(F^*\omega)$ olur.
:::

::: proof
İki taraf da yereldir, bu yüzden $\omega = \sum_I \omega_I \, dy^I$ olacak şekilde haritalarda çalışabiliriz. @eq:dfm-pullback-coordinates gereğince $F^*\omega = \sum_I (\omega_I \circ F) \, dF^{i_1} \wedge \dots \wedge dF^{i_k}$ olur. Her $dF^i$ bir fonksiyonun $d$'sidir, dolayısıyla çarpım kuralı ve @thm:dfm-dd-zero şunu verir:
$$ d(F^*\omega) = \sum_I d(\omega_I \circ F) \wedge dF^{i_1} \wedge \dots \wedge dF^{i_k} = \sum_I F^*(d\omega_I) \wedge F^*(dy^I) = F^*(d\omega) , $$
burada son iki eşitlik @sec:dfm-pullback kısmındaki kural 4 ve kural 2'den gelir.
:::

Bir altmanifoldun $\iota \colon S \to M$ içerme dönüşümü için teorem $d(\iota^*\omega) = \iota^*(d\omega)$ der: bir formun kısıtlamasının türevini almak için önce türev alın, sonra kısıtlayın. Örneğin $S^2$'nin alan formu $\omega = \iota^*\Phi$'dir ve @eq:dfm-d-phi gereğince $d\omega = \iota^*(3 \, dx \wedge dy \wedge dz)$ olur. Bu $0$'dır, çünkü bir yüzey üzerinde sıfırdan farklı $3$-form yoktur.

## Gradyan, rotasyonel ve diverjans

$\mathbb{R}^3$ üzerinde bir $\mathbf{F} = (F_1, F_2, F_3)$ vektör alanı bir $1$-form ve bir $2$-form verir; bunlar iş formu ve akı formudur:
$$ \omega_{\mathbf{F}} = F_1 \, dx + F_2 \, dy + F_3 \, dz , \qquad \Phi_{\mathbf{F}} = F_1 \, dy \wedge dz + F_2 \, dz \wedge dx + F_3 \, dx \wedge dy . $$
$\mathrm{vol} = dx \wedge dy \wedge dz$ yazın. @eq:dfm-area-form-r3 içindeki $\Phi$ formu, konum alanının akı formudur.

::: proposition prop:dfm-grad-curl-div (Gradyan, rotasyonel ve diverjans) {lean="none: this library has not stated it yet"}
$\mathbb{R}^3$ içindeki bir açık kümede bir $f$ fonksiyonu ve bir $\mathbf{F}$ vektör alanı için şunlar geçerlidir:
$$ df = \omega_{\nabla f} , \qquad d\omega_{\mathbf{F}} = \Phi_{\operatorname{curl} \mathbf{F}} , \qquad d\Phi_{\mathbf{F}} = (\operatorname{div} \mathbf{F}) \, \mathrm{vol} . $$ {#eq:dfm-grad-curl-div}
Dolayısıyla $d \circ d = 0$, $\operatorname{curl} \nabla f = 0$ ve $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$ olduğunu söyler.
:::

::: proof
Üç formül, @eq:dfm-d-coordinates formülünden gelen N2'nin @eq:df-grad-curl-div eşitlikleridir. Sonra @thm:dfm-dd-zero gereğince $\Phi_{\operatorname{curl} \nabla f} = d\omega_{\nabla f} = d(df) = 0$ ve $(\operatorname{div} \operatorname{curl} \mathbf{F}) \, \mathrm{vol} = d\Phi_{\operatorname{curl} \mathbf{F}} = d(d\omega_{\mathbf{F}}) = 0$ olur.
:::

@fig:dfm-table içindeki tablo bu önermedir. N2 aynı zinciri @fig:df-forms-table içinde çizmişti. Formlar her manifold üzerinde anlamlıdır, vektör alanları ise metriği ve yönlendirmesiyle $\mathbb{R}^3$'e ihtiyaç duyar.

## Koordinatsız bir formül

$d\omega$'nın iki vektör alanı üzerindeki değerinin içinde hiçbir harita bulunmayan bir formülü vardır.

::: proposition prop:dfm-invariant-formula (Değişmez formül) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
Bir $1$-form $\omega$ ve $M$ üzerindeki $X$ ile $Y$ vektör alanları için
$$ d\omega(X, Y) = X\big( \omega(Y) \big) - Y\big( \omega(X) \big) - \omega([X, Y]) . $$ {#eq:dfm-invariant-formula}
:::

::: proof
İki taraf da $\omega$'da toplamsaldır ve yereldir. Her noktanın yakınında $\omega$, $g$ bir koordinat olmak üzere $f \, dg$ biçimindeki formların toplamıdır. Bu yüzden $\omega = f \, dg$ alın. O zaman $d\omega = df \wedge dg$ olur ve sol taraf $(Xf)(Yg) - (Yf)(Xg)$ eder. Sağ tarafta $\omega(Y) = f \, Yg$ ve $\omega(X) = f \, Xg$ olduğundan sağ taraf şudur:
$$ (Xf)(Yg) + f \, X(Yg) - (Yf)(Xg) - f \, Y(Xg) - f \, [X, Y]g . $$
@eq:vff-bracket parantezi, $g$'nin ikinci türevlerini içeren iki terimi götürür.
:::

Sağdaki son iki terim $X$'te $C^\infty(M)$-doğrusal değildir ama toplamları doğrusaldır, dolayısıyla sağ tarafın tamamı doğrusaldır. $T^2$ üzerinde $\omega = d\theta$ ve sabit $X = \partial_\theta$, $Y = \partial_\varphi$ alanları için üç terimin hepsi $0$'dır. Bir $k$-form için aynı fikir şunu verir:
$$ d\omega(X_0, \dots, X_k) = \sum_{i} (-1)^i X_i\big( \omega(\dots, \widehat{X_i}, \dots) \big) + \sum_{i < j} (-1)^{i+j} \omega([X_i, X_j], \dots, \widehat{X_i}, \dots, \widehat{X_j}, \dots) , $$ {#eq:dfm-invariant-general}
burada ispat, $f \, dg^1 \wedge \dots \wedge dg^k$ biçimindeki formlar üzerinde aynıdır.

## Bilgisayarla dış türev

@alg:dfm-exterior-algebra içindeki gösterimde $d$, terimler ve koordinatlar üzerinde bir döngüdür.

::: algorithm alg:dfm-d (Polinom formların dış türevi)
Girdi: $\mathbb{R}^n$ üzerinde katsayıları polinom olan bir $k$-form $\omega = \sum_I \omega_I \, dx^I$; bir polinom vektör alanı $X$.

1. $d\omega$ için: her $\omega_I \, dx^I$ terimi ve her $i \notin I$ için, $I \cup \{i\}$ kümesinin katsayısına $\pm \partial \omega_I / \partial x^i$ ekleyin. İşaret, @alg:dfm-exterior-algebra algoritmasında adım 1'de bulunan $dx^i \wedge dx^I$ işaretidir.
2. $i_X \omega$ için: her $\omega_I \, dx^{i_1} \wedge \dots \wedge dx^{i_k}$ terimi, @eq:dfm-interior-covectors gereğince $I \setminus \{i_r\}$ kümelerinin $(-1)^{r-1} \omega_I X^{i_r}$ terimlerini verir.
3. $\mathcal{L}_X \omega$ için: her terim, çarpım kuralı ve $\mathcal{L}_X dx^i = dX^i$ (@prop:tlie-lie-d) gereğince $(X\omega_I) \, dx^I$ terimini ve $dx^{i_r}$ çarpanı yerine $dX^{i_r}$ konmuş formları verir.

Çıktı: $d\omega$, $i_X \omega$ ve $\mathcal{L}_X \omega$.
:::

```go file=examples/G4/forms/forms.go region=d
// Diff returns the 1-form df = sum_i (∂f/∂x_i) dx_i on R^n.
func Diff(n int, f Poly) Form {
    out := NewForm(n, 1)
    for i := 0; i < n; i++ {
        out.Plus(1<<i, f.Deriv(i))
    }
    return out
}

// D returns dw = sum_I df_I ∧ dx^I, the exterior derivative in coordinates.
func (w Form) D() Form {
    out := NewForm(w.N, w.K+1)
    for I, f := range w.C {
        for i := 0; i < w.N; i++ {
            if s := wedgeSign(1<<i, I); s != 0 {
                out.Plus(I|1<<i, f.Deriv(i).Scale(int64(s)))
            }
        }
    }
    return out
}

// Interior returns i_X w for the field X with the components X[0], ..., X[n-1]: the term f dx^I with
// I = {i_1 < ... < i_k} gives sum_r (-1)^(r-1) f X^{i_r} dx^{I minus i_r}.
func (w Form) Interior(X []Poly) Form {
    out := NewForm(w.N, w.K-1)
    for I, f := range w.C {
        s := int64(1)
        for i := 0; i < w.N; i++ {
            if I&(1<<i) != 0 {
                out.Plus(I&^(1<<i), f.Mul(X[i]).Scale(s))
                s = -s
            }
        }
    }
    return out
}

// Lie returns L_X w from the product rule, without d i_X + i_X d: the term f dx^{i_1} ∧ ... ∧ dx^{i_k} gives
// (Xf) dx^I plus the sum over r of f dx^{i_1} ∧ ... ∧ dX^{i_r} ∧ ... ∧ dx^{i_k}, since L_X dx^i = d(X^i).
func (w Form) Lie(X []Poly) Form {
    out := NewForm(w.N, w.K)
    for I, f := range w.C {
        Xf := Poly{}
        for i := 0; i < w.N; i++ {
            Xf = Xf.Add(X[i].Mul(f.Deriv(i)))
        }
        out.Plus(I, Xf)
        for r := 0; r < w.N; r++ {
            if I&(1<<r) == 0 {
                continue
            }
            term := Fn(w.N, f)
            for i := 0; i < w.N; i++ {
                switch {
                case i == r:
                    term = term.Wedge(Diff(w.N, X[i]))
                case I&(1<<i) != 0:
                    term = term.Wedge(NewForm(w.N, 1).Plus(1<<i, Const(1)))
                }
            }
            out = out.Add(term)
        }
    }
    return out
}
```

Aritmetik kesindir, bu yüzden testler yaklaşık değerleri değil, özdeşlikleri kontrol eder. $\mathbb{R}^4$ üzerinde dereceleri $0$'dan $3$'e kadar olan ve katsayılarının derecesi en çok $4$ olan $200$ rastgele formda $d(d\omega)$ sıfır formdur. $100$ rastgele çiftte özellik 2'deki çarpım kuralı, işaretiyle birlikte geçerlidir. $20$ rastgele polinom $F \colon \mathbb{R}^3 \to \mathbb{R}^4$ dönüşümü için @thm:dfm-pullback-d geçerlidir ve $F^*$ kama çarpımını korur. $\mathbb{R}^3$ üzerinde $30$ rastgele $1$-form ve alan çifti için @eq:dfm-invariant-formula geçerlidir. Bir test de rastgele bir alan için @prop:dfm-grad-curl-div içindeki üç formülü doğrular.

::: check chk:dfm-exterior-derivative
1. $\mathbb{R}^3$ üzerinde $d(xy \, dz)$ ve $d(d(xy \, dz))$ ifadelerini hesaplayın.
2. $\mathbb{R}^2$ üzerinde $\omega = x \, dy$, $X = \partial_x$ ve $Y = x \, \partial_y$ olsun. @eq:dfm-invariant-formula eşitliğinin iki tarafını da hesaplayın.
3. @thm:dfm-pullback-d teoremini kullanarak $S^1$ üzerindeki $\eta = \iota^*(x \, dy)$ formunun $d$'sini iki yolla hesaplayın.
:::
