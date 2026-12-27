---
title: Alıştırmalar
source: content/G4-manifolds/05-vector-fields-flows/exercises.md
source_hash: "16178d60"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:vff-saddle {level=1}
$\mathbb{R}^2$ üzerinde $X = x \, \partial/\partial x - y \, \partial/\partial y$ olsun. Her $(x_0, y_0)$ noktasından geçen integral eğrisini ve $\theta_t$ akışını bulun. Grup yasasını kontrol edin ve her eğrinin bir $xy = c$ hiperbolü üzerinde ya da bir eksen üzerinde bulunduğunu gösterin. İki eksenin üzerinde kaç integral eğrisi bulunur? $X$ tam vektör alanı mıdır?
:::

::: exercise exr:vff-circle-sine {level=1}
$S^1$ üzerinde, $\theta$ açısıyla, $X = \sin\theta \, \partial_\theta$ olsun. Burada $\partial_\theta$, @ex:vff-circle içindeki dönme alanıdır.

1. $X$'i $S^1$ boyunca bir $\mathbb{R}^2$ alanı olarak yazın ve sıfırlarını bulun.
2. $\theta_0 \in (0, \pi)$ açısından geçen integral eğrisinin $\tan(\theta/2) = e^t \tan(\theta_0/2)$ bağıntısını sağladığını gösterin.
3. Bu eğri $t \to \infty$ ve $t \to -\infty$ için nereye gider? $X$ tam vektör alanı mıdır?
:::

::: exercise exr:vff-plane-brackets {level=1}
$\mathbb{R}^2$ üzerinde bu parantezleri @eq:vff-bracket-coordinates ile hesaplayın.

1. $[x \, \partial/\partial y - y \, \partial/\partial x, \ x \, \partial/\partial x + y \, \partial/\partial y]$. Cevap, dönmeler ve ölçeklemeler hakkında ne söylüyor?
2. $[\partial/\partial x, \ x^2 \, \partial/\partial y]$ ve $[x \, \partial/\partial x, \ x^2 \, \partial/\partial y]$.
:::

::: exercise exr:vff-linear-pushforward {level=1}
$A$ ve $B$ gerçek $n \times n$ matrisler, $A$ da tersinir olsun ve $\mathbb{R}^n$ üzerinde $X(\mathbf{x}) = B\mathbf{x}$ olsun. $A_*X$'in $\mathbf{x} \mapsto ABA^{-1}\mathbf{x}$ alanı olduğunu gösterin. $A = \operatorname{diag}(2, 1)$ ve $X = -y \, \partial/\partial x + x \, \partial/\partial y$ dönme alanı için $A_*X$'i ve $A_*X$'in eğrilerini bulun.
:::

::: exercise exr:vff-stereographic-coordinate {level=2}
$\varphi_N$ ve $\varphi_S$, $S^2$'nin stereografik haritaları olsun ve $\varphi_S \circ \varphi_N^{-1}(\mathbf{u}) = \mathbf{u}/\lVert \mathbf{u} \rVert^2$ olsun. $\varphi_N$'nin koordinatlarına $\mathbf{u} = (u^1, u^2)$, $\varphi_S$'nin koordinatlarına $\mathbf{w} = (w^1, w^2)$ deyin.

1. İki haritanın örtüştüğü bölgede şu eşitliğin geçerli olduğunu gösterin:
$$ \frac{\partial}{\partial u^1} = \big( (w^2)^2 - (w^1)^2 \big) \frac{\partial}{\partial w^1} - 2 w^1 w^2 \, \frac{\partial}{\partial w^2} . $$
2. $\partial/\partial u^1$'in $S^2$ üzerinde tek bir sıfırı olan pürüzsüz bir vektör alanına genişlediği sonucunu çıkarın. Bu sıfır nerededir?
:::

::: exercise exr:vff-bracket-derivation {level=2}
$X$ ve $Y$, $M$ üzerinde pürüzsüz alanlar olsun ve $f, g \in C^\infty(M)$ olsun. $[X, Y](fg) = f \, [X, Y]g + g \, [X, Y]f$ olduğunu gösterin. Sonra $\mathbb{R}$ üzerinde bir örnekle, $f \mapsto X(Yf)$ operatörünün tek başına bu çarpım kuralına uymadığını gösterin.
:::

