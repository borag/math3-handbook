---
title: "Alıştırmalar"
source: content/A7-commutative-algebra/06-nullstellensatz/exercises.md
source_hash: "20d65d30"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:nlst-real-curve {level=1}
$(x^2 + y^2 + 1)$'in $\mathbb{R}[x, y]$'nin gerçek sıfırı olmayan bir has ideali olduğunu gösterin. $x^2 + y^2 + 1$'e $\mathbb{R}[x]$ üzerinde $y$'nin bir polinomu olarak bakarak, bunun hatta bir asal ideal olduğunu gösterin.
:::

::: exercise exr:nlst-real-line {level=1}
$\mathbb{R}[x]$'in, $a \in \mathbb{R}$ olmak üzere $(x - a)$ biçiminde olmayan bütün maksimal ideallerini bulun. Bunların her birine hangi karmaşık sayı çifti karşılık gelir?
:::

::: exercise exr:nlst-parabola {level=1}
$k$ sonsuz bir cisim ve $X \subseteq k^2$, $y = x^2$ parabolü olsun. $I(X) = (y - x^2)$ ve $k[X] \cong k[x]$ olduğunu gösterin. $k = \mathbb{F}_2$ için hangi adım bozulur?
:::

::: exercise exr:nlst-residue-fields {level=2}
@prop:nlst-residue-fields önermesini adım adım ispatlayın.

1. $B$, $k$ üzerinde afin ve $\mathfrak{n}$ maksimal olsun. $B/\mathfrak{n}$'nin bir afin cebir olduğunu gösterin ve buradan $k$'nin sonlu bir genişlemesi olduğunu çıkarın.
2. $\varphi : A \to B$, $k$-cebirlerinin bir homomorfizması olsun. $A/\varphi^{-1}(\mathfrak{n})$'nin, $k$ üzerinde sonlu boyutlu bir vektör uzayı olan bir tamlık bölgesi olduğunu gösterin. Böyle bir tamlık bölgesinin bir cisim olduğunu, sıfırdan farklı bir elemanla çarpmayı kullanarak doğrudan gösterin.
3. $\mathbb{R}[x] \to \mathbb{R}[x, y]$ içerme dönüşümü ve $\mathfrak{n} = (x^2 + 1, y)$ için $\varphi^{-1}(\mathfrak{n})$'yi bulun ve kalan sınıfı cisimlerini karşılaştırın.
:::

::: exercise exr:nlst-varieties {level=2}
Cebirsel kapalı bir $k$ cismi için @prop:nlst-varieties önermesini adım adım ispatlayın.

1. Her $J$ ideali için $V(J) = V(\operatorname{rad}(J))$ olduğunu ve her $X \subseteq k^n$ için $I(X)$'in bir radikal ideal olduğunu gösterin.
2. $V$ ile $I$'nın, radikal idealler ve varyeteler üzerinde birbirinin tersi olduğunu ispatlayın.
3. $X$ ve $Y$ varyeteleri için $I(X \cup Y) = I(X) \cap I(Y)$ ve $I(X \cap Y) = \operatorname{rad}(I(X) + I(Y))$ olduğunu gösterin. Radikalin gerekli olduğunu $y = x^2$ parabolü ve $y = 0$ doğrusuyla gösterin.
4. Dönüşümlerin kapsamaları ters çevirdiğini, $X$'in ancak ve ancak $I(X)$ asal ise indirgenemez olduğunu ve noktaların maksimal ideallere karşılık geldiğini gösterin.
:::

::: exercise exr:nlst-radical {level=2}
$k$ bir cisim ve $k[x, y]$ içinde $J = (x^2, y)$ olsun. $\operatorname{rad}(J) = (x, y)$ olduğunu ve $V(J)$'nin orijin olduğunu gösterin. $V(J)$ tek bir nokta olduğu hâlde $k[x, y]/J$'nin $k$ üzerindeki boyutunun $2$ olduğunu gösterin.
:::

::: exercise exr:nlst-hyperbola {level=2}
$k$ bir cisim ve $A = k[x, y]/(xy - 1)$ olsun.

1. $u = x + y$ koyun. $A$'nın $k[u]$ üzerinde sonlu bir cebir olduğunu ve $u$'nun $k$ üzerinde aşkın olduğunu gösterin.
2. $A$'nın $k[x]$ üzerinde sonlu olmadığını gösterin.
3. $k = \mathbb{R}$ olsun. Hangi gerçek $u$ değerleri için hiperbolün hiçbir gerçek noktası $u$ üzerinde bulunmaz? Bu neden @prop:nlst-projection ile çelişmez?
:::

::: exercise exr:nlst-rationals {level=2}
$\mathbb{Q}$'nun, halka olarak sonlu sayıda elemanla üretilmediğini gösterin. Üreteçlerin paydalarıyla bir ispat, @prop:nlst-z-residue ile bir ispat verin.
:::

