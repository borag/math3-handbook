---
title: Alıştırmalar
source: content/F6-category-theory/07-adjoint-functor-theorems/exercises.md
source_hash: "01461966"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:aft-grp-weakly-initial {level=1}
$U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktör ve $S = \{a\}$ olsun. $n \ge 1$ için $(\mathbb{Z}/n, 1)$ ikililerinin, $(\mathbb{Z}, 1)$ ile birlikte, $S$ noktasında bir çözüm kümesi oluşturduğunu gösterin. Bunlardan hangisi $(S \downarrow U)$ kategorisinin bir başlangıç nesnesidir?
:::

::: exercise exr:aft-subobjects-count {level=1}
$\mathsf{Grp}$ içinde $\mathbb{Z}/12$ nesnesinin alt nesnelerini sayın. Sonra $\mathsf{Top}$ içinde $2$ noktalı aşikâr topolojili uzayın alt nesnelerini sayın.
:::

::: exercise exr:aft-interval-coseparator {level=1}
$f, g \colon \{\ast\} \to S^1$, değerleri $1$ ve $i$ olan dönüşümler olsun. $h \circ f \ne h \circ g$ olacak şekilde sürekli bir $h \colon S^1 \to [0, 1]$ yazın. Sonra $\{0, 1\}$ ayrık uzayının $\mathsf{CHaus}$ içinde bir koayırıcı olmadığını gösterin.
:::

::: exercise exr:aft-complete-lattice {level=1}
$Q$, $\{0, 1\}$ kümesinin alt kümeleri olsun ve içerme ile sıralansın, $P = \{0 < 1\}$ olsun. $0 \in A$ iken $G(A) = 1$, aksi hâlde $0$ olsun. $A \ne \varnothing$ iken $G'(A) = 1$, aksi hâlde $0$ olsun. $G$ ve $G'$ fonksiyonlarından hangisinin bütün en büyük alt sınırları koruduğuna karar verin. Sol eşlenik varsa bulun. Yoksa @alg:aft-poset algoritmasının neden başarısız olduğunu açıklayın.
:::

::: exercise exr:aft-initial-limit {level=2}
$\mathcal{C}$ bir kategori olsun. Bir $I$ nesnesinin, ancak ve ancak $1_{\mathcal{C}}$ birim funktörünün bir limitinin tepe nesnesi ise başlangıç nesnesi olduğunu gösterin. Bir $(L, p)$ limitinden başlayan yön için, $p_X \colon L \to X$ morfizmaları üzerindeki koni koşulunu kullanarak önce $p_L = 1_L$ olduğunu gösterin.
:::

::: exercise exr:aft-free-ring {level=2}
Bir $T$ kümesi tarafından üretilen değişmeli bir halkanın en çok $\max(|T|, \aleph_0)$ elemanı olduğunu gösterin. @thm:aft-general sonucundan, $\mathsf{CRing} \to \mathsf{Set}$ unutkan funktörünün bir sol eşleniği olduğunu çıkarın ve bu eşleniğin adını söyleyin.
:::

::: exercise exr:aft-monoid-complete {level=2}
$M$, birden fazla elemanı olan bir monoid olsun ve tek nesneli bir kategori olarak düşünülsün. $M$'nin tam olmadığını gösterin. $M$ sonlu ise nesnenin iki kopyasının çarpımının var olmadığını doğrudan gösterin. $M$ sonsuz ise nesnenin $|M|$ kopyasının çarpımının var olmadığını gösterin.
:::

::: exercise exr:aft-ab-solution-set {level=2}
$U \colon \mathsf{Ab} \to \mathsf{Set}$ unutkan funktör ve $S = \{a\}$ olsun. @prop:aft-free-group ispatının açık biçimini $\mathsf{Ab}$ için izleyin: $\Sigma$, $H$ bir $\mathbb{N}$ alt kümesi üzerinde değişmeli bir grup olacak şekilde $(H, f)$ ikililerinin kümesi olsun, $P = \prod_{(H, f) \in \Sigma} H$ olsun ve $p(a) = (f(a))_{(H, f)}$ olsun. $\langle p(a) \rangle \cong \mathbb{Z}$ olduğunu gösterin.
:::

