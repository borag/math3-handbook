---
title: "Alıştırmalar"
source: content/F6-category-theory/12-sheaves/exercises.md
source_hash: "1c7c2b87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:shv-continuous-presheaf {level=1}
Sürekli fonksiyonların, kısıtlama dönüşümleri halka homomorfizmaları olmak üzere, $\mathbb{R}$ üzerinde bir $C$ halka ön demeti oluşturduğunu gösterin. $C(\mathbb{R}) \to C((0, 1))$ kısıtlamasının ne birebir ne de örten olduğunu gösterin.
:::

::: exercise exr:shv-two-components {level=1}
$X = (0, 1) \cup (2, 3)$ olsun ve $P$, $X$ üzerinde değeri $\{0, 1\}$ olan sabit ön demet olsun. $X$'in iki aralığıyla örtüsü için uyumlu aileleri ve $P(X)$'in elemanlarını sayın. $P^{\#}(X)$'in kaç elemanı vardır?
:::

::: exercise exr:shv-constant-stalks {level=1}
$\underline{A}$ sabit demetinin her sapının $A$ olduğunu ve iki yerel sabit fonksiyonun $x$'teki filizlerinin, ancak ve ancak $x$'te aynı değeri alıyorlarsa aynı olduğunu gösterin.
:::

::: exercise exr:shv-section-restriction {level=1}
$E \subseteq X$ bir alt uzay, $p \colon E \to X$ de içermesi olsun. $\Gamma(U, p)$'nin $U \subseteq E$ olduğunda bir nokta, öbür durumlarda boş olduğunu gösterin ve kısıtlama dönüşümlerini verin. $x$'teki sapın, $x$, $E$'nin bir iç noktası olduğunda bir nokta, öbür durumlarda boş olduğunu gösterin.
:::

::: exercise exr:shv-indiscrete {level=2}
$X$'in topolojisinin açık kümeleri yalnızca $\varnothing$ ve $X$ olsun. $F \mapsto F(X)$'in $\mathsf{Sh}(X)$'ten $\mathsf{Set}$'e bir denklik olduğunu gösterin ve bir demetin saplarını hesaplayın.
:::

::: exercise exr:shv-sierpinski-morphisms {level=2}
@prop:shv-sierpinski önermesini ispatlayın. Sierpiński uzayı üzerindeki demetlerin bir morfizmasının değişmeli bir kare olduğunu gösterin ve $S$ üzerinde, kümeleri $1$ ya da $2$ elemanlı olan $8$ demeti elle sayın.
:::

::: exercise exr:shv-locally-bounded {level=2}
$B'(U)$, sürekli olsun ya da olmasın, bütün sınırlı $U \to \mathbb{R}$ fonksiyonlarının kümesi olsun. Yerel sınırlı fonksiyonların, yani her noktayı içeren bir açık küme üzerinde sınırlı olan fonksiyonların bir demet oluşturduğunu ve bu demetin $B'$'nin demetleştirmesi olduğunu gösterin. $(0, 1)$ üzerinde, $B'((0, 1))$ içinde olmayan bir kesit verin.
:::

::: exercise exr:shv-skyscraper-image {level=2}
$i \colon \{x\} \to X$ bir noktanın içermesi olsun. $i_\ast A \cong x_\ast A$ olduğunu gösterin. Span uzayı üzerinde açık alt kümelerin $O$ ön demeti ve $|A| = 2$ için, $O \to a_\ast A$ morfizmalarını @thm:shv-image-adjunction ile sayın.
:::

::: exercise exr:shv-germ-units {level=2}
$\mathbb{R}$ üzerindeki sürekli fonksiyonlar demetinin $C_x$ sapı bir halkadır. $f$'nin filizinin, ancak ve ancak $f(x) \ne 0$ ise tersinir bir eleman olduğunu gösterin. $f(x) = 0$ olan filizlerin $C_x$'in tek maksimal idealini oluşturduğu sonucunu çıkarın.
:::

::: exercise exr:shv-equalizer-ab {level=3}
$F$ bir değişmeli grup ön demeti olsun. $F$'nin, ancak ve ancak her $U$ açık kümesinin her örtüsü için, dönüşümleri @eq:shv-equalizer içindeki $e$ ve $p - q$ olan $0 \to F(U) \to \prod F(U_i) \to \prod F(U_i \cap U_j)$ dizisi tam ise bir demet olduğunu gösterin.
:::

::: exercise exr:shv-separated {level=3}
Bir $F$ ön demetinin @def:shv-sheaf tanımındaki yerellik koşulunu, ancak ve ancak her $\eta_U \colon F(U) \to F^{\#}(U)$ fonksiyonu birebir ise sağladığını gösterin.
:::

::: exercise exr:shv-double-cover {level=3}
$p \colon S^1 \to S^1$, $\mathbb{C}$'deki birim çemberin $z \mapsto z^2$ dönüşümü olsun. $p$'nin bir yerel homeomorfizma olduğunu ve kesitlerinin demetinin her $A \ne S^1$ açık yayı üzerinde $2$ elemanı olduğunu, $S^1$ üzerinde ise hiç elemanı olmadığını gösterin. Bu demetin yerel sabit olduğu ve sabit olmadığı sonucunu çıkarın.
:::

::: exercise exr:shv-polynomial {level=3}
$\mathrm{Pol}(U)$, bir $U \subseteq \mathbb{R}$ açık kümesi üzerinde polinomların kısıtlamaları olan fonksiyonların kümesi olsun. $\mathrm{Pol}$'ün yerelliği sağlayan bir ön demet olduğunu ve demetleştirmesinin, her noktanın yakınında polinom olan fonksiyonların demeti olduğunu gösterin. İkisinin her açık aralık üzerinde aynı olduğunu ve $(0, 1) \cup (2, 3)$ üzerinde farklı olduğunu gösterin.
:::

::: exercise exr:shv-images-compose {level=3}
$f \colon X \to Y$ ve $g \colon Y \to Z$ sürekli olsun. $(g \circ f)_\ast = g_\ast \circ f_\ast$ ve $(g \circ f)^{-1} \cong f^{-1} \circ g^{-1}$ olduğunu ispatlayın. Bir $U$ açık kümesinin $j$ içermesi için $j^{-1} j_\ast F \cong F$ olduğunu gösterin.
:::

::: exercise exr:shv-leray {level=4 source=leray1946}
Leray'in ilk demetleri bir uzayın kapalı kümelerine modüller karşılık getiriyordu. Bir $K \subseteq \mathbb{R}$ kapalı kümesi için, $K$ üzerindeki her sürekli fonksiyonun, sınırlı boşluklarda doğrusal interpolasyonla $\mathbb{R}$'ye genişlediğini gösterin. $\operatorname{colim}_{U \supseteq K} C(U)$'dan $C(K)$'ye giden fonksiyonun örten olduğunu ve $K = \{0\}$ için birebir olmadığını gösterin.
:::

::: exercise exr:shv-godement {level=4 source=godement1958}
Godement'ın kitabı, @prop:shv-exponential önermesinde yapıştırmanın başarısızlığını ölçen demet kohomolojisini kurar. $Q$, oradaki $\exp$'nin ön demet koçekirdeği olsun. Her $D \subseteq \mathbb{C} \setminus \{0\}$ açık diski için $Q(D) = 0$ olduğunu gösterin. $g \in C(X, \mathbb{C}^\times)$ için $t \mapsto g(e^{it})$ dönüşümünü $\exp$ boyunca $[0, 2 \pi]$ üzerinde sürekli bir $L$'ye yükseltin ve $g \mapsto (L(2 \pi) - L(0)) / (2 \pi i)$'nin bir $Q(X) \cong \mathbb{Z}$ izomorfizması verdiğini gösterin.
:::

::: exercise exr:shv-compute {level=2 compute=true}
`sheaf` paketiyle, span uzayı üzerinde kümeleri $1$ ya da $2$ elemanlı olan ön demetleri listeleyin ve $904$ ön demetin $26$'sının demet olduğunu kontrol edin. $26$ sayısını @ex:shv-span ile açıklayın. Aynısını $36$ ön demeti ve $8$ demeti olan Sierpiński uzayı için ve $3$ nokta üzerinde kendi seçtiğiniz bir topoloji için tekrarlayın.
:::

::: exercise exr:shv-lean {level=2 lean=true}
Mathlib'de bir `X` uzayı üzerindeki bir tip demeti `TopCat.Sheaf (Type) X`'tir ve `Opens.leSupr U i`, `U i`'nin birleşime içermesidir. @def:shv-sheaf tanımındaki yerellik koşulunu `TopCat.Sheaf.eq_of_locally_eq` ile ispatlayın.

```lean
import Mathlib.Topology.Sheaves.SheafCondition.UniqueGluing
open CategoryTheory TopologicalSpace Opposite

example {X : TopCat.{0}} (F : TopCat.Sheaf (Type 0) X) {ι : Type} (U : ι → Opens X)
    (s t : F.1.obj (op (iSup U)))
    (h : ∀ i, F.1.map (Opens.leSupr U i).op s = F.1.map (Opens.leSupr U i).op t) :
    s = t := by
  sorry
```
:::

::: lean exr:shv-lean
:::

## Konuşalım

- Süreklilik, türevlenebilirlik ve yerel sabitlik yereldir, sınırlılık değildir. Fonksiyonlar üzerinde başka bir koşul bulun ve bir demet verip vermediğine karar verin.
- Bir demet bir funktördür, $X$ üzerinde bir uzaydır ve kesitlerle yapıştırılmış bir sap ailesidir. Bölümün her ispatını bu üç bakıştan hangisi en kolay hâle getirdi?
- Küçük bir proje: `sheaf` paketiyle, $3$ nokta üzerindeki $29$ topoloji üzerinde rastgele ön demetlerin demetleştirmelerini hesaplayın ve her $\eta \colon P \to P^{\#}$ biriminin saplar üzerinde birebir örten olduğunu kontrol edin.
