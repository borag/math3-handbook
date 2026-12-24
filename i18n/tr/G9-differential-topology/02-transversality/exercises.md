---
title: Alıştırmalar
source: content/G9-differential-topology/02-transversality/exercises.md
source_hash: "2e085719"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:trnv-line-plane {level=1}
$\ell$, $\mathbb{R}^3$ içinde $\mathbf{p} + t\mathbf{v}$ noktalarının doğrusu olsun; burada $\mathbf{v} \neq \mathbf{0}$. $E$ de $\mathbf{a} \cdot \mathbf{x} = c$ düzlemi olsun; burada $\mathbf{a} \neq \mathbf{0}$. $\ell$ ile $E$'nin ancak ve ancak $\ell$ doğrusu $E$'nin içinde yatmıyorsa transversal olduğunu gösterin. $\mathbb{R}^3$ içindeki iki doğru ne zaman transversaldir?
:::

::: exercise exr:trnv-diagonal {level=1}
$f \colon \mathbb{R} \to \mathbb{R}$ pürüzsüz olsun. Grafiğinin $\mathbb{R} \times \mathbb{R}$'nin köşegenine ancak ve ancak $f'(x) \neq 1$ koşulu $f$'nin her $x$ sabit noktasında sağlanıyorsa transversal olduğunu gösterin. Bu, $f(x) = x^2 + c$ için hangi $c$ değerlerinde geçerlidir?
:::

::: exercise exr:trnv-subspaces {level=1}
$V$ ve $W$, $\mathbb{R}^n$'nin doğrusal alt uzayları olsun. Bunların ancak ve ancak $V + W = \mathbb{R}^n$ ise transversal olduğunu gösterin. $\mathbf{p} + V$ ile $\mathbf{q} + W$ ne zaman transversaldir?
:::

::: exercise exr:trnv-sphere-hyperboloid {level=1}
Hangi $r > 0$ değerleri için $\mathbf{0}$ merkezli $r$ yarıçaplı küre, $x^2 + y^2 - z^2 = 1$ hiperboloidine transversaldir? Her $r$ için kesişimi betimleyin.
:::

::: exercise exr:trnv-lean-dimension {level=1 lean=true}
$\mathbb{R}^n$'nin iki alt uzayı $V$ ve $W$, $\mathbb{R}^n$'yi gersin. $\dim(V \cap W) + n = \dim V + \dim W$ olduğunu Lean'de ispatlayın.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.LinearAlgebra.Dimension.Constructions
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

example {n : ℕ} (V W : Submodule ℝ (Fin n → ℝ)) (h : V ⊔ W = ⊤) :
    Module.finrank ℝ ↥(V ⊓ W) + n = Module.finrank ℝ V + Module.finrank ℝ W := by
  sorry