::: exercise exr:vff-s3-frame {level=2}
$S^3 \subseteq \mathbb{R}^4$ üzerinde şu alanları alın:
$$ X_1 = (-x_2, x_1, -x_4, x_3) , \quad X_2 = (-x_3, x_4, x_1, -x_2) , \quad X_3 = (-x_4, -x_3, x_2, x_1) . $$

1. $X_1$, $X_2$ ve $X_3$'ün $S^3$ üzerinde pürüzsüz alanlar olduğunu ve her $p$ noktasında $T_pS^3$'ün bir ortonormal tabanını oluşturduklarını gösterin.
2. $A$ ve $B$ matrisleri için, $A\mathbf{x}$ ve $B\mathbf{x}$ doğrusal alanlarının parantezinin $[A\mathbf{x}, B\mathbf{x}] = (BA - AB)\mathbf{x}$ olduğunu gösterin.
3. $[X_1, X_2]$, $[X_2, X_3]$ ve $[X_3, X_1]$'i hesaplayın.
:::

::: exercise exr:vff-linear-growth {level=2}
$X$, $\mathbb{R}^n$ üzerinde pürüzsüz bir alan olsun ve bir $C$ sabiti için $\lVert X(\mathbf{x}) \rVert \le C(1 + \lVert \mathbf{x} \rVert)$ olsun. $X$'in tam olduğunu gösterin. @prop:vff-escape önermesini kullanın ve $t \ge 0$ için $1 + \lVert \gamma(t) \rVert$ değerini $(1 + \lVert \gamma(0) \rVert) e^{Ct}$ ile sınırlayın.
:::

::: exercise exr:vff-reparametrize {level=2}
$X$, $\mathbb{R}^n$ üzerinde pürüzsüz bir alan olsun ve $f$, $f > 0$ olan pürüzsüz bir fonksiyon olsun.

1. $\gamma \colon J \to \mathbb{R}^n$, $0 \in J$ olacak şekilde $fX$'in bir integral eğrisi olsun. $\tau(s) = \int_0^s f(\gamma(r)) \, dr$ alın. $\tau$'nun $J$'yi bir $J'$ aralığı üzerine götüren bir difeomorfizma olduğunu ve $\beta = \gamma \circ \tau^{-1}$'in $X$'in bir integral eğrisi olduğunu gösterin.
2. $X / \sqrt{1 + \lVert X \rVert^2}$ alanının tam olduğunu gösterin.

Demek ki $\mathbb{R}^n$ üzerindeki her alan, başka hızlarla, tam bir alanla aynı eğrilere sahiptir.
:::

::: exercise exr:vff-cube {level=2}
$F \colon \mathbb{R} \to \mathbb{R}$, $F(x) = x^3$ olsun. $d/dx$'in $\mathbb{R}$ üzerinde hiçbir pürüzsüz alanla $F$-ilişkili olmadığını gösterin. $x \, d/dx$'in $3y \, d/dy$ ile $F$-ilişkili olduğunu gösterin ve iki akışla @prop:vff-related-flows içindeki 2. maddeyi kontrol edin.
:::

::: exercise exr:vff-projective {level=2}
$\mathbb{R}$ üzerinde $X_0 = d/dx$, $X_1 = x \, d/dx$ ve $X_2 = x^2 \, d/dx$ olsun.

1. $[f \, d/dx, \ g \, d/dx] = (fg' - gf') \, d/dx$ olduğunu gösterin ve $i < j$ olan üç $[X_i, X_j]$ parantezini hesaplayın.
2. $X_0$, $X_1$ ve $X_2$'nin akışlarını, akış tanım kümeleriyle birlikte bulun. Her $\theta_t$ dönüşümünün $x \mapsto (ax + b)/(cx + d)$ biçiminde olduğunu gösterin.
3. Üç alandan hangileri tamdır?
:::

