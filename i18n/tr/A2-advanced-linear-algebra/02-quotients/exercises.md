---
title: Alıştırmalar
source: content/A2-advanced-linear-algebra/02-quotients/exercises.md
source_hash: "e7829af2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:quo-cosets-r3 {level=1}
$\mathbb{R}^3$ içinde $W$, $(1, 0, -1)$ vektörünün gerdiği alt uzay olsun.

1. $(1, 2, 3) + W = (3, 2, 1) + W$ midir?
2. $(1, 1, 1) + W = (0, 1, 0) + W$ midir?
3. $(0, 1, 0) + W$ yan kümesini noktalardan oluşan bir küme olarak betimleyin ve bunun bir alt uzay olup olmadığını söyleyin.
:::

::: exercise exr:quo-equal-cosets {level=1}
$W$, $V$'nin bir alt uzayı olsun; $u$ ve $v$ de $V$'nin vektörleri olsun.

1. $u + W = v + W$ eşitliğinin ancak ve ancak $u \in v + W$ olduğunda sağlandığını gösterin.
2. $u + W$ ve $v + W$ yan kümelerinin ortak bir vektörü varsa bu yan kümelerin eşit olduğunu gösterin.
3. $v + W$ kümesinin $V$'nin bir alt uzayı olması için $v$'nin $W$ içinde olması gerektiğini gösterin.
:::

::: exercise exr:quo-basis-r3 {level=1}
$\mathbb{R}^3$ içinde $W$, $(1, 1, 0)$ ve $(0, 1, 1)$ vektörlerinin gerdiği alt uzay olsun.

1. İki vektörü indirgenmiş basamak biçimine getirin ve pivot sütunlarını bulun.
2. @alg:quo-normal-form ile $(1, 2, 3)$ vektörünün normal biçimini bulun.
3. $\mathbb{R}^3/W$ için bir taban verin ve $(1, 2, 3) + W$ yan kümesinin bu tabandaki koordinatlarını yazın.
:::

::: exercise exr:quo-affine {level=1}
1. $\mathbb{R}^3$ içinde $x + 2y + z = 4$ denkleminin çözümlerinin bir $v + W$ yan kümesi oluşturduğunu gösterin. $W$'yi ve bir $v$ vektörünü verin.
2. $A$, $m \times n$ bir matris ve $b$, $Ax = b$ denklemini çözülebilir yapan bir vektör olsun. Çözüm kümesinin $\ker A$'nın bir yan kümesi olduğunu ve iki $b$ sağ tarafının aynı yan kümeyi yalnızca eşit olduklarında verdiğini gösterin.
:::

::: exercise exr:quo-polynomials-mod-p {level=2}
1. $\mathbb{Q}[x]/(x^3 - 2)$ içinde $x^4 + x^3 + 1 + (x^3 - 2)$ yan kümesini @prop:quo-polys-mod-p içindeki tabanda yazın.
2. $\mathbb{F}_5$ üzerinde $p = x^2 + 2x + 3$ olsun. $x^3$'ün $p$'ye göre kalanını bulun.
3. $\mathbb{F}_5[x]/(p)$ kaç elemanlıdır?
:::

::: exercise exr:quo-induced-maps {level=2}
$T \colon V \to V$ doğrusal olsun ve $W$, $T(W) \subseteq W$ koşulunu sağlayan bir alt uzay olsun.

1. $\bar{T}(v + W) = T(v) + W$ tanımının $V/W$ üzerinde iyi tanımlı bir doğrusal dönüşüm verdiğini gösterin. (@thm:quo-universal teoremini $q \circ T$ dönüşümüne uygulayın.)
2. $\mathbb{R}^3$ üzerinde $T(x, y, z) = (x + y, y, 2z)$ olsun ve $W$, $e_1$'in gerdiği alt uzay olsun. $T(W) \subseteq W$ olduğunu kontrol edin ve $\bar{T}$'nin $e_2 + W$, $e_3 + W$ tabanındaki matrisini bulun.
3. $\mathbb{R}^2$ üzerinde $T(x, y) = (y, x)$ ve $W$, $e_1$'in gerdiği alt uzay olsun. $T(W) \subseteq W$ koşulunun gerekli olduğunu bu örnekle gösterin.
:::

