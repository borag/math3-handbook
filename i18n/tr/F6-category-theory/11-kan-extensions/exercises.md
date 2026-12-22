---
title: "Alıştırmalar"
source: content/F6-category-theory/11-kan-extensions/exercises.md
source_hash: "61c47c5a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:kan-restriction-functor {level=1}
$K \colon \mathcal{C} \to \mathcal{D}$ bir funktör olsun. $K^\ast(S) = S \circ K$ ve $K^\ast(\beta) = \beta K$'nin, @def:fnt-horizontal tanımındaki kılçıklamayla, bir $K^\ast \colon [\mathcal{D}, \mathcal{E}] \to [\mathcal{C}, \mathcal{E}]$ funktörü tanımladığını gösterin. $G$-kümelerinin bir $H$ alt grubuna kısıtlanmasının bir funktör olduğu sonucunu çıkarın.
:::

::: exercise exr:kan-colimit-point {level=1}
$\mathcal{C}$ üç nesneli ayrık kategori olsun ve $F \colon \mathcal{C} \to \mathsf{Set}$, $2$, $3$ ve $4$ elemanlı kümeleri alsın. $! \colon \mathcal{C} \to \mathsf{1}$ boyunca $\operatorname{Lan}_{!} F$ ve $\operatorname{Ran}_{!} F$'yi eleman sayılarıyla birlikte hesaplayın ve birimi ve kobirimi verin.
:::

::: exercise exr:kan-trivial-induced {level=1}
$H$, $X$ üzerinde aşikâr etkiyle etki etsin. $G$ yalnızca yan kümeler üzerinde etki etmek üzere $G \times_H X \cong G/H \times X$ olduğunu gösterin. $S_3$'teki $H = \{e, (1\,2)\}$ ve $|X| = 3$ için elemanları ve yörüngeleri sayın.
:::

::: exercise exr:kan-comma-identity {level=1}
$(d, 1_d)$'nin $(1_{\mathcal{D}} \downarrow d)$'nin bir son nesnesi olduğunu ve $(d, 1_d)$'nin $(d \downarrow 1_{\mathcal{D}})$'nin bir başlangıç nesnesi olduğunu gösterin. @eq:kan-pointwise ile, her $F \colon \mathcal{D} \to \mathcal{E}$ için $\operatorname{Lan}_{1} F \cong F \cong \operatorname{Ran}_{1} F$ olduğu sonucunu çıkarın.
:::

::: exercise exr:kan-induced-orbits {level=2}
$H \le G$ olsun ve $X$ bir $H$-kümesi olsun. $[g, x] \mapsto H x$'in, $G \times_H X$'in $G$-yörüngelerinden $X$'in $H$-yörüngelerine birebir örten bir fonksiyon verdiğini gösterin. $[e, x]$'in $G$'deki sabitleyeninin, $x$'in $H$'deki sabitleyeni olduğunu gösterin. $G \times_H X$'in, her $H x$ $H$-yörüngesi için bir tane olmak üzere $G/H_x$ $G$-kümelerinin ayrık birleşimi olduğu sonucunu ve @prop:kan-counts önermesinin birinci sayımını çıkarın.
:::

::: exercise exr:kan-coinduced {level=2}
$S_3$'te $H = \{e, (1\,2)\}$ olsun ve $(1\,2)$, $X = \{0, 1\}$ üzerinde takas olarak etki etsin. $\operatorname{Hom}_H(S_3, X)$'in elemanlarını listeleyin ve $S_3$'ün bunlar üzerindeki yörüngelerini eleman sayılarıyla bulun.
:::

::: exercise exr:kan-discrete-inclusion {level=2}
$K$, $\{0, 1\}$ ayrık kategorisinin $\mathsf{2}$ içine içermesi olsun ve $F(0) = A$, $F(1) = B$ olsun. $\operatorname{Lan}_K F$ ve $\operatorname{Ran}_K F$'yi, $0 \to 1$ morfizması üzerindeki değerleriyle birlikte, @eq:kan-pointwise ile hesaplayın. $|A| = 2$ ve $|B| = 3$ için eleman sayılarını verin.
:::

::: exercise exr:kan-discrete-presheaf {level=2}
$\mathcal{C}$ ayrık bir kategori olsun. $\mathcal{C}$ üzerindeki her $P$ ön demeti için $\operatorname{el}(P)$'nin ayrık olduğunu gösterin. @thm:kan-density teoreminden $P$'nin temsil edilebilir ön demetlerin bir koçarpımı olduğu sonucunu çıkarın ve $\mathsf{y}(c)$'nin kaç kopyasını kullandığını söyleyin.
:::

::: exercise exr:kan-end-nat-compute {level=2}
$F(0) = \{0, 1\}$, $F(1) = \{0\}$, $G(0) = G(1) = \{0, 1\}$ ve $G(u)$ birim fonksiyon olmak üzere $F, G \colon \mathsf{2} \to \mathsf{Set}$ olsun. @eq:kan-end-nat içindeki ucu $\prod_c \operatorname{Hom}(F(c), G(c))$'nin bir alt kümesi olarak hesaplayın. Çarpımda kaç aile, uçta kaç aile vardır?
:::

::: exercise exr:kan-adjoint-pointwise {level=3}
$\mathcal{C}$ küçük, $\mathcal{D}$ yerel olarak küçük ve $\mathcal{E}$ kotam olsun. @thm:kan-pointwise teoremini kullanarak bir $\operatorname{Lan}_K \colon [\mathcal{C}, \mathcal{E}] \to [\mathcal{D}, \mathcal{E}]$ funktörü kurun. Bunun $K^\ast$'ın sol eşleniği olduğunu gösterin ve böylece @thm:kan-adjoint teoreminin bu durumunu doğrudan ispatlayın.
:::

