---
title: Alıştırmalar
source: content/F6-category-theory/04-yoneda/exercises.md
source_hash: "44cf6469"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:yon-abelian {level=1}
$\mathsf{Ab} \to \mathsf{Set}$ unutkan funktörünün, evrensel eleman $1 \in \mathbb{Z}$ ile $\mathbb{Z}$ tarafından temsil edildiğini gösterin. $(\mathbb{Z}, -1)$ da bir evrensel eleman mıdır?
:::

::: exercise exr:yon-products-of-sets {level=1}
$\mathsf{Set}$ kategorisinin birim funktörünün bir elemanlı bir küme tarafından, $X \mapsto X \times X$, $f \mapsto f \times f$ funktörünün ise iki elemanlı bir küme tarafından temsil edildiğini gösterin. Her biri için bir evrensel eleman verin.
:::

::: exercise exr:yon-empty-presheaf {level=1}
$E$, her $X$ kümesi için $E(X) = \varnothing$ olan, $\mathsf{Set}$ üzerindeki ön demet olsun. $E$ temsil edilebilir mi? Peki her $X$ için $F(X) = \{0\}$ olan, $\mathsf{Set}$ üzerindeki ön demet?
:::

::: exercise exr:yon-down-set-representable {level=1}
$P$ bir kısmi sıralı küme olsun ve $D$, $P$'nin bir aşağı kümesi olsun. $D$'yi, $x \in D$ için $D(x) = \{\ast\}$ ve aksi hâlde $D(x) = \varnothing$ olan bir ön demet olarak alın. Ancak ve ancak $D$'nin bir en büyük elemanı var ise $D$'nin temsil edilebilir olduğunu ve bu durumda $D$'nin o $x$ elemanı için $\mathord{\downarrow} x$ olduğunu gösterin.
:::

::: exercise exr:yon-power-units {level=2}
$U \colon \mathsf{CRing} \to \mathsf{Set}$, bir halkayı tersinir elemanlar grubuna götürsün. @prop:yon-ring-units önermesini ve Yoneda lemmasını kullanarak $U \Rightarrow U$ biçimindeki bütün doğal dönüşümleri bulun. Bunlardan hangileri her halkada bir grup homomorfizmasıdır?
:::

::: exercise exr:yon-idempotents {level=2}
Bir halkanın $e$ elemanı, $e^2 = e$ olduğunda idempotent elemandır (A4, @def:rng-idempotent). $R$'yi idempotent elemanlarının kümesine götüren $\mathsf{CRing} \to \mathsf{Set}$ funktörünün $\mathbb{Z}[x]/(x^2 - x)$ tarafından temsil edildiğini gösterin. Bu halkanın $\mathbb{Z} \times \mathbb{Z}$ ile izomorf olduğunu gösterin.
:::

::: exercise exr:yon-equivalence-relations {level=2}
Bir $X$ kümesi için $Q(X)$, $X$ üzerindeki denklik bağıntılarının kümesi olsun. Bir $f \colon Y \to X$ fonksiyonu ve $X$ üzerindeki $\sim$ için $Q(f)(\sim)$, $f(y) \sim f(y')$ olduğunda $y \approx y'$ olan, $Y$ üzerindeki bağıntı olsun.

1. $Q$'nun $\mathsf{Set}$ üzerinde bir ön demet olduğunu gösterin.
2. $Q$'nun temsil edilebilir olmadığını gösterin. ($Q(\{0\})$ ve $Q(\{0, 1\})$'i hom-kümeleriyle karşılaştırın.)
:::

::: exercise exr:yon-down-set-meets {level=2}
$P$ bir kısmi sıralı küme olsun ve $x$'i $\mathord{\downarrow} x$'e götürün.

1. $x$ ve $y$'nin bir en büyük alt sınırı $x \wedge y$ varsa $\mathord{\downarrow} (x \wedge y) = \mathord{\downarrow} x \cap \mathord{\downarrow} y$ olduğunu gösterin.
2. $12$'nin bölenlerinde $\mathord{\downarrow} 4 \cup \mathord{\downarrow} 6$ ile $\mathord{\downarrow} 12$'yi karşılaştırın. Demek ki bu fonksiyon en küçük üst sınırları birleşimlere götürmez.
:::

::: exercise exr:yon-closed-sets {level=2}
$C$, bir uzayı kapalı kümelerinin kümesine, sürekli bir $f$ dönüşümünü ise $Z \mapsto f^{-1}(Z)$ fonksiyonuna götüren, $\mathsf{Top}$ üzerindeki ön demet olsun. $C$'nin Sierpiński uzayı $S$ tarafından temsil edildiğini gösterin ve bir evrensel eleman verin. $C$'nin açık kümelerin ön demetiyle izomorf olduğunu gösterin ve bir doğal izomorfizma bulun.
:::