::: exercise exr:aft-chaus-epi {level=2}
$\mathsf{CHaus}$ içinde, $h \circ f = k \circ f$ eşitliği yalnızca $h = k$ iken sağlanan bir $f \colon K \to L$ morfizmasının örten olduğunu gösterin. $[0, 1]$ koayırıcısını ve Urysohn lemmasını kullanın.
:::

::: exercise exr:aft-commuting-pairs {level=2}
$H \colon \mathsf{Grp} \to \mathsf{Set}$, $G$ grubunu $ab = ba$ olan $(a, b)$ eleman ikililerinin kümesine götürsün. @thm:aft-representable ile $H$'nin temsil edilebilir olduğunu gösterin. Temsil eden grubu ve evrensel elemanı bulun.
:::

::: exercise exr:aft-weakly-terminal {level=3}
@thm:aft-initial teoreminin düalini yazın ve ispatlayın: zayıf son nesneler kümesi olan kotam bir kategorinin bir son nesnesi vardır. @thm:aft-general teoreminin sağ eşlenikler için düalini yazın. Bunu kullanarak $\mathsf{Top} \to \mathsf{Set}$ unutkan funktörünün bir sağ eşleniği olduğunu gösterin ve bu eşleniği belirleyin.
:::

::: exercise exr:aft-small-cocomplete {level=3}
Küçük ve kotam bir kategorinin bir ön sıralama olduğunu gösterin. Sonra küçük bir kategorinin ancak ve ancak kotam ise tam olduğunu ve bu durumda denklik farkıyla tam bir kafes olduğunu gösterin.
:::

::: exercise exr:aft-haus-reflective {level=3}
$\mathsf{Haus}$, $\mathsf{Top}$ kategorisinin Hausdorff uzaylarından oluşan tam alt kategorisi olsun. @thm:aft-general ile $\mathsf{Haus} \to \mathsf{Top}$ içerme funktörünün bir sol eşleniği olduğunu gösterin. İki orijinli doğrunun, yani $\mathbb{R} \times \{0, 1\}$ uzayının $x \ne 0$ için $(x, 0)$ ile $(x, 1)$ noktalarını özdeşleyen bölüm uzayının yansımasını bulun.
:::

::: exercise exr:aft-ab-coseparator {level=3}
$\mathbb{Q}/\mathbb{Z}$ grubunun $\mathsf{Ab}$ içinde bir koayırıcı olduğunu gösterin. $A$ içinde $a \ne 0$ için önce $a$ noktasında sıfır olmayan bir $\langle a \rangle \to \mathbb{Q}/\mathbb{Z}$ homomorfizması tanımlayın. Sonra $\mathbb{Q}/\mathbb{Z}$ grubunun her elemanının her $n \ge 1$ için $n$ ile bölünebildiğini kullanarak bunu Zorn lemması ile $A$'ya genişletin. @thm:aft-special teoreminden, $\mathsf{Ab} \to \mathsf{Set}$ unutkan funktörünün bir sol eşleniği olduğunu çıkarın.
:::

::: exercise exr:aft-cocomplete {level=4 source=freyd1964}
$\mathcal{A}$, koayırıcı kümesi olan, tam ve iyi kuvvetli bir kategori, $J$ de küçük bir kategori olsun. $\mathcal{A}^J$ funktör kategorisinin tam olduğunu ve $\Delta \colon \mathcal{A} \to \mathcal{A}^J$ köşegen funktörünün limitleri koruduğunu gösterin. @thm:aft-special teoreminden $\mathcal{A}$'nın kotam olduğunu çıkarın. Bunu $\mathsf{CHaus}$ için uygulayın ve noktalardan oluşan sonsuz bir ailenin koçarpımını açıklayın.
:::

::: exercise exr:aft-regular-open {level=4 source=hales1964}
$C = \{0, 1\}^{\mathbb{N}}$ Cantor uzayı olsun. Bir $V$ açık kümesi, kapanışının içine eşit olduğunda regülerdir. Regüler açık kümeler bir $\operatorname{RO}(C)$ tam Boole cebiri oluşturur; bu cebirde bir ailenin en küçük üst sınırı, o ailenin birleşiminin kapanışının içidir. $\operatorname{RO}(C)$'nin tam bir Boole cebiri olarak $\{x : x_n = 1\}$ kümelerinden oluşan sayılabilir küme tarafından üretildiğini gösterin. Tam olarak $2^{\aleph_0}$ elemanı olduğunu gösterin. Bunun, $\mathbb{N}$ üzerinde serbest bir tam Boole cebirinin var olmadığını neden henüz göstermediğini ve @thm:aft-gaifman-hales teoreminin neyi eklediğini açıklayın.
:::