::: exercise exr:vff-stereographic-x {level=2}
$S^2$ üzerinde $L_x = (0, -z, y)$ olsun ve $(u, v)$, $\varphi_N(x, y, z) = (x, y)/(1 - z)$ dönüşümünün koordinatları olsun.

1. $(\varphi_N)_* L_x = uv \, \partial/\partial u + \frac12 (1 - u^2 + v^2) \, \partial/\partial v$ olduğunu gösterin ve sıfırlarını bulun.
2. $L_x$'in eğrileri $x = c$ düzlemleri üzerinde bulunur. @prop:vff-related-flows önermesini kullanarak $(\varphi_N)_* L_x$'in eğrilerinin $u = 0$ doğrusu üzerinde ve $0 < |c| < 1$ için $(u - 1/c)^2 + v^2 = 1/c^2 - 1$ çemberleri üzerinde bulunduğunu gösterin.
3. Alanın bu çemberlere teğet olduğunu doğrudan kontrol edin.
:::

::: exercise exr:vff-kronecker-period {level=2}
$\gamma$, @eq:vff-kronecker eğrisi olsun.

1. $\alpha = a/b$ olsun; burada $a$ ve $b > 0$ ortak böleni olmayan tam sayılardır. $\gamma(t + T) = \gamma(t)$ koşulunu sağlayan en küçük $T > 0$ değerinin $2\pi b$ olduğunu gösterin. Eğri kapanmadan önce $u$ açısında ve $v$ açısında kaç kez dolanır?
2. $\alpha$ irrasyonel olsun. Hiçbir $T \ne 0$ için $\gamma(t + T) = \gamma(t)$ olmadığını gösterin.
:::

::: exercise exr:vff-rotation-derivative {level=2}
@eq:vff-lie-derivative bağıntısını $S^2$ üzerinde $X = L_z$ ve $Y = L_x$ için kontrol edin. $L_z$'nin akışı @ex:vff-sphere-flow içindeki $R_t$'dir ve her $R$ dönmesi için $R(\mathbf{a} \times \mathbf{b}) = R\mathbf{a} \times R\mathbf{b}$ olur. @eq:vff-lie-derivative içindeki vektörün $p$ noktasında $(R_{-t}\mathbf{e}_1) \times p$ olduğunu gösterin ve $t = 0$ için türevini @eq:vff-rotation-brackets ile karşılaştırın.
:::

::: exercise exr:vff-commuting-local {level=3}
$X$ ve $Y$, $M$ üzerinde, tam olmaları gerekmeyen pürüzsüz alanlar olsun ve akışları $\theta$ ile $\psi$ olsun. $p$'nin bir $W$ komşuluğunda $[X, Y] = 0$ olsun. Öyle bir $\varepsilon > 0$ ve $p \in U$ olan öyle bir açık $U$ kümesi bulunduğunu gösterin ki, $q \in U$ ve $|s|, |t| < \varepsilon$ için $\theta_t \circ \psi_s(q)$ ve $\psi_s \circ \theta_t(q)$ tanımlı ve eşit olsun.
:::

::: exercise exr:vff-two-parameter {level=3}
$X$ ve $Y$, $M$ üzerinde akışları $\theta$ ve $\psi$ olan pürüzsüz alanlar olsun ve $p \in M$ olsun. Küçük $s$ ve $t$ için $c(s, t) = \psi_{-s} \circ \theta_{-t} \circ \psi_s \circ \theta_t(p)$ alın. $p$ noktasındaki bir haritada şu eşitliğin geçerli olduğunu gösterin:
$$ \hat{c}(s, t) = \hat{p} + st \, [X, Y]^\wedge(\hat{p}) + O\big( (|s| + |t|)^3 \big) . $$
$c(s, 0) = c(0, t) = p$ eşitliğini ve @eq:vff-gap bağıntısını kullanın.
:::

::: exercise exr:vff-linear-part {level=3}
$X$, $M$ üzerinde $X_p = 0$ olan pürüzsüz bir alan olsun. $\hat{X}$ ve $\tilde{X}$, $p$ noktasındaki iki haritada yerel temsilcileri olsun ve geçiş dönüşümü $\tau$ olsun.

