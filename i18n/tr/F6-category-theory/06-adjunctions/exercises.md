---
title: Alıştırmalar
source: content/F6-category-theory/06-adjunctions/exercises.md
source_hash: "7649b019"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:adj-free-abelian-counit {level=1}
$F \colon \mathsf{Set} \to \mathsf{Ab}$ funktörü $S$ kümesini $\mathbb{Z}^{(S)}$ grubuna göndersin; $F$, unutkan funktör $U$'nun sol eşleniğidir. $S = \{a, b\}$ için birimi açıklayın. $A = \mathbb{Z}/3$ için $\varepsilon_A \colon \mathbb{Z}^{(U(A))} \to A$ kobirimini açıklayın, $2 e_1 + e_2$ üzerinde hesaplayın ve onun örten olduğunu ama birebir olmadığını gösterin.
:::

::: exercise exr:adj-coproduct-count {level=1}
$X$, $Y$ ve $Z$ sırasıyla $2$, $1$ ve $3$ elemanlı kümeler olsun. $X \sqcup Y \to Z$ fonksiyonlarını ve $X \to Z$ ile $Y \to Z$ fonksiyon çiftlerini sayın. $Z \to X \times Y$ fonksiyonlarını ve $Z \to X$ ile $Z \to Y$ fonksiyon çiftlerini sayın. İki eşitliği @sec:adj-gallery içindeki hangi eşlenikliklerle açıklarsınız?
:::

::: exercise exr:adj-floor {level=1}
$\mathbb{Z}$ ile $\mathbb{R}$ arasındaki $i \dashv \lfloor - \rfloor$ Galois bağlantısını kullanarak $n \in \mathbb{Z}$ için $\lfloor r + n \rfloor = \lfloor r \rfloor + n$ olduğunu ve her $m \ge 1$ tam sayısı için $\lfloor \lfloor r \rfloor / m \rfloor = \lfloor r/m \rfloor$ olduğunu ispatlayın. İpucu: bir $k$ tam sayısının, ancak ve ancak sağ taraftan küçük ya da ona eşit ise sol taraftan küçük ya da ona eşit olduğunu gösterin.
:::

::: exercise exr:adj-dihedral {level=1}
$D_4$, mertebesi $8$ olan dihedral grup olsun; $r$ mertebesi $4$ olan dönme, $s$ bir yansıma olsun. $D_4^{\mathrm{ab}}$ grubunu hesaplayın ve @prop:adj-abelianization önermesini kullanarak $D_4$'ten çarpımsal $\mathbb{C}^{\times}$ grubuna giden homomorfizmaları sayın.
:::

::: exercise exr:adj-group-ring {level=2}
$G$ bir grup, $R$ bir halka olsun. Bir $h \colon \mathbb{Z}[G] \to R$ halka homomorfizmasının $g \mapsto h(e_g)$ ile $G$'den $R^{\times}$'e bir grup homomorfizmasına kısıtlandığını ve $G \to R^{\times}$ biçimindeki her grup homomorfizmasının tek bir $h$'den geldiğini gösterin. Bu birebir örten fonksiyonun doğal olduğunu, dolayısıyla $\mathbb{Z}[-] \dashv (-)^{\times}$ olduğunu gösterin. Birimi ve kobirimi açıklayın.
:::

::: exercise exr:adj-pi0 {level=2}
$X$ yerel yol bağlantılı bir uzay olsun ve $\pi_0(X)$ onun yol bileşenlerinin kümesi olsun.

1. $X$'in her yol bileşeninin açık olduğunu ve $X$'ten ayrık bir uzaya giden bir fonksiyonun ancak ve ancak her yol bileşeni üzerinde sabit ise sürekli olduğunu gösterin.
2. $X$'te ve $S$'de doğal olarak $\mathsf{Top}(X, D(S)) \cong \mathsf{Set}(\pi_0(X), S)$ olduğu sonucunu çıkarın; böylece yerel yol bağlantılı uzaylar üzerinde $\pi_0$, $D$'nin sol eşleniğidir.
3. Bunun $X = \mathbb{Q}$ için geçerli olmadığını gösterin: yol bileşenleri noktalardır ama sürekli olmayan $\mathbb{Q} \to \{0, 1\}$ fonksiyonları vardır.
:::

