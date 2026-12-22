---
title: "Alıştırmalar"
source: content/F6-category-theory/10-monoidal-closed/exercises.md
source_hash: "21142aec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mcc-set-sum {level=1}
$A + B = (\{0\} \times A) \cup (\{1\} \times B)$ olmak üzere $(\mathsf{Set}, +, \varnothing)$'nin monoidal bir kategori olduğunu gösterin. Birleştiriciyi ve birimleyicileri elemanlar üzerinde yazın ve üçgeni $(A + \varnothing) + B$'nin elemanları üzerinde kontrol edin.
:::

::: exercise exr:mcc-set-monoid {level=1}
$M = \{0, 1, 2\}$ üzerinde $\mu(a, b) = \max(a, b)$ ve $\eta(\ast) = 0$ olsun. $(\mathsf{Set}, \times, 1)$'de @def:mcc-monoid-object tanımının üç eşitliğini elemanlar üzerinde kontrol edin. Sonra $\eta(\ast) = 0$ ile $\mu(a, b) = \min(a, b)$'nin bunlardan birini sağlamadığını gösterin.
:::

::: exercise exr:mcc-set-hom {level=1}
Kartezyen kapalı $\mathsf{Set}$ kategorisinde $B^1 \cong B$, $1^A \cong 1$ ve $B^{\varnothing} \cong 1$ olduğunu gösterin. $|A| = 2$ ve $|B| = 3$ olduğunda $B^A$'nın kaç elemanı vardır? $g(0) = 2$ ve $g(1) = 0$ olan $g$ fonksiyonu için $\operatorname{ev}(g, 1)$'i bulun.
:::

::: exercise exr:mcc-discrete {level=1}
$(M, \cdot, e)$ bir monoid olsun. $M$ üzerindeki ayrık kategorinin, $m \otimes n = m \cdot n$ ve $I = e$ ile katı bir monoidal kategori olduğunu gösterin. Bunun üzerinde bir örgünün ancak ve ancak $M$ değişmeli ise var olduğunu ve o zaman tek olduğunu gösterin.
:::

::: exercise exr:mcc-set-pentagon {level=2}
$(\mathsf{Set}, \times, 1)$'de $\alpha$, $((a, b), c) \mapsto (a, (b, c))$ fonksiyonu olsun. $\alpha$'nın doğal olduğunu ve $(- \times -) \times -$'den $- \times (- \times -)$'ye giden tek doğal dönüşüm olduğunu ispatlayın. İpucu: tek elemanlı üç kümedeki bileşeni bulun ve tek elemanlı bir kümeden çıkan fonksiyonları kullanın. Beşgeni aynı biçimde çıkarın.
:::

::: exercise exr:mcc-matrix-algebra {level=2}
$M_2(K)$, tabanı $E_{ij}$ matris birimleri olan $2 \times 2$ matrislerin uzayı olsun. Matris çarpımının $\mu \colon M_2(K) \otimes M_2(K) \to M_2(K)$ doğrusal dönüşümünü $E_{ij} \otimes E_{kl}$ tabanı üzerinde ve $\eta \colon K \to M_2(K)$ dönüşümünü bulun. @def:mcc-monoid-object tanımının birim yasalarını taban üzerinde kontrol edin.
:::

::: exercise exr:mcc-cat-ccc {level=2}
$\mathcal{B}^{\mathcal{A}} = [\mathcal{A}, \mathcal{B}]$ ile $\mathsf{Cat}$'in Kartezyen kapalı olduğunu gösterin. $\operatorname{ev} \colon [\mathcal{A}, \mathcal{B}] \times \mathcal{A} \to \mathcal{B}$'yi nesneler ve morfizmalar üzerinde tanımlayın ve değiş tokuş kuralıyla (@thm:fnt-interchange) bunun bir funktör olduğunu kontrol edin. Bir $F \colon \mathcal{X} \times \mathcal{A} \to \mathcal{B}$ funktörü için $\hat{F}$'yi tanımlayın.
:::

::: exercise exr:mcc-sign-unique {level=2}
$c$, $K$'nin sıfırdan farklı bir elemanı olsun. Dereceli vektör uzaylarında, homojen $v$ ve $w$ için $\sigma_{V, W}(v \otimes w) = c^{|v| |w|} \, w \otimes v$ olsun. $\sigma$'nın bir doğal izomorfizma olduğunu ve altıgenlerin ancak ve ancak $c^2 = 1$ ise geçerli olduğunu gösterin. İpucu: dereceler $2$ modülünde toplanır.
:::

::: exercise exr:mcc-zero-initial {level=2}
$\mathcal{C}$, bir $0$ başlangıç nesnesi olan Kartezyen kapalı bir kategori olsun. Her $X$ için $0 \times X$'in bir başlangıç nesnesi olduğunu doğrudan @eq:mcc-closed ile ispatlayın. Her $f \colon X \to 0$ morfizmasının bir izomorfizma olduğu sonucunu çıkarın.
:::

::: exercise exr:mcc-prove-vect-closed {level=3}
@thm:mcc-vect-closed teoremini tabanları verilmiş sonlu boyutlu uzaylar için ispatlayın. $\dim U = m$, $\dim V = n$ ve $\dim W = p$ olsun. $h \colon U \otimes V \to W$'nin matrisinin $p \times m n$ boyutlu, $\varphi(h) \colon U \to \operatorname{Hom}(V, W)$'nin matrisinin $p n \times m$ boyutlu olduğunu ve $\varphi$'nin birinin elemanlarını ötekine taşıdığını gösterin.
:::