1. $\tilde{X}(\tau(\mathbf{x})) = D\tau(\mathbf{x}) \, \hat{X}(\mathbf{x})$ olduğunu gösterin.
2. $D\tilde{X}(\tau(\hat{p})) = D\tau(\hat{p}) \, D\hat{X}(\hat{p}) \, D\tau(\hat{p})^{-1}$ olduğunu gösterin. Bunun için neden $X_p = 0$ gerekir?
3. $\mathbb{R}$ üzerinde $X = d/dx$ olsun ve ikinci harita $y = e^x$ olsun. $\tilde{X}$'i bulun ve 2. maddedeki formülün her noktada geçersiz olduğunu gösterin.
:::

::: exercise exr:vff-lie {level=4 source=lie1888}
Lie ve Engel'in *Theorie der Transformationsgruppen* adlı eserinin [@lie1888] birinci cildinin ilk bölümlerini okuyun. Lie sonsuz küçük bir dönüşümü nasıl yazıyor ve bu dönüşüm tek parametreli bir dönüşüm grubuyla nasıl ilişkilidir? İki sonsuz küçük dönüşümden, $Xf$ ve $Yf$'den hangi bileşimi oluşturuyor ve bu bileşim neden yine sonsuz küçük bir dönüşümdür? $r$ sonsuz küçük dönüşümün bir grup üretmesi için bu bileşimlere hangi koşulu koyuyor?
:::

::: exercise exr:vff-jacobi {level=4 source=jacobi1862}
Jacobi'nin, ölümünden sonra Clebsch'in yayımladığı *Nova methodus* adlı eserinin [@jacobi1862] ilk kısımlarını okuyun. Jacobi kısmi diferansiyel denklemlerle ilgili hangi problemi çözmek istiyor? Birinci mertebeden iki doğrusal operatörden, $A(f)$ ve $B(f)$'den hangi bileşimi oluşturuyor ve bu bileşim neden $f$'nin ikinci türevlerini içermez? Üç parantez arasında hangi özdeşliği ispatlıyor ve bu özdeşlik @eq:vff-jacobi ile nasıl ilişkilidir?
:::

::: exercise exr:vff-compute {level=2 compute=true}
`examples/G4/flow` paketinde `Flow`, `Hopf`, `Rotation` ve `Gap` var.

1. `Hopf` alanı için `Flow`'u $(\frac12, \frac12, \frac12, \frac12)$ noktasından $t = 2$'ye kadar $n = 10$, $20$ ve $40$ adımla çalıştırın ve $t \mapsto e^{it}z$ kesin eğrisiyle karşılaştırın. $n$ iki katına çıkınca hata kaçta birine iniyor? Bu, yöntem hakkında ne söylüyor?
2. $\mathbf{q} = (0.3, -0.5, 0.7)$ olsun. $t = 0.2, 0.1, \dots, 0.00625$ için $\lVert \texttt{Gap}(L_x, L_y, \mathbf{q}, t, 50) \rVert / t^2$ değerini hesaplayın. Bu değer hangi sayıya yakınsıyor ve ne kadar hızlı? Farkın $t^2$'ye bölünmesiyle elde edilen vektör hangi vektöre yakınsıyor?
:::

::: exercise exr:vff-lean {level=2 lean=true}
Mathlib'de `VectorField.lieBracket 𝕜 V W x`, normlu bir uzay üzerinde $V, W \colon E \to E$ dönüşümleri olarak verilen iki vektör alanının parantezidir. Bu, @prop:vff-bracket-coordinates içindeki gibi $DW(x) \, V(x) - DV(x) \, W(x)$ ifadesidir. Parantezin çarpık simetrik olduğunu, yani @thm:vff-bracket-jacobi içindeki 1. maddeyi gösterin.

```lean
example (V W : ℝ × ℝ → ℝ × ℝ) (x : ℝ × ℝ) :
    VectorField.lieBracket ℝ V W x = - VectorField.lieBracket ℝ W V x := by
  sorry
```
:::

::: lean exr:vff-lean
:::