::: exercise exr:adj-fractions {level=2}
$\mathsf{Dom}_1$, birebir halka homomorfizmalarıyla tamlık bölgelerinin kategorisi olsun; $\mathsf{Field}$ ise cisimlerin kategorisi, yani $\mathsf{Dom}_1$'in bir tam alt kategorisi olsun. A4, @thm:idom-universal teoremini kullanarak [[field-of-fractions|kesirler cisminin]], $a \mapsto a/1$ birimiyle, içerme funktörünün sol eşleniği olduğunu gösterin. $\mathsf{Field}$, $\mathsf{Dom}_1$ içinde yansıtıcı mıdır? $\operatorname{Frac}$ funktörünün bir $\mathbb{Z} \to \mathbb{Z}[i]$ morfizmasına ne yaptığını açıklayın.
:::

::: exercise exr:adj-ring-forgetful {level=2}
$\mathsf{Ring} \to \mathsf{Set}$ unutkan funktörünün sağ eşleniği olmadığını ve $\mathsf{Ab} \to \mathsf{Set}$ unutkan funktörünün de sağ eşleniği olmadığını gösterin. $\mathsf{Ab} \to \mathsf{Grp}$ içermesinin çarpımları ve eşitleyicileri koruduğunu iki yolla gösterin: @thm:adj-preserves-limits ile ve doğrudan hesapla.
:::

::: exercise exr:adj-mono {level=2}
$G \colon \mathcal{D} \to \mathcal{C}$ için $F \dashv G$ olsun. @eq:adj-natural eşitliğinden doğrudan, $G$'nin monomorfizmaları monomorfizmalara gönderdiğini gösterin. $\mathsf{Grp}$'deki her monomorfizmanın birebir bir fonksiyon olduğu sonucunu çıkarın. Monomorfizmaları korumayan bir sol eşlenik örneği verin.
:::

::: exercise exr:adj-two-origins {level=2}
G1, @prop:spq-two-origins önermesindeki iki orijinli doğrunun Hausdorff yansımasını (@prop:adj-hausdorff) hesaplayın. Sonlu tümleyenler topolojisine sahip $\mathbb{R}$'nin Hausdorff yansımasını hesaplayın.
:::

::: exercise exr:adj-representable {level=3}
$G \colon \mathcal{D} \to \mathcal{C}$, yerel olarak küçük kategoriler arasında bir funktör olsun. $G$'nin, ancak ve ancak $\mathcal{C}$'nin her $X$ nesnesi için $\mathcal{C}(X, G(-)) \colon \mathcal{D} \to \mathsf{Set}$ funktörü temsil edilebilir ise bir sol eşleniği olduğunu gösterin. Bu funktörün bir evrensel elemanının (@def:yon-universal-element) $X$'ten $G$'ye bir evrensel ok olduğunu gösterin.
:::

::: exercise exr:adj-polarity {level=3}
$R \subseteq X \times Y$ bir bağıntı olsun. $A \subseteq X$ ve $B \subseteq Y$ için şunu tanımlayın:
$$ A' = \{ y : (a, y) \in R \text{ şu elemanların her biri için: } a \in A \} , \qquad B' = \{ x : (x, b) \in R \text{ şu elemanların her biri için: } b \in B \} . $$

1. Ancak ve ancak $B \subseteq A'$ ise $A \subseteq B'$ olduğunu gösterin; böylece bu iki fonksiyon $\mathcal{P}(X)$ ile $\mathcal{P}(Y)^{\mathrm{op}}$ arasında bir Galois bağlantısı oluşturur.
2. $A = A''$ olan kapalı kümelerin bir tam kafes oluşturduğunu ve bu kafesin, $B = B''$ olan kapalı kümelerin kafesine ters izomorf olduğunu gösterin.
3. $X = Y = \{1, 2, 3, 4, 6, 12\}$ alın ve $x$, $y$'yi böldüğünde $(x, y) \in R$ olsun. $A = \{2, 3\}$ ve $A = \{4\}$ için $A'$ ile $A''$ kümelerini hesaplayın ve bütün kapalı kümeleri belirleyin.
:::