::: exercise exr:nlst-plane-line {level=2}
$A = k[x, y, z]/(xy, xz)$, $x = 0$ düzlemi ile $y = z = 0$ doğrusunun halkası olsun.

1. $A$'nın her maksimal asallar zincirinin $(x)$'in ya da $(y, z)$'nin sınıfıyla başladığını gösterin.
2. $(x)$ ile başlayan zincirlerin uzunluğunun $2$, $(y, z)$ ile başlayanların uzunluğunun $1$ olduğunu gösterin.
3. $A$'nın $(x, y - 1, z)$, $(x - 1, y, z)$ ve $(x, y, z)$ maksimal ideallerinin yüksekliğini bulun.
:::

::: exercise exr:nlst-zariski {level=3}
Bu, $K = k[a_1, \dots, a_n]$'nin üreteçlerinin $n$ sayısı üzerinden tümevarımla, @thm:nlst-zariski teoreminin ikinci bir ispatıdır.

1. $n = 1$ durumunu ispatlayın.
2. $n \geq 2$ olsun. $K$'nin $k(a_1)$'in sonlu bir genişlemesi olduğunu gösterin. Demek ki $a_1$, $k$ üzerinde cebirsel ise teorem çıkar.
3. $a_1$'in $k$ üzerinde aşkın olduğunu varsayın. Sıfırdan farklı öyle bir $f \in k[a_1]$'in var olduğunu gösterin ki her $z \in K$ için bir $f^N z$, $k[a_1]$ üzerinde tam olsun.
4. 3\. maddeyi, $f$'yi bölmeyen indirgenemez bir $g \in k[a_1]$ ile $z = 1/g$'ye uygulayın. Bir çelişki bulmak için $k[a_1]$'in tam kapalı olduğunu kullanın.
:::

::: exercise exr:nlst-strong {level=3}
@thm:nlst-strong teoremini, metne bakmadan @thm:nlst-weak teoreminden ispatlayın.

1. $J = (f_1, \dots, f_m)$ olsun ve $f \neq 0$, $V(J)$ üzerinde sıfır olsun. $f_1, \dots, f_m, 1 - tf$'nin $k^{n+1}$ içinde ortak sıfırı olmadığını gösterin.
2. Bir sertifikadan $f^N \in J$ olduğunu türetin ve $t = 1/f$ yerine koymasına neden izin verildiğini açıklayın.
3. Bunu $\mathbb{C}[x, y]$ içinde $J = (x^2 + y^2, xy)$ ve $f = x + y$ için yapın.
:::

::: exercise exr:nlst-normalization {level=3}
@thm:nlst-noether-normalization teoremini sonsuz bir cisim üzerinde ispatlayın ve kullanın.

1. $k$ sonsuz olmak üzere $g \in k[x_1, \dots, x_n]$ sıfırdan farklı olsun. $n$ üzerinden tümevarımla, bir $c \in k^n$ için $g(c) \neq 0$ olduğunu gösterin. $\mathbb{F}_q$ üzerinde, $\mathbb{F}_q$'nun her noktasında sıfır olan sıfırdan farklı bir polinom verin.
2. Teoremin tümevarım adımını, bir $f(a_1, a_2) = 0$ bağıntısı olan $A = k[a_1, a_2]$ için ayrıntılı olarak yazın.
3. $A = \mathbb{Q}[x, y, z]/(xyz - 1)$'in bir normalleştirmesini ve $A$'nın polinom halkası üzerinde bir modül olarak bir tabanını bulun.
:::

::: exercise exr:nlst-z-residue {level=3}
@prop:nlst-z-residue önermesini Jacobson halkaları olmadan, Zariski lemmasından ispatlayın. $L = \mathbb{Z}[a_1, \dots, a_n]$ bir cisim olsun.

1. $L$'nin karakteristiğinin $p > 0$ olduğunu varsayın. $L$'nin sonlu olduğunu gösterin.
2. $L$'nin karakteristiğinin $0$ olduğunu varsayın. $L$'nin $\mathbb{Q}$'nun sonlu bir genişlemesi olduğunu ve $L$'nin $\mathbb{Z}[1/c]$ üzerinde tam olmasını sağlayan bir $c \neq 0$ tam sayısının var olduğunu gösterin.
3. @prop:intx-field önermesinden bir çelişki çıkarın.
:::

::: exercise exr:nlst-degree-three {level=3}
$d \geq 2$ olsun ve $k[x, y, z]$ içinde $f_1 = x^d$, $f_2 = x z^{d-1} - y^d$, $f_3 = 1 - y z^{d-1}$ olsun.

