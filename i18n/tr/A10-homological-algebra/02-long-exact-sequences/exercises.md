---
title: "Alıştırmalar"
source: content/A10-homological-algebra/02-long-exact-sequences/exercises.md
source_hash: "bf6e3aff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lexh-mod-three {level=1}
Serbest Abel gruplarının bir $C$ kompleksi için $H^0(C) = \mathbb{Z} \oplus \mathbb{Z}/9$'dur ve başka kohomoloji yoktur. Bütün $i$'ler için $H^i(C/3C)$'yi bulun.
:::

::: exercise exr:lexh-zero-map {level=1}
$0\colon A \to B$ sıfır morfizmasının konisinin $A[1] \oplus B$ olduğunu gösterin. @eq:lexh-cone-long neye dönüşür?
:::

::: exercise exr:lexh-cone-iso {level=1}
$f\colon A \to B$ komplekslerin bir izomorfizması olsun. $\operatorname{cone}(f)$'nin büzülebilir olduğunu gösteren bir homotopi yazın ve onu kontrol edin. (İpucu: @eq:lexh-cone-identity içindeki $h$'yi değiştirin.)
:::

::: exercise exr:lexh-acyclic-term {level=1}
$0 \to A \to B \to C \to 0$ bir Abel kategorisinde komplekslerin bir kısa tam dizisi ve $A$ asiklik olsun. Uzun tam dizinin hangi terimleri $0$ olur ve $B \to C$ için bundan ne çıkar? Yalnızca $i \neq 0$ için $H^i(A) = 0$ ise ne elde edersiniz?
:::

::: exercise exr:lexh-natural {level=2}
@prop:lexh-natural önermesini @prop:lexh-delta-formula ile ispatlayın.
:::

::: exercise exr:lexh-homotopic-cones {level=2}
$f\colon A \to B$, $f'\colon A' \to B'$, $\alpha\colon A \to A'$ ve $\beta\colon B \to B'$ komplekslerin morfizmaları olsun ve bir $t$ homotopisi için $\beta f - f'\alpha = dt + td$ olsun.

1. $u(a, b) = (\alpha a,\ \beta b + ta)$'nın, $u\iota = \iota'\beta$ ve $\pi' u = \alpha[1]\pi$ olan bir $\operatorname{cone}(f) \to \operatorname{cone}(f')$ morfizması olduğunu gösterin.
2. Bundan, homotop $f, f'\colon A \to B$ morfizmalarının konilerinin izomorf olduğunu çıkarın.
:::

::: exercise exr:lexh-composite {level=2}
$f\colon A \to B$ komplekslerin bir morfizması, $e\colon A' \to A$ ve $g\colon B \to B'$ homotopi denklikleri olsun. $\operatorname{cone}(fe)$, $\operatorname{cone}(f)$ ve $\operatorname{cone}(gf)$'nin homotopi denk olduğunu gösterin. (İpucu: @exr:lexh-homotopic-cones, @eq:lexh-hom-out ve beş lemmasını kullanın.)
:::

::: exercise exr:lexh-euler {level=2}
$0 \to A \to B \to C \to 0$ vektör uzaylarının komplekslerinin bir kısa tam dizisi olsun ve $A$'nın kohomolojisinin toplam boyutu sonlu olduğunda $\chi(A) = \sum_i (-1)^i \dim H^i(A)$ olsun.

1. Üç kompleksten ikisinin kohomolojisinin toplam boyutu sonlu ise üçüncününkinin de sonlu olduğunu ve o zaman $\chi(B) = \chi(A) + \chi(C)$ olduğunu gösterin. Komplekslerin terimlerinin boyutu sonsuz olabilir.
2. Böyle komplekslerin her $f\colon A \to B$ morfizması için $\chi(\operatorname{cone}(f)) = \chi(B) - \chi(A)$ olduğunu gösterin.
:::

::: exercise exr:lexh-filtered {level=2}
@prop:lexh-filtered önermesini ispatlayın. (İpucu: madde 1, elemanlarla bir takiptir. Madde 2 için @prop:chcx-exact-functors önermesini kullanın.)
:::

