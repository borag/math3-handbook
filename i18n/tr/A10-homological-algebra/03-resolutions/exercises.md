---
title: "Alıştırmalar"
source: content/A10-homological-algebra/03-resolutions/exercises.md
source_hash: "578afab4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:resl-z6-z36 {level=1}
$\mathbb{Z}/6$'nın $\mathbb{Z}/36$ üzerinde bir serbest çözülümünü bulun ve bu halka üzerinde $\operatorname{pd} \mathbb{Z}/6 = \infty$ olduğunu gösterin.
:::

::: exercise exr:resl-zn-over-z {level=1}
@ex:resl-z-injective örneğindeki $0 \to \mathbb{Z}/n \to \mathbb{Q}/\mathbb{Z} \xrightarrow{n} \mathbb{Q}/\mathbb{Z} \to 0$ dizisinin $n \geq 1$ için tam olduğunu gösterin. $m \geq 1$ için iki injektif terime $\operatorname{Hom}(\mathbb{Z}/m, -)$'yi uygulayın ve kohomolojiyi bulun.
:::

::: exercise exr:resl-lift-three {level=1}
$P$, $\mathbb{Z}/4$'ün $\mathbb{Z} \xrightarrow{4} \mathbb{Z}$ çözülümü olsun. $\mathbb{Z}/4$ üzerinde $3$ ile çarpmanın $P$'ye bütün kaldırmalarını ve bunların herhangi ikisi arasında bir homotopi bulun.
:::

::: exercise exr:resl-pd-sum {level=1}
Yeterince projektif nesnesi olan bir Abel kategorisinde $\operatorname{pd}(M \oplus N) = \max(\operatorname{pd} M, \operatorname{pd} N)$ olduğunu gösterin.
:::

::: exercise exr:resl-unique {level=2}
@cor:resl-unique sonucunu @thm:resl-comparison teoreminden ispatlayın.
:::