::: exercise exr:yon-covariant-power-set {level=2}
$\mathcal{P}_\ast \colon \mathsf{Set} \to \mathsf{Set}$, $X$'i alt kümelerinin kümesine, $f$'yi $S \mapsto f(S)$ fonksiyonuna götürsün. $\mathcal{P}_\ast$'nin bir funktör olduğunu ve temsil edilebilir olmadığını gösterin. (Önce $\mathcal{P}_\ast(\varnothing)$ kümesine bakın.)
:::

::: exercise exr:yon-covariant-direct {level=3}
Yoneda lemmasının kovaryant biçimini (@cor:yon-covariant) karşıt kategori kullanmadan doğrudan ispatlayın. Bir $G \colon \mathcal{C} \to \mathsf{Set}$ funktörü ve bir $X$ nesnesi için $\alpha \mapsto \alpha_X(1_X)$ fonksiyonunun, $\operatorname{Hom}(X, -) \Rightarrow G$ doğal dönüşümlerinden $G(X)$'e birebir örten bir fonksiyon olduğunu gösterin ve tersini verin.
:::

::: exercise exr:yon-truth-values {level=3}
$P$ bir kısmi sıralı küme olsun.

1. Her $F(x)$ kümesinde en çok bir eleman bulunan, $P$ üzerindeki bir ön demetin, doğal izomorfizma farkıyla bir aşağı küme olduğunu gösterin.
2. Böyle iki ön demet arasında en çok bir doğal dönüşüm olduğunu ve ancak ve ancak birincinin aşağı kümesi ikincinin aşağı kümesinin içinde ise bir tane olduğunu gösterin.
3. @thm:yon-embedding teoreminden @prop:yon-down-sets önermesini çıkarın.
:::

::: exercise exr:yon-frac-direct {level=3}
$R$ bir tamlık bölgesi olsun. Bir $K$ cismi ve birebir bir $\iota \colon R \to K$ homomorfizması, A4, @thm:idom-universal teoremindeki özelliğe sahip olsun: bir cisme giden birebir her $\varphi \colon R \to L$ homomorfizması, tek bir $\Phi \colon K \to L$ için $\Phi \circ \iota$ biçimindedir. Yoneda lemması olmadan, $\iota(a)$'yı $a/1$'e götüren tek bir izomorfizma ile $K \cong \operatorname{Frac} R$ olduğunu gösterin. İspatınızı @thm:yon-unique teoreminin ispatıyla karşılaştırın.
:::

::: exercise exr:yon-abelian-elements {level=3}
$U \colon \mathsf{Ab} \to \mathsf{Set}$ unutkan funktör olsun.

1. $\operatorname{el}(U)$ kategorisini betimleyin: nesnelerini, morfizmalarını ve bileşkesini.
2. $\operatorname{el}(U)$'nun bütün başlangıç nesnelerini ve aralarındaki izomorfizmaları bulun.
3. $\operatorname{el}(U)$'nun bütün son nesnelerini bulun.
:::

::: exercise exr:yon-ext {level=4 source=yoneda1954}
$p$ bir asal olsun. $\mathbb{Z}/p$'nin $\mathbb{Z}/p$ ile genişlemesi, birebir bir $i \colon \mathbb{Z}/p \to E$ homomorfizması ve $\operatorname{im} i = \ker q$ olacak biçimde örten bir $q \colon E \to \mathbb{Z}/p$ homomorfizması olan bir $E$ değişmeli grubudur. $E \to E'$ biçiminde $i$ ve $q$'yu koruyan bir izomorfizma varsa iki genişleme denktir.

1. $E$'nin $p^2$ elemanı olduğunu, dolayısıyla $\mathbb{Z}/p^2$ ya da $\mathbb{Z}/p \times \mathbb{Z}/p$ olduğunu gösterin.
2. Tam olarak $p$ genişleme sınıfı olduğunu gösterin: biri $E = \mathbb{Z}/p \times \mathbb{Z}/p$ için, $p - 1$ tanesi $E = \mathbb{Z}/p^2$ için.

Yoneda bu sınıfları, parçalanan genişlemeyi sıfır alarak bir grup yaptı. Bu, projektif modül kullanmadan $\operatorname{Ext}^1(\mathbb{Z}/p, \mathbb{Z}/p) \cong \mathbb{Z}/p$ grubunun bir betimlemesidir.
:::

