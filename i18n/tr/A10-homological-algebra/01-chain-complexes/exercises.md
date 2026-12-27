---
title: "Alıştırmalar"
source: content/A10-homological-algebra/01-chain-complexes/exercises.md
source_hash: "79f052b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:chcx-small {level=1}
$C$, $0, 1, 2$ derecelerinde $\mathbb{Z} \to \mathbb{Z}^2 \to \mathbb{Z}$ olsun; burada $d(n) = (2n, 0)$ ve $d(u, v) = 3v$'dir. $d^2 = 0$ olduğunu kontrol edin ve kohomolojiyi bulun.
:::

::: exercise exr:chcx-euler {level=1}
Vektör uzaylarının bir kompleksinin $0, 1, 2, 3$ derecelerindeki terimlerinin boyutları $2, 5, 4, 1$'dir ve başka yerlerde terimler $0$'dır. Kohomolojisinde $\dim H^0 = 1$ ve $H^2 = H^3 = 0$'dır. $\dim H^1$'i ve üç diferansiyelin ranklarını bulun.
:::

::: exercise exr:chcx-shift-write {level=1}
$C$, başka yerlerde $0$ olmak üzere, $C^0 \xrightarrow{d^0} C^1 \xrightarrow{d^1} C^2$ olsun. $C[1]$, $C[-1]$ ve $C[2]$'yi, terimlerin dereceleri ve dönüşümlerin işaretleriyle yazın.
:::

::: exercise exr:chcx-vector-square {level=1}
$k$ bir cisim ve $\alpha, \beta \in k$ olsun. Karenin içinde bütün $d_I = \alpha$ ve bütün $d_{II} = \beta$ olmak üzere, $p, q \in \{0, 1\}$ için $C^{p,q} = k$, başka yerlerde $0$ olsun. $\operatorname{Tot}(C)$'yi yazın ve onun ancak ve ancak $(\alpha, \beta) \neq (0, 0)$ ise asiklik olduğunu gösterin.
:::