::: exercise exr:adj-faithful {level=3}
$F \dashv G$ olsun ve kobirim $\varepsilon$ olsun. $G$'nin, ancak ve ancak her $\varepsilon_Y$ bir epimorfizma ise sadık olduğunu gösterin. $F$ ve birim için dual önermeyi yazın. Bu önermeyi kümeler ile uzaylar arasındaki $D \dashv U$ eşlenikliği üzerinde kontrol edin.
:::

::: exercise exr:adj-reflective-limits {level=3}
$\mathcal{A}$, $\mathcal{C}$'nin bir yansıtıcı alt kategorisi olsun; yansıma funktörü $R$, içerme funktörü $I$ olsun.

1. $D$, $\mathcal{A}$ içinde bir diyagram olsun ve $I \circ D$'nin $\mathcal{C}$ içinde bir $(L, p)$ limiti olsun. $\eta_L$'nin bir izomorfizma olduğunu, dolayısıyla $L$'nin $\mathcal{A}$'nın bir nesnesine izomorf olduğunu ve $\mathcal{A}$'nın $D$'nin bir limitine sahip olduğunu gösterin.
2. $I \circ D$'nin $\mathcal{C}$ içinde bir $S$ kolimiti varsa $R(S)$'nin $D$'nin $\mathcal{A}$ içindeki bir kolimiti olduğunu gösterin.
3. $\mathsf{CHaus}$'un tam ve kotam olduğu sonucunu çıkarın. İki kompakt Hausdorff uzayının koçarpımını ve sayılabilir sonsuz sayıda tek noktalı uzayın koçarpımını açıklayın.
:::

::: exercise exr:adj-kan {level=4 source=kan1958}
Kan'ın makalesi, değişmeli grupların tensör çarpımını ve Hom'unu ana örnek olarak kullandı. $A$, $B$ ve $C$ değişmeli gruplar olsun ve $\operatorname{Hom}(B, C)$, $B \to C$ homomorfizmalarının grubu olsun.

1. $\operatorname{Hom}(A \otimes B, C) \cong \operatorname{Hom}(A, \operatorname{Hom}(B, C))$ olduğunu, $A$'da ve $C$'de doğal olarak gösterin; böylece $\mathsf{Ab}$ üzerinde $- \otimes B \dashv \operatorname{Hom}(B, -)$ olur.
2. $- \otimes B$'nin direkt toplamları ve koçekirdekleri koruduğunu, $\operatorname{Hom}(B, -)$'nin ise çarpımları ve çekirdekleri koruduğunu çıkarın.
3. Madde 2'yi ve $\mathbb{Z}$ üzerinde $m$ ile çarpmanın koçekirdeğini kullanarak $\mathbb{Z}/m \otimes \mathbb{Z}/n$ grubunu hesaplayın.
:::

::: exercise exr:adj-lawvere {level=4 source=lawvere1969}
Lawvere, mantığın niceleyicilerini eşlenikler olarak okudu. $p \colon X \times Y \to Y$ izdüşüm olsun ve $p^\ast \colon \mathcal{P}(Y) \to \mathcal{P}(X \times Y)$ ters görüntü olsun.