::: exercise exr:quo-hamming {level=2}
$H$, $\mathbb{F}_2$ üzerinde $3 \times 7$ bir matris olsun; $j$. sütunu $j$ sayısının ikilik basamaklarından oluşsun. $C = \ker H$ Hamming kodu olsun.

1. $H$'nin rankının 3 olduğunu gösterin ve $\dim C$ değerini ve kod kelimelerinin sayısını bulun.
2. @thm:quo-first-isomorphism ile, iki vektörün neden ancak ve ancak $H$ onlara aynı değeri, yani sendromu, verdiğinde $C$'nin aynı yan kümesinde olduğunu açıklayın.
3. $C$'nin 8 yan kümesinin her birinin, en çok bir elemanı 1 olan tek bir vektör içerdiğini gösterin.
4. Bir kod kelimesi gönderiliyor ve bir biti değişiyor. Sendromun değişen biti nasıl bulduğunu açıklayın.
:::

::: exercise exr:quo-second-iso-example {level=2}
$\mathbb{R}^4$ içinde $U$, $e_1, e_2, e_3$ vektörlerinin, $W$ ise $e_3, e_4$ vektörlerinin gerdiği alt uzay olsun.

1. $U \cap W$ ve $U + W$ alt uzaylarını bulun.
2. $U/(U \cap W)$ ve $(U + W)/W$ için tabanlar verin ve @thm:quo-second-isomorphism izomorfizmasının bunlar üzerindeki karşılığını yazın.
:::

::: exercise exr:quo-universal-unique {level=3}
$W$, $V$'nin bir alt uzayı olsun. $Q$ bir uzay ve $p \colon V \to Q$, $W$ üzerinde sıfır olan bir doğrusal dönüşüm olsun. $W$ üzerinde sıfır olan her doğrusal $T$ dönüşümünün, $Q$ üzerinde tek bir doğrusal $S$ için $S \circ p$ biçiminde olduğunu varsayın. $\varphi \circ q = p$ koşulunu sağlayan tek bir $\varphi \colon V/W \to Q$ izomorfizmasının var olduğunu gösterin. Yani evrensel özellik $V/W$'yi izomorfizma farkıyla belirler.
:::

::: exercise exr:quo-alternating-proof {level=3}
$0 \to V_1 \xrightarrow{f_1} V_2 \xrightarrow{f_2} \cdots \xrightarrow{f_{n-1}} V_n \to 0$ tam dizi olsun ve bütün $V_i$ sonlu boyutlu olsun. $\sum_{i=1}^n (-1)^i \dim V_i = 0$ olduğunu ispatlayın. (Diziyi $0 \to \ker f_i \to V_i \to \operatorname{im} f_i \to 0$ kısa tam dizilerine ayırın.)
:::

::: exercise exr:quo-continuous-mod-zero {level=3}
$V$, $[0, 1]$ üzerinde sürekli gerçek fonksiyonların uzayı olsun.

1. $W_1$, $f(0) = f(1) = 0$ koşulunu sağlayan $f$ fonksiyonlarının kümesi olsun. $\operatorname{codim} W_1$ değerini bulun.
2. $W_2$, $[0, \tfrac12]$ üzerinde sıfır olan $f$ fonksiyonlarının kümesi olsun. $V/W_2$ uzayının $[0, \tfrac12]$ üzerindeki sürekli fonksiyonların uzayına izomorf olduğunu ve bu yüzden sonsuz boyutlu olduğunu gösterin.
:::