::: exercise exr:mcc-prove-set-ccc {level=3}
@thm:mcc-set-ccc teoremini @def:mcc-cartesian-closed tanımından ispatlayın. $f \colon X \times A \to B$ için, $\hat{f}(x)(a) = f(x, a)$'nın @eq:mcc-transpose eşitliğini sağladığını ve bunu sağlayan tek fonksiyon olduğunu gösterin.
:::

::: exercise exr:mcc-prove-presheaf {level=3}
@thm:mcc-presheaf-ccc teoreminin ispatını tamamlayın. $G^F$'nin bir ön demet olduğunu, $\operatorname{ev}$'in doğal olduğunu, $\hat{h}$ ve $\check{g}$'nin doğal dönüşümler olduğunu ve birbirinin tersi olduklarını gösterin. Sonra $\mathcal{C}$, birim olmayan tek bir morfizması bulunan $0 \to 1$ kategorisi olduğunda $G^F$'yi bulun.
:::

::: exercise exr:mcc-prove-monads {level=3}
$([\mathcal{C}, \mathcal{C}], \circ, 1_{\mathcal{C}})$'de monoid nesnelerinin bir $\theta \colon (T, \mu, \eta) \to (T', \mu', \eta')$ morfizmasının, $\theta_X \circ \mu_X = \mu'_X \circ T'(\theta_X) \circ \theta_{T(X)}$ ve $\theta_X \circ \eta_X = \eta'_X$ olan bir doğal dönüşüm olduğunu gösterin. $M$ ve $N$ monoidleri için, her $M \to N$ homomorfizmasının $M \times -$'den $N \times -$'ye böyle bir morfizma verdiğini gösterin.
:::

::: exercise exr:mcc-prove-distributive {level=3}
@prop:mcc-distributive önermesini Yoneda lemmasıyla ispatlayın. $X$'te doğal olan şu birebir örten fonksiyonları bulun:
$$ \mathcal{C}((A + B) \times C, X) \cong \mathcal{C}(A \times C, X) \times \mathcal{C}(B \times C, X) \cong \mathcal{C}((A \times C) + (B \times C), X) , $$
ve bileşkelerinin önermedeki morfizmadan geldiğini kontrol edin.
:::

::: exercise exr:mcc-coherence {level=4 source=maclane1963natural}
@thm:mcc-coherence teoreminin birinci parçasını $I$ içermeyen kelimeler için ispatlayın. Bir kelimeden sağdan parantezli kelimeye giden, $\alpha$ adımlarından oluşan iki yolun aynı morfizmayı verdiğini gösterin. Kelimenin, her adımın küçülttüğü bir ölçüsü üzerinde tümevarım kullanın. Örtüşen adımlar için beşgeni kullanın.
:::

::: exercise exr:mcc-lambek-scott {level=4 source=lambek1986}
$\mathcal{T}$, nesneleri @sec:mcc-lambda kısmındaki tipler, $A \to B$ morfizmaları da eşitlikler farkıyla $x : A \vdash t : B$ terimleri olan kategori olsun. $B^A = A \to B$ ile $\mathcal{T}$'nin Kartezyen kapalı olduğunu gösterin. Sonra Kartezyen kapalı bir $\mathcal{C}$ kategorisindeki $[-]$ yorumunun, yapıyı koruyan ve temel tiplerde seçilen değerleri alan tek $\mathcal{T} \to \mathcal{C}$ funktörü olduğunu gösterin.
:::

::: exercise exr:mcc-compute {level=2 compute=true}
`monoidal` paketiyle, elemanları küçük rasyonel sayılar olan ve boyutları en çok $3 \times 3$ olan rastgele $a$, $b$ ve $c$ matrisleri alın. $\alpha \circ ((a \otimes b) \otimes c) = (a \otimes (b \otimes c)) \circ \alpha$ doğallığını `Kron`, `Mul` ve `Assoc` ile, takasın doğallığını `Natural` ile, beşgeni ve altıgenleri de rastgele dereceli boyutlar için kontrol edin. Sonra en çok $3$ elemanlı bütün kümeler için $|Z^{X \times Y}| = |(Z^Y)^X|$ olduğunu `Curry` ile kontrol edin.
:::

::: exercise exr:mcc-lean {level=2 lean=true}
Mathlib'de kapalı bir monoidal kategorinin `ihom A` iç hom'u vardır; bu, $A \otimes -$ funktörü olan `tensorLeft A`'nın bir sağ eşleniğidir ve `ihom.adjunction A` bu eşlenikliktir. @eq:mcc-closed içindeki birebir örten fonksiyonu bu biçimde ispatlayın.

```lean
import Mathlib.CategoryTheory.Monoidal.Closed.Basic
open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] [MonoidalClosed C] (A X Y : C) :
    (A ⊗ X ⟶ Y) ≃ (X ⟶ (ihom A).obj Y) := by
  sorry
```
:::

::: lean exr:mcc-lean
:::

## Konuşalım

- $\mathsf{Set}$'in birleştiricisi “apaçıktır”, yine de tanım onu veri olarak ister. Bir kitap $(A \times B) \times C$ ile $A \times (B \times C)$'yi küme olarak özdeşleştirirse neyin ters gideceğini tartışın.
- “Bir monad, endofunktörler kategorisinde bir monoiddir” sözü bilinen bir şakadır. Bunu monoidleri ve liste monadını bilen bir arkadaşınıza açıklayın ve her kelimenin ne anlama geldiğini söyleyin.
- Küçük proje: `monoidal` paketiyle, üç ipin $s_1 s_2 s_1$ örgüsünü, işaret kuralı için $V \otimes V \otimes V$ üzerindeki örgülerin bir çarpımı olarak kurun ve onu $s_2 s_1 s_2$ ile karşılaştırın.