::: exercise exr:aft-compute {level=2 compute=true}
$Q$, $12$ sayısının bölenleri, $P$ de $6$ sayısının bölenleri olsun. İkisi de bölünebilme ile sıralansın ve $G(y) = \gcd(y, 6)$ olsun.

1. `TestMeets` testinin yaptığı gibi, bölenleri artan sırayla yazarak iki kısmi sıralı kümeyi `galois.New` ile kurun. $G$'nin en büyük alt sınırları koruduğunu elle kontrol edin ve `PreservesMeets` ile karşılaştırın.
2. Sol eşleniği @alg:aft-poset algoritmasından elle hesaplayın ve `LeftAdjoint` ile `galois.LeftAdjoint` sonuçlarıyla karşılaştırın.
3. `SolutionSet(Sym(4), 1)` ve `SolutionSet(Sym(4), 2)` komutlarını çalıştırın. Her liste $S_4$'ün kaç alt grubunu içerir? İkinci listedeki $576$ fonksiyonun kaç tanesi $S_4$'ün tamamını üretir?
:::

::: exercise exr:aft-lean {level=2 lean=true}
Mathlib'de `SolutionSetCondition G`, `G : D ⥤ C` funktörü için @def:aft-solution-set tanımındaki çözüm kümesi koşulunu ifade eder. İndis kümesi, parametre olan bir `w` evreninde bulunur. Aşağıda `SolutionSetCondition.{v} G`, `w` evrenini morfizmaların `v` evreni olarak belirler. `isRightAdjoint_of_preservesLimits_of_solutionSetCondition` teoremi @thm:aft-general teoremidir ve `solutionSetCondition_of_isRightAdjoint` onun karşıtıdır. İki önermeyi ispatlayın:

```lean
import Mathlib.CategoryTheory.Adjunction.AdjointFunctorTheorems
open CategoryTheory Limits

universe v u u'

example {C : Type u} [Category.{v} C] {D : Type u'} [Category.{v} D]
    [HasLimits D] (G : D ⥤ C) [PreservesLimits G]
    (hG : SolutionSetCondition.{v} G) : G.IsRightAdjoint :=
  sorry

example {C : Type u} [Category.{v} C] {D : Type u'} [Category.{v} D]
    (G : D ⥤ C) [G.IsRightAdjoint] : SolutionSetCondition.{v} G :=
  sorry
```

Mathlib'in, $G$'nin bir sol eşleniği olduğu önermesini `G.IsRightAdjoint` diye yazdığına dikkat edin.
:::

::: lean exr:aft-lean
:::

## Konuşalım

- Serbest grup, indirgenmiş kelimelerden ya da @thm:aft-general ile kurulabilir. Her inşanın size, ötekinin söylemediği neyi söylediğini bir arkadaşınıza açıklayın.
- Ordinaller ve tam Boole cebirleri çözüm kümesi koşulunu farklı nedenlerle sağlamaz. İki nedeni kendi sözlerinizle anlatın.
- @thm:aft-freyd-preorder, tamlık ile küçüklüğün birbirine uymadığını söyler. Nesneleri öz sınıf oluşturan bir kategoride eşlenik funktör teoremlerinin neden bir nesneler kümesine ihtiyaç duyduğunu tartışın.
- Genel teorem üretilen nesnelerin büyüklüğünü sınırlar, özel teorem ise alt nesneleri sınırlar ve bir koayırıcı küme ister. Gruplar, vektör uzayları ve kompakt Hausdorff uzayları için hangi teoremi uygulamak daha kolaydır?
- Küçük bir proje: `aft` paketiyle, mertebesi $8$ olan dihedral grubun iki elemanın ürettiği alt gruplarını listeleyin ve her birini üreten $\{a, b\} \to D_4$ fonksiyonlarını sayın.