::: exercise exr:lexh-two-of-three {level=2}
$(\alpha, \beta, \gamma)$ bir Abel kategorisinde komplekslerin kısa tam dizilerinin bir morfizması olsun. $\alpha$, $\beta$ ve $\gamma$'dan ikisi kuazi izomorfizma ise üçüncüsünün de öyle olduğunu gösterin. Kohomolojide $\alpha$ ve $\gamma$'nın $0$ olduğu ve $\beta$'nın $0$ olmadığı bir örnek verin.
:::

::: exercise exr:lexh-not-split {level=3}
$A \to B \to C$ bir toplamsal kategoride bir derece derece parçalanan dizi ve $s$, $r$ ve $\theta$, @thm:lexh-split-cone teoremindeki gibi olsun.

1. Parçalanmaların öteki her seçiminin, bir $u^i\colon C^i \to A^i$ ailesiyle, $s' = s + fu$ ve $r' = r - ug$ olduğunu ve $\theta' = \theta + du - ud$ olduğunu gösterin.
2. Bundan, $s$'nin ancak ve ancak $\theta\colon C \to A[1]$, $0$'a homotop ise $d$ ile değişmeli olarak seçilebileceğini çıkarın.
3. $0 \to \mathbb{Z} \to \operatorname{cone}(1_{\mathbb{Z}}) \to \mathbb{Z}[1] \to 0$'ın her derecede parçalandığını, ama komplekslerin bir dizisi olarak parçalanmadığını gösterin.
:::

::: exercise exr:lexh-hexagon {level=3}
Bir *periyodik kompleks*, iki $C^0, C^1$ değişmeli grubundan ve her iki bileşkede $d^2 = 0$ olan $d\colon C^0 \to C^1$ ve $d\colon C^1 \to C^0$ homomorfizmalarından oluşur. Demek ki dereceler $2$ modülündeki tam sayılardır. İki kohomoloji grubu vardır: $H^0$ ve $H^1$.

1. Periyodik komplekslerin bir kısa tam dizisinin altı gruptan oluşan bir tam altıgen verdiğini gösterin.
2. $H^0(C)$ ve $H^1(C)$'nin sonlu olduğunu varsayın ve $h(C) = |H^0(C)| / |H^1(C)|$ alın. Bütün bu grupların sonlu olduğu bir kısa tam dizide $h(B) = h(A) h(C)$ olduğunu gösterin.
3. $C^0$ ve $C^1$ sonlu olsun. $h(C) = |C^0| / |C^1|$ olduğunu gösterin. Demek ki mertebeleri aynı olduğunda $h(C) = 1$'dir.
:::

::: exercise exr:lexh-triple {level=3}
@prop:lexh-triple önermesini ispatlayın. Örgünün değişmeli parçalarını listeleyin ve her biri için, onu ispatlayan, kısa tam dizilerin morfizmasını belirtin.
:::

::: exercise exr:lexh-negative {level=3}
$\mathcal{A}$ bir Abel kategorisi olsun. $\mathsf{K}(\mathcal{A})$'daki bir $A \to B \to Z \to A[1]$ dizisine, bir $(f, \iota, \pi)$ koni üçgenine izomorf ise *seçkin*, $(f, \iota, -\pi)$ dizilerinden birine izomorf ise *negatif* deyin. Bir izomorfizma $\alpha$, $\beta$, $\gamma$ ve $\alpha[1]$ izomorfizmalarından oluşur.

1. $(u, v, w)$ negatif ise $(v, w, -u[1])$'in de negatif olduğunu gösterin. Demek ki @thm:lexh-rotation negatif diziler için aynı biçimdedir.
2. Komplekslerin bir kısa tam dizisi için, $f$'nin negatif dizisinin $\delta$ bağlantı morfizmasını işaretsiz verdiğini gösterin.
3. $f = 3\colon \mathbb{Z} \to \mathbb{Z}$ olsun. $\operatorname{Hom}_{\mathsf{K}(\mathsf{Ab})}(\operatorname{cone}(f), \operatorname{cone}(f)) = \mathbb{Z}/3$ olduğunu ve $(f, \iota, \pi)$'nin negatif olmadığını gösterin.
:::