::: exercise exr:quo-sequences-mod-finite {level=3}
$V = F^{\mathbb{N}}$, $F$ üzerindeki bütün dizilerin uzayı olsun ve $W$, yalnızca sonlu sayıda terimi sıfırdan farklı olan dizilerin alt uzayı olsun. Her $\ell$ asalı için $a_\ell$, $\ell$'nin katlarında $1$, başka yerlerde $0$ olan dizi olsun. $a_\ell + W$ yan kümelerinin $V/W$ içinde bağımsız olduğunu ve böylece $V/W$'nin sonsuz boyutlu olduğunu gösterin.
:::

::: exercise exr:quo-correspondence-count {level=3}
$U$, $\mathbb{F}_q^n$ içinde $k$ boyutlu bir alt uzay olsun. @thm:quo-correspondence ile $U$'yu içeren $m$ boyutlu alt uzayların sayısının, $\mathbb{F}_q^{n-k}$ içindeki $m - k$ boyutlu alt uzayların sayısı olduğunu gösterin. @prop:fld-count-subspaces ile $q = 2$, $n = 4$, $k = 1$ ve $m = 2$ için bu sayıyı bulun.
:::

::: exercise exr:quo-cardinal-dimension {level=4 source=roman2008}
$W$, herhangi bir $V$ vektör uzayının bir alt uzayı olsun.

1. Kardinaller olarak $\dim V = \dim W + \dim V/W$ olduğunu gösterin.
2. Sonsuz boyutlu bir uzayda sonlu koboyutlu bir alt uzayın boyutunun uzayın boyutuna eşit olduğu sonucunu çıkarın.
3. $\mathbb{R}[x]$ içinde $\dim W = \dim V/W$ olan bir $W$ alt uzayı verin.
:::

::: exercise exr:quo-modules {level=4 source=noether1927}
Değişmeli bir $R$ halkası üzerindeki bir modül, skalerleri $R$'den olmak üzere vektör uzayının kurallarını sağlar; bu skalerlerin tersi olmayabilir. Örneğin her değişmeli grup, $R = \mathbb{Z}$ üzerinde bir modüldür. Bu bölümün ispatlarını modüller için gözden geçirin. Yan kümelerin, bölüm modülünün, @thm:quo-universal teoreminin ve üç izomorfizma teoreminin geçerli olduğunu gösterin. @thm:quo-dimension ve @prop:quo-split sonuçlarının geçerli olmadığını, $\mathbb{Z}$ modülü ve alt modülü $2\mathbb{Z}$ ile gösterin.
:::

::: exercise exr:quo-normal-form-compute {level=2 compute=true}
$\mathbb{F}_5^4$ içinde $W$, $(1, 2, 3, 4)$ ve $(0, 1, 1, 1)$ vektörlerinin gerdiği alt uzay olsun. `examples/A2/quotient` programını ya da kendi programınızı kullanarak $\mathbb{F}_5^4$ içindeki 625 vektörü normal biçimlerine göre sınıflandırın. Yan kümeleri ve büyüklüklerini sayın ve sayımın @thm:quo-dimension ile uyuştuğunu kontrol edin.
:::

::: exercise exr:quo-lean-first-iso {level=2 lean=true}
Mathlib ile Lean içinde `f.quotKerEquivRange`, bir `f` doğrusal dönüşümü için @thm:quo-first-isomorphism izomorfizmasıdır ve `Submodule.finrank_quotient_add_finrank`, @eq:quo-dimension formülüdür. Bir `K` cismi ve üzerinde `V`, `W` uzayları için bunları kullanarak aşağıdakileri ifade edin ve ispatlayın.

1. `V ⧸ LinearMap.ker f`, `LinearMap.range f` ile izomorftur.
2. İzomorfizma, `v` elemanının sınıfını `f v` elemanına gönderir.
3. `V` sonlu boyutluysa ve `U` bir alt uzaysa `finrank K (V ⧸ U) + finrank K U = finrank K V` olur.
:::

::: lean exr:quo-lean-first-iso
:::