1. $f_1, f_2, f_3$'ün hiçbir cisim üzerinde ortak sıfırı olmadığını gösterin.
2. $f_2$ ile $f_3$'ün üzerinde sıfır olduğu bir $(t^a, t^b, 1/t)$ eğrisi bulun.
3. Her $1 = g_1 f_1 + g_2 f_2 + g_3 f_3$ sertifikası için $\deg g_1 \geq d^3 - d$ olduğunu gösterin. $\deg(g_1 f_1)$'i @eq:nlst-kollar ile karşılaştırın.
:::

::: exercise exr:nlst-hilbert {level=4 source=hilbert1893}
Hilbert teoremini, değişkenleri birbiri ardına resültantlarla yok ederek ispatladı. Bu alıştırma, @thm:nlst-weak teoreminin 2. maddesini bu yolla ispatlar. Ne Zariski lemmasını ne de tam genişlemeleri kullanır. $k$ cebirsel kapalı, $P = k[x_1, \dots, x_n]$ ve $P' = k[x_1, \dots, x_{n-1}]$ olsun. $J \neq (0)$, $P$'nin bir has ideali olsun ve önermenin $P'$ için doğru olduğunu varsayın.

1. $J$'nin, $x_n$'ye göre monik olan ve $x_n$'ye göre derecesi $e \geq 1$ olan bir $g$ polinomu içerdiğini varsayabileceğimizi gösterin. $J' = J \cap P'$'nün bir $a' \in k^{n-1}$ sıfırı olduğunu gösterin.
2. $f \in J$ olsun; $f$, $f_i \in P'$ ve $s \geq 1$ olmak üzere $f = f_0 + f_1 x_n + \dots + f_s x_n^s$ olarak yazılsın, burada $f_s = 0$ olmasına izin verilir. $R \in P'$, $x_n$'nin $s$ ve $e$ dereceli polinomları olarak $f$ ile $g$'nin Sylvester matrisinin determinantı olsun (A5, @sec:splf-symmetric). Öteki sütunların katlarını son sütuna ekleyerek $R \in J'$ olduğunu gösterin.
3. $x_n$'nin bir polinomu olarak $f(a', x_n) = 1$ olduğunu varsayın. $R(a') = \pm 1$ olduğunu gösterin; bu bir çelişkidir.
4. $f \in J$ olmak üzere $f(a', x_n)$ polinomlarının $k[x_n]$'nin bir has idealini oluşturduğu ve $J$'nin bir sıfırı olduğu sonucunu çıkarın.
:::

::: exercise exr:nlst-uncountable {level=4 source=goelpatilverma2018}
Nullstellensatz'ın, $\mathbb{C}$ gibi sayılamaz bir cisim üzerinde, boyut saymaya dayanan kısa bir ispatı vardır. $k$, sayılamaz ve cebirsel kapalı bir cisim olsun ve bir $\mathfrak{m}$ maksimal ideali için $K = k[x_1, \dots, x_n]/\mathfrak{m}$ olsun.

1. $K$'nin, $k$ üzerinde sayılabilir bir küme tarafından gerilen bir vektör uzayı olduğunu gösterin.
2. $t \in K$'nin $k$ içinde olmadığını varsayın. $c \in k$ için $1/(t - c)$ elemanlarının $k$ üzerinde doğrusal bağımsız olduğunu gösterin.
3. $K = k$ olduğunu çıkarın ve @thm:nlst-weak teoreminin 1. maddesini ispatlayın.
4. Argüman, $\mathbb{Q}$'nun cebirsel kapanışı için nerede bozulur?
:::

::: exercise exr:nlst-compute {level=2 compute=true}
$\mathbb{Q}[x, y]$ içinde $f = x^2 + y^2 - 1$ ve $g = x - 1$ olsun. @alg:nlst-certificate algoritmasını kullanarak $y^2$'nin $(f, g)$ içinde olduğunu gösterin ve katsayıları yazdırın. $N = 0, 1, \dots, 4$ ile $y = uf + vg$'yi arayın. Sonra $y \notin (f, g)$ olduğunu, dolayısıyla hiçbir $N$ için sertifika bulunmadığını ispatlayın ve $V(f, g)$ ile $\operatorname{rad}(f, g)$'yi bulun.
:::

::: exercise exr:nlst-lean {level=2 lean=true}
Mathlib'de bir polinomlar idealinin sıfır kümesi `MvPolynomial.zeroLocus`'tur. Güçlü Nullstellensatz'ı, $f$'nin bir kuvvetini kullanan biçimiyle, `MvPolynomial.vanishingIdeal_zeroLocus_eq_radical`'dan ispatlayın.

```lean
import Mathlib

open MvPolynomial

example {k : Type*} [Field k] [IsAlgClosed k] {n : ℕ}
    (J : Ideal (MvPolynomial (Fin n) k)) (f : MvPolynomial (Fin n) k)
    (hf : ∀ a ∈ zeroLocus k J, aeval a f = 0) : ∃ m : ℕ, f ^ m ∈ J := by
  sorry
```
:::

::: lean exr:nlst-lean
:::