::: exercise exr:chcx-homotopy-cohomology {level=2}
@prop:chcx-homotopy-cohomology önermesini keyfî bir Abel kategorisinde ispatlayın. (İpucu: $f - g = ds + sd$'nin $Z^i(A) \to A^i$ içermesiyle bileşkesini alın.)
:::

::: exercise exr:chcx-homotopy-equivalences {level=2}
$f\colon A \to B$ ve $g\colon B \to C$ komplekslerin morfizmaları olsun.

1. $f$, $g$ ve $gf$'den ikisi homotopi denkliği ise üçüncüsünün de öyle olduğunu gösterin.
2. $gf = 1_A$ olan ve $f$'si bir homotopi denkliği olmayan $f$ ve $g$ bulun.
:::

::: exercise exr:chcx-vector-spaces {level=2}
$C$, bir cisim üzerindeki vektör uzaylarının bir kompleksi olsun. $C$'nin, homotopi kategorisinde, terimleri $H^i(C)$ ve bütün diferansiyelleri $0$ olan komplekse izomorf olduğunu gösterin. Bundan, vektör uzaylarının kompleksleri arasındaki bir kuazi izomorfizmanın bir homotopi denkliği olduğunu çıkarın. (İpucu: $Z^i = B^i \oplus W^i$ ile $C^i = B^i \oplus W^i \oplus L^i$ seçin.)
:::

::: exercise exr:chcx-bounded-projective {level=2}
$C$, bütün $i > n$ için $C^i = 0$ olan, projektif modüllerin (@def:proj-projective) asiklik bir kompleksi olsun. Azalan tümevarımla, her $Z^i(C)$'nin projektif olduğunu ve her $0 \to Z^i(C) \to C^i \to Z^{i+1}(C) \to 0$ dizisinin parçalandığını gösterin. @exr:chcx-split alıştırmasından, $C$'nin büzülebilir olduğunu çıkarın.
:::

::: exercise exr:chcx-signs {level=2}
Hom kompleksinde (@eq:chcx-hom-complex) ve tensör çarpımında (@eq:chcx-tensor) $d^2 = 0$ olduğunu kontrol edin.
:::

::: exercise exr:chcx-swap {level=2}
$R$ değişmeli olsun ve $A$ ile $B$, $R$-modüllerin kompleksleri olsun. $a \in A^i$ ve $b \in B^j$ için $a \otimes b \mapsto (-1)^{ij}\, b \otimes a$'nın, komplekslerin bir $A \otimes_R B \to B \otimes_R A$ izomorfizması olduğunu gösterin. İşaretsiz dönüşüm komplekslerin bir morfizması mıdır?
:::

::: exercise exr:chcx-split {level=3}
$C$ bir Abel kategorisinde bir kompleks olsun. $C$'nin, ancak ve ancak asiklik ise ve her $Z^i(C) \to C^i$ içermesinin bir $C^i \to Z^i(C)$ retraksiyonu varsa büzülebilir olduğunu gösterin.
:::

::: exercise exr:chcx-dual-snake {level=3}
@eq:chcx-snake-diagram diyagramını $\mathcal{A}^{\mathrm{op}}$'ta okuyun. Bu yine @thm:chcx-snake teoremindeki gibi bir diyagramdır ve onun $\delta'$ bağlantı morfizması $\mathcal{A}$'nın bir $\ker c \to \operatorname{coker} a$ morfizmasıdır. İşaretsiz olarak $\delta' = \delta$ olduğunu gösterin. (İpucu: @eq:chcx-snake-rule kuralının dualini bir $m\colon \operatorname{coker} a \to T$ monosuyla yazın ve $m \delta p$'yi hesaplayın.)
:::

::: exercise exr:chcx-two-totals {level=3}
$k$ bir cisim olsun. $i \geq 1$ için $C^{-i,i} = k$, $i \geq 0$ için $C^{-i,i+1} = k$ ve öteki durumlarda $C^{p,q} = 0$ olsun. İki ucun da $k$ olduğu her yerde $d_I$ ve $d_{II}$, $k$'nin birim dönüşümü olsun.

1. $C$'yi çizin ve bütün satırların tam olduğunu kontrol edin.
2. $\operatorname{Tot}^{\Pi}(C)$'nin asiklik olduğunu gösterin.
3. $H^1(\operatorname{Tot}^{\oplus}(C)) \cong k$ olduğunu gösterin. @thm:chcx-acyclic-rows teoreminin ispatı nerede geçersiz olur?
:::

::: exercise exr:chcx-keeps-qis {level=3}
$F\colon \mathcal{A} \to \mathcal{B}$, Abel kategorileri arasında bir toplamsal funktör olsun ve $F$'nin kuazi izomorfizmaları kuazi izomorfizmalara gönderdiğini varsayın. $F$'nin iki yandan tam olduğunu gösterin.
:::

::: exercise exr:chcx-total-rank {level=4 source=walker2017}
$k$ bir cisim ve $R = k[x_1, \dots, x_d]$ olsun. $C$, kohomolojisi sıfırdan farklı olan ve $k$ üzerinde sonlu boyutlu olan, sonlu ranklı serbest $R$-modüllerin sınırlı bir kompleksi olsun. $C$'nin toplam rankı, terimlerinin ranklarının toplamıdır.

1. $K_j$, $0$ ve $1$ derecelerinde $R \xrightarrow{x_j} R$ olsun. $K_1 \otimes_R \cdots \otimes_R K_d$'nin toplam rankının $2^d$ olduğunu ve kohomolojisinin yalnız bir derecede $k$ olduğunu gösterin. (İpucu: @cor:chcx-rows-qis sonucunu kullanın.)
2. $d \geq 1$ olduğunda böyle her $C$'nin toplam rankının çift sayı olduğunu gösterin. (İpucu: kesirler cismiyle tensörleyin.) Demek ki toplam rank en az $2$'dir ve bu, $d = 1$ durumunu çözer.
3. Proje. Toplam rank en az $2^d$ olmak zorunda mıdır? @walker2017 makalesinin modüllerin çözülümleri için ne ispatladığını ve @iyengarwalker2018 makalesinin kompleksler için ne kurduğunu okuyun ve iki sonucu da bütün varsayımlarıyla ifade edin.
:::

::: exercise exr:chcx-complexity {level=4 source=dumasheckenbachsaunderswelker2003}
Proje. @alg:chcx-cohomology, topolojiden gelen örneklerde büyük olan ve elemanlarının çoğu sıfır olan matrislerin Smith normal biçimlerine ihtiyaç duyar.

1. $\{0, \dots, n\}$'nin en çok $k + 1$ elemanlı, boş olmayan bütün alt kümelerinin kompleksini, işaretleri alterne olan sınır dönüşümüyle alın. Paketi büyüyen $n$ ve $k$ için çalıştırın ve süreyi ve yok etme sırasındaki en büyük elemanın büyüklüğünü kaydedin.
2. Bunun yerine rankları birkaç asal modülünde hesaplayın. Bunlar neyi belirler ve ne açık kalır?
3. @dumasheckenbachsaunderswelker2003 makalesini okuyun ve onun yöntemlerini kendi yöntemlerinizle karşılaştırın.
:::

::: exercise exr:chcx-compute-derivative {level=2 compute=true}
$p$ bir asal ve $N \geq 1$ olsun. Türev, $\mathbb{F}_p$ üzerindeki, derecesi en çok $N$ olan polinomları $\deg g \leq N - 1$ olan $g\,dx$ formlarına gönderir. $\dim H^0$ ve $\dim H^1$'i matrisin $p$ modülündeki rankından bulan bir program yazın. $p = 2, 3, 5$ ve $N \leq 20$ için değerlerin tablosunu yapın, bir formül tahmin edin ve onu ispatlayın.
:::

::: exercise exr:chcx-lean-homotopy {level=2 lean=true}
Mathlib'de komplekslerin morfizmaları için `Homotopy f g` yapısı vardır. Homotop morfizmaların homolojide aynı olduğunu ispatlayın.

```lean
import Mathlib

open CategoryTheory

example {V : Type*} [Category V] [Abelian V] {A B : CochainComplex V ℤ}
    (f g : A ⟶ B) (h : Homotopy f g) (i : ℤ) :
    HomologicalComplex.homologyMap f i = HomologicalComplex.homologyMap g i := by
  sorry
```
:::

::: lean exr:chcx-lean-homotopy
:::