```
:::

::: exercise exr:trnv-near-homotopic {level=2}
$N \subset \mathbb{R}^K$ sınırı olmayan kompakt bir altmanifold olsun.

1. Öyle bir $\varepsilon > 0$ olduğunu gösterin ki bütün $x$ için $|f(x) - g(x)| < \varepsilon$ koşulunu sağlayan herhangi iki $f, g \colon X \to N$ sürekli dönüşümü homotop olsun ve bu homotopi, $f(x) = g(x)$ olan her $x$'te $t$'ye göre sabit olsun. $f$ ve $g$ pürüzsüzse homotopinin de pürüzsüz olduğunu gösterin.
2. $N = S^n$ için $\varepsilon = 2$ değerinin işe yaradığını, $S^1$ için ise daha büyük hiçbir sayının işe yaramadığını gösterin.
:::

::: exercise exr:trnv-composite {level=2}
$g \colon N \to P$ pürüzsüz olsun, $c$ noktası $g$'nin bir regüler değeri olsun ve $Z = g^{-1}(c)$ olsun. $f \colon M \to N$ dönüşümünün $Z$'ye ancak ve ancak $c$, $g \circ f$'nin bir regüler değeri ise transversal olduğunu gösterin.
:::

::: exercise exr:trnv-special-linear {level=2}
$SL(n, \mathbb{R})$'nin, $n \times n$ matrislerin uzayının her $V$ doğrusal alt uzayına transversal olduğunu gösterin. Köşegen matrisler için ve $A^{\mathsf T} = -A$ koşulunu sağlayan $A$ matrisleri için kesişimin boyutunu bulun. İkinci kesişim hangi $n$ için boştur?
:::

::: exercise exr:trnv-sphere-off {level=2}
$Z \subseteq N$, kapalı bir alt küme olan $c$ koboyutlu bir altmanifold olsun ve $k < c$ olsun. Her sürekli $S^k \to N$ dönüşümünün $Z$ ile kesişmeyen bir dönüşüme homotop olduğunu gösterin. Ayrıca $k + 1 < c$ olsun. $N$ içinde homotop olan iki $S^k \to N \setminus Z$ dönüşümünün $N \setminus Z$ içinde de homotop olduğunu gösterin.
:::

::: exercise exr:trnv-sphere-null {level=2}
$k < n$ olsun. Sard teoremini kullanarak her sürekli $S^k \to S^n$ dönüşümünün sabit bir dönüşüme homotop olduğunu gösterin.
:::

::: exercise exr:trnv-compute-cubic {level=2 compute=true}
$y^3 + ay + b = 0$ denkleminin, $4a^3 + 27b^2$ ifadesinin işaretinin söylediğine göre üç ya da bir gerçek kökü vardır.

1. $0 < c \leq 27/4$ olsun. $|a| \leq c$, $|b| \leq c$ karesinin üç kök bulunan kısmını hesaplayın.
2. $c = 1/4$, $1$ ve $4$ için kareden $1000$ rastgele ikili alan bir program yazın. Her ikili için kökleri, $y^3 + ay + b$ ifadesinin kritik noktalarındaki değerlerinden sayın. Sonucu işaretle ve 1. maddeyle karşılaştırın.
3. Bu kübikler @sec:trnv-generic kısmındaki hangi dönüşümü betimler ve çift katlı kökü olan ikililer neden ortaya çıkmaz?
:::

::: exercise exr:trnv-noncompact {level=3}
$f \colon \mathbb{R} \to \mathbb{R}^2$, $f(x) = (x, 1/(1 + x^2))$ olsun ve $Z$, $x$ ekseni olsun. $Z$'ye transversal olmayan öyle $g_n$ pürüzsüz dönüşümleri kurun ki $\mathbb{R}$ üzerinde düzgün olarak $g_n \to f$ ve $g_n' \to f'$ olsun. Sonra $\mathbb{R}$ üzerinde öyle bir sürekli $\delta > 0$ bulun ki $|g - f| < \delta$ olması $g \pitchfork Z$ olmasını gerektirsin.
:::

::: exercise exr:trnv-embeddings-open {level=3}
1. $\gamma(t) = (\cos t, \sin t)$ olsun ve $g \colon \mathbb{R} \to \mathbb{R}^2$, $2\pi$ periyotlu ve bütün $t$ için $|g'(t) - \gamma'(t)| < 2/\pi$ koşulunu sağlayan pürüzsüz bir dönüşüm olsun. $g$'nin çemberin bir gömmesini tanımladığını gösterin.
2. $2/\pi$ yerine daha büyük bir sayı konamayacağını gösterin.
3. $M \subset \mathbb{R}^q$ kompakt olsun ve $f \colon M \to \mathbb{R}^K$ bir gömme olsun. $|f(x) - f(y)| \geq a |x - y|$ koşulunu sağlayan bir $a > 0$ bulunduğunu gösterin. Ayrıca öyle bir $C$ bulunduğunu gösterin ki her pürüzsüz $g$ için, $u = g - f$ olmak üzere, $|u(x) - u(y)| \leq C \, d_1(f, g) \, |x - y|$ olsun. Buradan @thm:trnv-stability için bir $\delta$ sayısı çıkarın.
:::

::: exercise exr:trnv-symmetric-rank {level=3}
Rankı $i$ olan simetrik $n \times n$ matrislerin, bütün simetrik $n \times n$ matrislerin uzayında $\tfrac12 (n - i)(n - i + 1)$ koboyutlu bir altmanifold oluşturduğunu gösterin. Bu altmanifoldun $A$'daki teğet uzayının, bütün $\mathbf{v}, \mathbf{w} \in \ker A$ için $\mathbf{v}^{\mathsf T} B \mathbf{w} = 0$ koşulunu sağlayan simetrik $B$ matrislerinden oluştuğunu gösterin. Genel konumdaki bir ya da iki parametreli bir ailede bir matrisin çekirdeği ne kadar büyüktür?
:::

::: exercise exr:trnv-distinct-values {level=3}
$M$ kompakt ve sınırı olmayan bir manifold olsun. Bütün kritik noktalarda Hesse matrisi tersinir olan ve farklı kritik noktalarda farklı değerler alan $M \to \mathbb{R}$ fonksiyonlarının $C^\infty$ topolojisinde açık ve yoğun bir küme oluşturduğunu gösterin.
:::

::: exercise exr:trnv-circle-maps {level=3}
Pürüzsüz bir $f \colon S^1 \to S^1$ dönüşümünün ancak ve ancak her $x$ kritik noktasında $f''(x) \neq 0$ ise ve farklı kritik noktaların değerleri farklıysa kararlı olduğunu gösterin. @exr:trnv-distinct-values alıştırmasının yöntemini $S^1$'e giden dönüşümler için kullanabilirsiniz, çünkü bu yöntem $f$'yi ve değerlerini yalnızca yerel olarak değiştirir. O zaman yöntemin ilk adımı, $L_0(S^1, S^1)$ için @thm:trnv-jet olur.
:::

::: exercise exr:trnv-triple-points {level=3}
$S$ sınırı olmayan kompakt bir yüzey olsun ve $f \colon S \to \mathbb{R}^3$ bir daldırma olsun. $f$'nin yakınında, her $d_q$ uzaklığına göre, şu özellikleri taşıyan bir $g$ daldırması bulunduğunu gösterin. $g(S)$'nin iki yaprağının buluştuğu yerde bu yapraklar birbirini bir açıyla keser. $x \neq y$ ve $g(x) = g(y)$ koşullarını sağlayan $(x, y)$ ikilileri, $S \times S$'nin $1$ boyutlu kompakt bir altmanifoldunu oluşturur. $\mathbb{R}^3$ içinde ters görüntüsünde üç nokta olan sonlu sayıda nokta vardır, dört nokta olan ise hiç yoktur.
:::

::: exercise exr:trnv-cusp-form {level=4 source=whitney1955}
$\mathbf{0}$, $g(\mathbf{0}) = 0$ olmak üzere $f(x, y) = (x, g(x, y))$ dönüşümünün bir sivri noktası olsun. Malgrange'ın bölme teoreminin [@golubitsky1973, Bölüm IV] bir özel durumu şunu söyler. $g(0, y)$'nin $0$'da $3$. mertebeden bir sıfırı olduğu için, $\mathbf{0}$ yakınındaki her pürüzsüz $u$ fonksiyonu, $\mathbf{0} \in \mathbb{R}^2$ yakınında pürüzsüz olan $\alpha$, $\beta$, $\gamma$ fonksiyonlarıyla şu biçimdedir:
$$ u = \alpha(f) \, y^2 + \beta(f) \, y + \gamma(f) $$
Bunu $u = y^3$ için kullanarak $f$'nin $(x, y^3 - xy)$ dönüşümü olduğu koordinatlar bulun.
:::

## Konuşalım

- Arkadaşınız şöyle diyor: “Teğet bir doğru o kadar seyrektir ki onu unutabiliriz.” Bir doğrunun hareket ettiği ve yolu üzerinde teğet olmak zorunda kaldığı bir deney gösterin. Bu bölümün hangi teoremi bir doğrudan, hangisi hareket eden bir doğrudan söz eder?
- Bir düğümün kâğıt üzerindeki çiziminde kesişmeler vardır, uzaydaki düğümde ise hiç yoktur. Her ikisini aynı boyut sayımıyla açıklayın. Çizim üçlü noktalardan neden kaçınabilir?
- Bir fincan kahveyi güneşte tutun ve dipteki parlak eğriye bakın. Nerede bir katlanma, nerede bir sivri nokta görüyorsunuz? Fincanı hareket ettirin. Sivri nokta kayboluyor mu?

*Proje.* Bir sürgüyle değişen iki kapalı eğri seçin, örneğin bir çember ve hareket eden bir elips. @sec:trnv-computing kısmındaki programı sürgünün birçok konumu için kullanın. Kesişme sayısının grafiğini çizin ve cevabın “kararsız” olduğu konumları işaretleyin. Sayının böyle bir konumda nasıl değiştiğini betimleyin.