::: exercise exr:yon-enriched {level=4 source=kelly1982}
$A$, bir $K$ cismi üzerinde bir cebir olsun ve $\mathsf{B}A$, tek nesnesi $\ast$ olan ve morfizmaları $A$'nın elemanları olan kategori olsun. $\mathsf{B}A$ üzerindeki $K$-doğrusal ön demet, $F(\ast)$ bir vektör uzayı, her $F(a)$ doğrusal bir dönüşüm ve $a \mapsto F(a)$ doğrusal olan bir $F$ ön demetidir.

1. $\mathsf{B}A$ üzerindeki bir $K$-doğrusal ön demetin bir sağ $A$-modülü $M$ olduğunu ve $\operatorname{Hom}(-, \ast)$'ın $A$'nın kendi üzerinde sağdan çarpmayla etkisi olduğunu gösterin.
2. $A \to M$ modül homomorfizmalarının bir vektör uzayı oluşturduğunu ve $\varphi \mapsto \varphi(1)$'in $M$ üzerine doğrusal bir izomorfizma olduğunu gösterin. Bu, $K$-doğrusal kategoriler için Yoneda lemmasıdır.
3. $A \to A$ biçimindeki sağ $A$-modül homomorfizmalarının $A$ ile izomorf bir cebir oluşturduğunu çıkarın.
:::

::: exercise exr:yon-graph-compute {level=2 compute=true}
$F$, köşeleri $0$ ve $1$ olan ve üç ayrıtı $0 \to 1$, $1 \to 0$ ve $1 \to 1$ olan çizge olsun. Bunu paralel çift üzerinde bir ön demet olarak alın. Bu, `TestGraph` testinin ön demetidir.

1. Yoneda lemmasına göre $\operatorname{Hom}(-, 0) \Rightarrow F$ ve $\operatorname{Hom}(-, 1) \Rightarrow F$ biçiminde kaç doğal dönüşüm vardır? `Nats` fonksiyonunu çalıştırın ve karşılaştırın.
2. $F \Rightarrow F$ biçimindeki bütün doğal dönüşümleri, yani çizgenin kendisine giden dönüşümlerini elle bulun. `Nats(F, F)` fonksiyonunun $2$ bulduğunu kontrol edin.
3. $\operatorname{el}(F)$ kategorisinin nesnelerini ve morfizmalarını elle sayın ve `Elements` ile karşılaştırın. `Terminal` fonksiyonu bir son nesne bulacak biçimde $F$'yi değiştirin.
:::

::: exercise exr:yon-lean-iso {level=2 lean=true}
Mathlib'de Yoneda gömmesi `yoneda : C ⥤ Cᵒᵖ ⥤ Type v` ile verilir ve `Yoneda.fullyFaithful`, onun tam sadık olduğunu söyler. `F`'nin tam sadık olduğunu söyleyen bir `hF : F.FullyFaithful` ispatının `hF.preimageIso` öğesi vardır. Bu öğe, bir `F.obj X ≅ F.obj Y` izomorfizmasını bir `X ≅ Y` izomorfizmasına çevirir. @cor:yon-iso sonucunu ispatlayın:

```lean
import Mathlib.CategoryTheory.Yoneda
open CategoryTheory

example {C : Type*} [Category C] (X Y : C) (e : yoneda.obj X ≅ yoneda.obj Y) : X ≅ Y :=
  sorry
```

@thm:yon-lemma teoremindeki birebir örten fonksiyon `yonedaEquiv` olarak verilir ve bir `F` ön demetinin `X` ile temsili, `F.RepresentableBy X` yapısıdır.
:::

::: lean exr:yon-lean-iso
:::

## Konuşalım

- Grupları bilen bir arkadaşınıza, “bir grup kendi üzerindeki etkisiyle bilinir” ile “bir nesne, kendisine giden morfizmalarla bilinir” ifadelerinin neden aynı önerme olduğunu açıklayın.
- Önceki ciltler serbest grubun, polinom halkasının ve tensör çarpımının izomorfizma farkıyla tek olduğunu, her birini kendi yoluyla ispatladı. @thm:yon-unique teoreminin bu ispatlara ne kattığını ve neyi ispatlamadığını tartışın: nesnelerin var olduğunu göstermez.
- Yoneda lemması bir nesneyi, çok daha büyük bir şey olan bir funktörle değiştirir. Bu neden bir kayıp değil de bir kazançtır? Örnek olarak $12$'nin bölenlerinin kısmi sıralı kümesini ve aşağı kümelerini kullanın.
- “Bir evrensel özellik bir son nesnedir” savını tartışın. @ex:yon-universal örneklerinden hangileri son nesne, hangileri başlangıç nesnesidir ve hangi kategorilerde?
- Küçük bir proje: `yoneda` paketiyle, paralel çift üzerinde en çok iki köşeli ve iki ayrıtlı bütün ön demetleri izomorfizma farkıyla bulun ve hangilerinin temsil edilebilir olduğunu listeleyin.