::: exercise exr:lexh-couple {level=4 source=weibel1994}
Proje. $C$ sonlu ranklı serbest Abel gruplarının sınırlı bir kompleksi ve $p$ bir asal olsun. $D$, $H^i(C)$'lerin toplamı, $E$ ise $H^i(C/pC)$'lerin toplamı olsun. $n = p$ için @eq:lexh-n dizisinin uzun tam dizisi bir $D \xrightarrow{p} D \xrightarrow{\rho} E \xrightarrow{\delta} D$ tam üçgenidir.

1. $D' = pD$ ve $E' = \ker \beta / \operatorname{im} \beta$ alın. Birincisi $p$ olmak üzere $D' \to D' \to E' \to D'$ dizisini tam yapan morfizmalar bulun. (İpucu: $px$'i $\rho(x)$'in sınıfına gönderin.)
2. Bunu tekrarlayın. $H^{i+1}(C)$'nin bir $\mathbb{Z}/p^k$ toplam teriminin, $k$ adımına kadar kalan iki sınıf verdiğini ve o adımın bağlantı bileşkesinin onları birleştirdiğini gösterin.
3. Bütün adımların $E$ grupları $H(C)$'nin hangi parçasını belirler? [@weibel1994, Kısım 5.9] içindeki Bockstein spektral dizisiyle karşılaştırın.
:::

::: exercise exr:lexh-realize {level=4 source=weibel1994}
Proje. $R$-modüllerin hangi uzun tam dizileri, $R$-modüllerin komplekslerinin bir kısa tam dizisinden gelir?

1. $R$ bir cisim olsun. Her uzun tam dizinin böyle bir diziden geldiğini gösterin.
2. $R = \mathbb{Z}/4$ olsun ve $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ tam dizisini ele alın. Onu, $H^0(B) = \mathbb{Z}/2$ ve öteki bütün gruplar $0$ olmak üzere, $H^0(B) \to H^0(C) \to H^1(A) \to H^1(B) \to H^1(C)$ olarak okuyun. $\mathbb{Z}/4$ üzerindeki komplekslerden gelmediğini gösterin.
3. Aynı dizinin değişmeli grupların komplekslerinden geldiğini gösterin. Bunu halkanın hangi özelliği belirler? (İpucu: Bölüm 5'te $\operatorname{Ext}^3$ hakkında olanı okuyun.)
:::

::: exercise exr:lexh-compute-bockstein {level=2 compute=true}
Sonlu ranklı serbest Abel gruplarının sınırlı bir $C$ kompleksini ve bir $p$ asalını alan ve bütün $\beta\colon H^i(C/pC) \to H^{i+1}(C/pC)$'lerin matrislerini döndüren bir program yazın. $\beta^2 = 0$'ı rastgele kompleksler üzerinde test edin. $\beta$'nın rankını, @alg:chcx-cohomology ile bulduğunuz, $C$'nin kohomolojisindeki $\mathbb{Z}/p$ toplam terimlerinin sayısıyla karşılaştırın.
:::

::: exercise exr:lexh-lean-cone {level=2 lean=true}
Mathlib'de koni `CochainComplex.mappingCone` olarak vardır ve koni üçgeni homotopi kategorisinde seçkindir. Konisi asiklik olan bir morfizmanın bir kuazi izomorfizma olduğunu ispatlayın.

```lean
import Mathlib

open CategoryTheory

example {V : Type*} [Category V] [Abelian V] {A B : CochainComplex V ℤ}
    (f : A ⟶ B) (h : (CochainComplex.mappingCone f).Acyclic) : QuasiIso f := by
  sorry
```
:::

::: lean exr:lexh-lean-cone
:::