::: exercise exr:kan-ran-pointwise {level=3}
$\operatorname{Ran}_K F$ için noktasal formülü, $(d \downarrow K)$ üzerindeki $\rho^d$ konisi ve kobirimle birlikte, ayrıntılı olarak ifade edin. @thm:kan-pointwise ispatının dualini adım adım alarak bunu ispatlayın ve her bileşkeyi kontrol edin.
:::

::: exercise exr:kan-density-covariant {level=3}
$\mathcal{C}$ küçük, $F \colon \mathcal{C} \to \mathsf{Set}$ de bir funktör olsun. $F$'nin, kokonisi kovaryant Yoneda lemmasıyla (@cor:yon-covariant) verilmek üzere, $\operatorname{Hom}(c, -)$ funktörlerinin $\operatorname{el}(F)^{\mathrm{op}}$ üzerinden bir kolimiti olduğunu gösterin.
:::

::: exercise exr:kan-yoneda-unique {level=3}
$\mathcal{C}$ küçük, $\mathcal{E}$ yerel olarak küçük ve kotam olsun. @thm:kan-yoneda-extension teoreminin 2. maddesini, @eq:kan-realization kolimitinden $e$'ye giden kokonilerin betimlemesiyle ispatlayın. Sonra $F \mapsto \operatorname{Lan}_{\mathsf{y}} F$ ve $L \mapsto L \circ \mathsf{y}$'nin, $[\mathcal{C}, \mathcal{E}]$ ile kolimitleri koruyan $[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}] \to \mathcal{E}$ funktörlerinin kategorisi arasında bir denklik verdiğini gösterin.
:::

::: exercise exr:kan-prove-adjoints {level=3}
@thm:kan-adjoints teoreminin ispatını tamamlayın. $\beta_Y = S(\varepsilon_Y) \circ \alpha_{G(Y)}$'nin $Y$'de doğal olduğunu, $\beta F \circ A \eta = \alpha$ olduğunu ve $\beta' F \circ A \eta = \alpha$ olan her $\beta'$'nün $\beta$'ya eşit olduğunu gösterin.
:::

::: exercise exr:kan-realization {level=4 source=kan1958}
Kan'ın makalesi, bugün onun adını taşıyan genişlemeleri ortaya koydu. @thm:kan-yoneda-extension teoremini kullanarak, simpleksel bir kümenin gerçeklemesini, elemanlar kategorisi üzerinden standart simplekslerin bir kolimiti olarak betimleyin. $\mathsf{y}([n])$ simpleksel kümesinin gerçeklemesinin standart $n$-simpleks olduğunu ve gerçeklemenin tekil kompleksin sol eşleniği olduğunu gösterin.
:::

::: exercise exr:kan-nerve {level=4 source=riehl2016}
$F$, $[n]$'yi bir kategori olarak $\{0 < 1 < \dots < n\}$ zincirine göndersin. @thm:kan-yoneda-extension teoremindeki $R$ funktörünün sinir olduğunu ve tam sadık olduğunu gösterin. Ana hatlarıyla, simpleksel bir kümenin $\operatorname{Lan}_{\mathsf{y}} F$'sini betimleyin: her $2$-simpleks için bir bağıntıyla, $1$-simplekslerinin ürettiği kategori.
:::

::: exercise exr:kan-compute {level=2 compute=true}
`kan` paketiyle, $\mathcal{C}$, $u, v \colon 0 \to 1$ paralel çifti ve $\mathcal{D}$, @sec:kan-compute kısmındaki eklenmiş $2$ koni noktalı kategori olsun. Rastgele $F(u), F(v) \colon F(0) \to F(1)$ fonksiyonları için $\operatorname{Lan}_K F$ ve $\operatorname{Ran}_K F$'yi hesaplayın. Lan'ın $2$'deki değerinin `finlim.Coequalizer` ile uyuştuğunu kontrol edin ve Ran'ın $2$'de neden tek bir elemanı olduğunu açıklayın.
:::

::: exercise exr:kan-lean {level=2 lean=true}
Mathlib'de `L.lan`, bir funktör olarak `L` boyunca sol Kan genişlemesidir ve `(Functor.whiskeringLeft C D H).obj L`, $L^\ast$ kısıtlamasıdır. @thm:kan-adjoint teoremindeki eşleniklik `Functor.lanAdjunction`'dır. Bunun şu biçimde var olduğunu ispatlayın.

```lean
import Mathlib.CategoryTheory.Functor.KanExtension.Adjunction
open CategoryTheory

example {C D H : Type*} [Category C] [Category D] [Category H] (L : C ⥤ D)
    [∀ F : C ⥤ H, L.HasLeftKanExtension F] :
    Nonempty (L.lan ⊣ (Functor.whiskeringLeft C D H).obj L) := by
  sorry
```
:::

::: lean exr:kan-lean
:::

## Konuşalım

- “Genişleme” sözcüğü, $\operatorname{Lan}_K F$'nin $K$ boyunca $F$ ile uyuştuğunu düşündürür. Bunun ne zaman doğru olduğunu tartışın ve $\eta$'nın bir izomorfizma olmadığı küçük bir örnek bulun.
- Başka bir ciltten, bir küme üzerindeki serbest grup gibi bir kavram seçin ve onu bir Kan genişlemesi olarak yazmaya çalışın.
- Küçük proje: `kan` paketiyle $S_4$'ün alt grupları için indüklenmiş ve koindüklenmiş $G$-kümelerini hesaplayın ve eleman sayılarını @prop:kan-counts ile karşılaştırın.