::: exercise exr:resl-schanuel {level=2}
@prop:resl-schanuel lemmasını ispatlayın. (İpucu: $W$, $(f, -f')\colon P \oplus P' \to M$'nin çekirdeği olsun. Örtülerle, $W \to P'$'nün, çekirdeği $K$ olan bir epi olduğunu gösterin.)
:::

::: exercise exr:resl-finite-groups {level=2}
Sonlu değişmeli grupların kategorisinde yalnızca $0$'ın projektif nesne olduğunu gösterin. (İpucu: sıfırdan farklı bir $P \to \mathbb{Z}/p$ dönüşümünü her $m$ için $\mathbb{Z}/p^m$ üzerinden kaldırın.)
:::

::: exercise exr:resl-product {level=2}
$I$, bir Abel kategorisinde $I_j$ nesnelerinin bir ailesinin çarpımı olsun ve bu çarpımın var olduğunu varsayın. Bütün $I_j$'ler injektif ise $I$'nin injektif olduğunu ve $I$ injektif ise bütün $I_j$'lerin injektif olduğunu gösterin.
:::

::: exercise exr:resl-zn-injective {level=2}
Baer ölçütüyle, $\mathbb{Z}/n$'nin $\mathbb{Z}/n$ üzerinde injektif bir modül olduğunu gösterin. $\mathbb{Z}/2$, $\mathbb{Z}/4$ üzerinde ve $\mathbb{Z}/6$ üzerinde injektif midir?
:::

::: exercise exr:resl-finite-index {level=2}
$A$ burulmasız bir değişmeli grup ve $B$, indeksi sonlu olan bir alt grup olsun. $A$'nın bir injektif zarfının $B$'nin de bir injektif zarfı olduğunu gösterin. Bunun yanlış olduğu, burulması olan bir $A$ grubu örneği verin.
:::

::: exercise exr:resl-minimal-summand {level=3}
@prop:resl-minimal-injective önermesini ispatlayın.

1. $\varphi\colon I \to J$ ve $\psi\colon J \to I$, $1_M$'yi kaldırsın. $n$ üzerinde tümevarımla $\psi^n\varphi^n$'nin bir izomorfizma olduğunu gösterin.
2. Bundan, injektif modüllerin bir $T$ kompleksi için $J \cong I \oplus T$ olduğunu ve $T$'nin büzülebilir olduğunu çıkarın.
3. $J$ de minimal olduğunda $T = 0$ olduğunu ve $I$'nin uzunluğunun $\operatorname{id} M$ olduğunu gösterin.
:::

::: exercise exr:resl-pid {level=3}
$R$ bir esas ideal bölgesi olsun. Her $M$ $R$-modülü için $\operatorname{id} M \leq 1$ olduğunu gösterin. Hangi sonlu üreteçli $M$'ler için $\operatorname{id} M = 0$'dır?
:::

::: exercise exr:resl-truncated-hull {level=3}
$k$ bir cisim, $n \geq 1$ ve $R = k[x]/(x^n)$ olsun. $R$'nin injektif bir $R$-modül olduğunu ve $x^{n-1}R \subseteq R$'nin onu $k$'nin bir injektif zarfı yaptığını gösterin. $k$'nin minimal injektif çözülümünü bulun.
:::

::: exercise exr:resl-finite-space {level=3}
$X$ sonlu bir topolojik uzay ve $U_x$, $x$'i içeren en küçük açık küme olsun. $\mathsf{Sh}(X, \mathsf{Ab})$'de yeterince projektif nesne olduğunu gösterin. (İpucu: @sec:resl-enough-injectives kısmındaki $\mathbb{Z}_{U_x}$ demeti için $\operatorname{Hom}(\mathbb{Z}_{U_x}, \mathcal{F}) \cong \mathcal{F}(U_x) = \mathcal{F}_x$ olduğunu gösterin.)
:::

::: exercise exr:resl-finitistic {level=4 source=cummings2024}
$R$, bir $k$ cismi üzerinde sonlu boyutlu bir cebir olsun. $R$'nin *finitistik boyutu*, $\operatorname{pd} M < \infty$ olan bütün sonlu üreteçli $M$ modülleri üzerinden $\operatorname{pd} M$ sayılarının supremumudur.

1. $R = k[x]/(x^n)$ için $0$ olduğunu gösterin.
2. $R$, $k$ üzerindeki üst üçgensel $2 \times 2$ matrislerin halkası olsun. $1$ olduğunu gösterin. (İpucu: iki ayrışmaz projektif $P$ modülünün her biri için $\operatorname{rad} P$ projektiftir.)
3. Proje. Finitistik boyut her $R$ için sonlu mudur? Bu soruyu, yani finitistik boyut sanısını okuyun ve yanıtın hangi cebir sınıfları için bilindiğini rapor edin.
:::

::: exercise exr:resl-perfect {level=4 source=bass1960}
Her sol $R$-modülün bir projektif örtüsü varsa (@sec:resl-hulls) bir $R$ halkasına *sol mükemmel* denir.

1. $\mathbb{Z}/2$'nin $\mathbb{Z}$ üzerinde projektif örtüsü olmadığını gösterin. Demek ki $\mathbb{Z}$ mükemmel değildir.
2. Bir $k$ cismi için $R = k[x]/(x^2)$ olsun. $R$'nin mükemmel olduğunu gösterin.
3. Proje. Bass'ın makalesinin [@bass1960] başlığı, yarı birincil halkaların homolojik bir genelleştirmesini duyurur. Makaleyi ya da mükemmel halkalar üzerine bir ders kitabını okuyun ve bulduğunuz bir karakterizasyonun bir yönünü ispatlayın.
:::

::: exercise exr:resl-ranks {level=2 compute=true}
$R = \mathbb{F}_2[x, y]/(x^2, y^2)$ olsun. $\mathbb{F}_2$'nin $R$ üzerindeki minimal serbest çözülümünün ilk on teriminin ranklarını hesaplayın. Sonra gördüğünüz formülü ispatlayın. (İpucu: iki çözülümü $\mathbb{F}_2$ üzerinde tensörleyin.)
:::

::: exercise exr:resl-lean {level=2 lean=true}
Lean'de, bir Abel kategorisinin bir nesnesinin iki projektif çözülümünün homotopi denk olduğunu gösterin.

```lean
import Mathlib

open CategoryTheory

example {C : Type*} [Category C] [Abelian C] {X : C}
    (P Q : ProjectiveResolution X) :
    Nonempty (HomotopyEquiv P.complex Q.complex) := by
  sorry
```
:::

::: lean exr:resl-lean
:::