1. $\exists_p \dashv p^\ast \dashv \forall_p$ olduğunu gösterin; burada $\exists_p(A) = \{ y : (x, y) \in A \text{ şu elemanlardan en az biri için: } x \}$ ve $\forall_p(A) = \{ y : (x, y) \in A \text{ şu elemanların her biri için: } x \}$.
2. $\exists_p$'nin birleşimleri, $\forall_p$'nin ise kesişimleri koruduğunu çıkarın. $X = Y = \{0, 1\}$ ile $\forall_p$'nin bir birleşimi korumadığı bir örnek verin.
3. $g \colon Y' \to Y$ bir fonksiyon olsun ve $p' \colon X \times Y' \to Y'$ izdüşüm olsun. $g^\ast \circ \exists_p = \exists_{p'} \circ (1_X \times g)^\ast$ olduğunu gösterin. Mantıkta bu, yerine koymanın niceleyiciyle değişmeli olduğu anlamına gelir.
:::

::: exercise exr:adj-galois-compute {level=2 compute=true}
$f \colon \{0, 1, 2, 3\} \to \{0, 1, 2\}$, tablosu $(0, 0, 1, 2)$ olan fonksiyon olsun.

1. `TestImages` testinin yaptığı gibi, `subsets(4)` ve `subsets(3)` ile alt kümelerin kısmi sıralı kümelerini ve $f^\ast$ ters görüntüsünün bit maskeleri üzerindeki tablosunu oluşturun. $f_\ast(\{0, 3\})$ ve $\forall_f(\{0, 1, 2\})$ değerlerini elle bulun ve `LeftAdjoint` ile `RightAdjoint` sonuçlarıyla karşılaştırın.
2. $\{0, 1, 2, 3\}$ kümesinin kapalı alt kümelerini listelemek için `Closure` kullanın; $\{0, 1, 2\}$ kümesininkileri listelemek için, `TestFixedPoints` testindeki gibi iki fonksiyonun yerini değiştirerek `Closure` kullanın. İki listenin uzunluğunun aynı olduğunu kontrol edin.
3. $G$, $\{0, 1, 2\}$ kümesinin alt kümelerinden $\{0, 1, 2, 3\}$ kümesinin tamamına giden sabit fonksiyon olsun. `LeftAdjoint` fonksiyonunun bir alt eşlenik bulup bulmayacağını ve bulursa bunun ne olduğunu tahmin edin. Programla kontrol edin.
:::

::: exercise exr:adj-lean-triangle {level=2 lean=true}
Mathlib'de `adj : F ⊣ G` eşlenikliği, `unit` ve `counit` alanlarına sahip bir yapıdır ve `right_triangle_components` alanı ikinci üçgen özdeşliğini her nesnede ifade eder. Hom-kümeleri arasındaki birebir örten fonksiyon `adj.homEquiv X Y` ile verilir ve `Adjunction.homEquiv_unit`, @eq:adj-transpose eşitliğini ifade eder. İkinci üçgen özdeşliğini ispatlayın, sonra $\varepsilon_Y$ kobiriminin devriğinin $G(Y)$'nin birim morfizması olduğunu ispatlayın:

```lean
import Mathlib.CategoryTheory.Adjunction.Basic
open CategoryTheory

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (Y : D) :
    adj.unit.app (G.obj Y) ≫ G.map (adj.counit.app Y) = 𝟙 (G.obj Y) :=
  sorry

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (Y : D) :
    adj.homEquiv (G.obj Y) Y (adj.counit.app Y) = 𝟙 (G.obj Y) := by
  sorry
```

Mathlib'in bileşkeyi okların sırasıyla yazdığına dikkat edin: `f ≫ g`, $g \circ f$ demektir.
:::

::: lean exr:adj-lean-triangle
:::

## Konuşalım

- Serbest grup, serbest Abel grubu, serbest modül ve polinom halkası önceki ciltlerde dört ayrı inşaydı. @def:adj-adjunction tanımının dördü hakkında aynı anda ne söylediğini bir arkadaşınıza açıklayın ve doğallığın neden tanımın bir parçası olduğunu anlatın.
- Bir eşleniklik hom-kümeleriyle, bir birim ve kobirimle ya da evrensel oklarla verilebilir. @sec:adj-gallery içindeki örneklerde hangi tanımı kontrol etmek en kolaydır, ispatlarda hangisini kullanmak en kolaydır?
- Bir sağ eşlenik limitleri korur. Cebirdeki unutkan funktörlerin neden sol eşleniğe sahip olduğunu, cisimlerden kümelere giden unutkan funktörün ise neden sahip olmadığını tartışın.
- Galois bağlantıları topolojide, cebirde, sıralama teorisinde ve mantıkta görülür. Bildiğiniz bir konuda bir tane daha bulun ve kapalı elemanlarını tanımlayın.
- Küçük proje: `galois` paketiyle $0 < 1 < 2$ zinciri ile $\{0, 1\}$ kümesinin alt kümelerinin kısmi sıralı kümesi arasında Galois bağlantısı oluşturan bütün monoton fonksiyon çiftlerini bulun ve sayın.
