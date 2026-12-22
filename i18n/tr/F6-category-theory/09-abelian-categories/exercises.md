---
title: "Alıştırmalar"
source: content/F6-category-theory/09-abelian-categories/exercises.md
source_hash: "725f94d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:abc-module-zero {level=1}
$R$ bir halka olsun. Sıfır modülünün $\mathsf{Mod}_R$'nin bir sıfır nesnesi olduğunu ve @def:abc-zero tanımındaki $M \to N$ sıfır morfizmasının $m \mapsto 0$ dönüşümü, yani $\operatorname{Hom}(M, N)$ grubunun sıfırı olduğunu gösterin. Sonra birimli değişmeli halkalar kategorisinin bir sıfır nesnesi olmadığını gösterin.
:::

::: exercise exr:abc-kernel-equalizer {level=1}
$\mathcal{C}$ sıfır nesnesi olan bir kategori olsun. $k \colon K \to X$'in, ancak ve ancak $f$ ile $0$'ın bir eşitleyicisi ise $f \colon X \to Y$'nin bir çekirdeği olduğunu gösterin. $\mathsf{Ab}$'de $f, g \colon \mathbb{Z}^2 \to \mathbb{Z}$, $f(x, y) = x + y$ ve $g(x, y) = 3x - y$ olsun. $f$ ile $g$'nin eşitleyicisini $f - g$'nin çekirdeği olarak bulun.
:::

::: exercise exr:abc-biproduct-z2 {level=1}
$\mathsf{Ab}$'de $B = \mathbb{Z}/2 \oplus \mathbb{Z}/2$ olsun. Bir biçarpımda içermelerin izdüşümleri belirlediğini gösterin. Sonra $i_1(x) = (x, 0)$ ve $i_2(x) = (x, x)$ olsun; $(B, i_1, i_2, p_1, p_2)$'yi $\mathbb{Z}/2$ ile $\mathbb{Z}/2$'nin bir biçarpımı yapan $p_1, p_2 \colon B \to \mathbb{Z}/2$ izdüşümlerini bulun.
:::

::: exercise exr:abc-three-groups {level=1}
Her dizinin hangi yerlerde tam olduğuna karar verin. Bir ok üzerindeki her $k$ sayısı $x \mapsto k x$ dönüşümüdür, “mod $3$” ise indirgemedir.

1. $0 \to \mathbb{Z}/2 \xrightarrow{3} \mathbb{Z}/6 \xrightarrow{\text{mod } 3} \mathbb{Z}/3 \to 0$.
2. $0 \to \mathbb{Z}/2 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \to 0$.
3. $\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$.
:::

::: exercise exr:abc-epi-cancel {level=2}
$\mathcal{C}$ sıfır nesnesi olan ön toplamsal bir kategori ve $f \colon X \to Y$ olsun. $f$'nin ancak ve ancak $h f = 0$ olan her $h$, $0$ ise ve ancak ve ancak $Y \to 0$, $f$'nin bir koçekirdeği ise bir epimorfizma olduğunu gösterin. Sonra $\mathsf{Grp}$'de $\{e, (1\,2)\}$'nin $S_3$ içindeki içermesinin koçekirdeğinin $S_3 \to 0$ olduğunu, ama bu içermenin bir epimorfizma olmadığını gösterin (@thm:cat-epi-grp).
:::

::: exercise exr:abc-finite-abelian {level=2}
Sonlu değişmeli grupların bir Abel kategorisi oluşturduğunu ve bu kategorinin $\mathsf{Ab}$ içine içermesinin iki yandan tam olduğunu gösterin. Mertebesi sabit bir $p$ asalının bir kuvveti olan sonlu değişmeli gruplar bir Abel kategorisi oluşturur mu? Sonlu devirli gruplar oluşturur mu?
:::

::: exercise exr:abc-grp-not-additive {level=2}
$\mathsf{Grp}$'yi ön toplamsal bir kategori yapmanın hiçbir yolu olmadığını gösterin. @thm:abc-biproduct teoremini kullanın: ön toplamsal bir kategoride iki nesnenin bir çarpımı aynı zamanda onların koçarpımıdır. $\mathbb{Z}/2 \times \mathbb{Z}/2$'yi $\mathbb{Z}/2 \ast \mathbb{Z}/2$ serbest çarpımıyla karşılaştırın. Sonra iki $S_3 \to S_3$ homomorfizmasının noktasal çarpımının bir homomorfizma olması gerekmediğini doğrudan gösterin.
:::

::: exercise exr:abc-hom-not-right-exact {level=2}
$\operatorname{Hom}(\mathbb{Z}/2, -)$'yi $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ kısa tam dizisine uygulayın ve @fig:abc-left-exact içindeki resimde olduğu gibi, sonucun sağ uç dışında tam olduğunu gösterin. Sonra $\operatorname{Hom}(-, \mathbb{Z})$'yi aynı diziye uygulayın ve $\operatorname{Hom}(-, \mathbb{Z})$'nin de sağdan tam olmadığını gösterin.
:::

::: exercise exr:abc-split-additive {level=2}
$F \colon \mathcal{A} \to \mathcal{B}$, Abel kategorileri arasında bir toplamsal funktör olsun. $F$'nin $0 \to A \xrightarrow{i_1} A \oplus C \xrightarrow{p_2} C \to 0$ parçalanan dizisini bir parçalanan tam diziye gönderdiğini gösterin. $F$'nin her parçalanan tam diziyi bir parçalanan tam diziye gönderdiği sonucunu çıkarın. $- \otimes \mathbb{Z}/2$'nin bir kısa tam diziye göndermediği, değişmeli gruplardan oluşan bir kısa tam dizi verin.
:::

::: exercise exr:abc-prove-biproduct {level=3}
@thm:abc-biproduct teoreminin ispatını dualite ilkesini kullanmadan tamamlayın. Bir $(A \oplus B, i_1, i_2, p_1, p_2)$ biçarpımının $i_1$ ve $i_2$ içermeleriyle bir koçarpım olduğunu doğrudan gösterin. Sonra @sec:abc-additive kısmındaki anlamda $n$ nesnenin bir biçarpımının, bu $n$ nesnenin bir çarpımı ve bir koçarpımı olduğunu gösterin.
:::

::: exercise exr:abc-prove-five {level=3}
@thm:abc-five teoreminin 2. maddesini ispatlayın: $a_2$ ve $a_4$ epi ve $a_5$ mono ise $a_3$ epidir. $u \in B_3$ ile başlayın ve onu $B_4$'e, $A_4$'e, $A_5$'e ve geriye takip edin.
:::

::: exercise exr:abc-prove-snake {level=3}
@thm:abc-snake teoreminin ispatını tamamlayın. $\ker b$'deki ve $\operatorname{coker} b$'deki tamlığı ispatlayın. Sonra $i$ mono olduğunda $\ker a \to \ker b$'nin mono olduğunu ve $p'$ epi olduğunda $\operatorname{coker} b \to \operatorname{coker} c$'nin epi olduğunu ispatlayın.
:::

::: exercise exr:abc-prove-adjoint {level=3}
@prop:abc-adjoint-exact önermesinin ispatını tamamlayın: $F$ sol eşleniğinin sağdan tam olduğunu gösterin. Bir sol eşleniğin kolimitleri koruduğunu ve $A \to B \to C \to 0$'ın ancak ve ancak $B \to C$, $A \to B$'nin bir koçekirdeği ise tam olduğunu kullanın.
:::

::: exercise exr:abc-prove-coimage {level=3}
$f \colon M \to N$, $R$-modüllerinin bir homomorfizması olsun. @sec:abc-abelian kısmındaki anlamda $f$'nin koimgesinin $M \to M / \ker f$ bölüm dönüşümü olduğunu ve görüntüsünün $f(M)$ alt modülünün içermesi, yani $N \to N / f(M)$'nin çekirdeği olduğunu gösterin. $\bar f$'nin, birinci izomorfizma teoreminin izomorfizması olduğunu gösterin (@thm:modh-isomorphism-theorems). @thm:abc-coimage-image teoreminden $\mathsf{Mod}_R$'nin bir Abel kategorisi olduğu sonucunu çıkarın.
:::

::: exercise exr:abc-grothendieck {level=4 source=grothendieck1957}
Grothendieck, Abel kategorilerini sonsuz toplamlar üzerine aksiyomlarla sınıflandırdı. Bir Abel kategorisi, nesnelerin her ailesinin bir koçarpımı varsa AB3'ü sağlar. Ayrıca monomorfizmaların bir koçarpımı bir monomorfizma ise AB4'ü sağlar. AB3'ü sağlıyorsa ve kısa tam dizilerin yönlendirilmiş bir küme üzerindeki kolimiti tam ise AB5'i sağlar. AB3\*, AB4\* ve AB5\* aksiyomları bunların dualleridir.

1. $\mathsf{Ab}$'nin AB5'i, dolayısıyla AB4'ü ve AB3'ü sağladığını gösterin.
2. $\mathsf{Ab}$'nin AB4\*'ı sağladığını ama AB5\*'ı sağlamadığını gösterin. Son kısım için $0 \to p^n \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/p^n \to 0$ kısa tam dizilerinin $n$ üzerinden limitini alın.
3. Sonlu değişmeli gruplar kategorisinin AB3'ü sağlamadığını gösterin.
:::

::: exercise exr:abc-mitchell {level=4 source=mitchell1964}
$\mathcal{A}$ bir Abel kategorisi ve $S$ nesnelerden oluşan bir küme olsun. $S$'yi içeren, Abel kategorisi olan ve $\mathcal{A}$'nın sıfır nesnesini, biçarpımlarını, çekirdeklerini ve koçekirdeklerini taşıyan küçük bir $\mathcal{A}_0$ tam alt kategorisi kurun. Her morfizma için bir çekirdek ve bir koçekirdek, her nesne çifti için bir biçarpım seçin, bunları sayılabilir sayıda turda ekleyin ve birleşimi alın. Sonra @thm:abc-freyd-mitchell teoremini kullanarak @thm:abc-five teoremini $\mathcal{A}$'da ispatlayın.
:::

::: exercise exr:abc-compute {level=2 compute=true}
`abelian` paketinin `Snake` tipini, iki satırı da $0 \to \mathbb{Z}/3 \xrightarrow{3} \mathbb{Z}/9 \xrightarrow{\text{mod } 3} \mathbb{Z}/3 \to 0$ olarak kullanın. $k = 1, \dots, 8$ için her dikey dönüşüm $k$ ile çarpma olsun. Her $k$ için, @thm:abc-snake içindeki altı grubun mertebelerini bulmak üzere `Sequence`'ı çağırın ve $\ker c$'nin elemanları üzerinde `Delta`'yı çağırın. Tabloyu elle açıklayın ve $k = 3$ için $\delta$'yı bulun.
:::

::: exercise exr:abc-lean {level=2 lean=true}
Mathlib'de ön toplamsal bir kategori `Preadditive` sınıfıdır ve `Preadditive.sub_comp`, `(g - h) ≫ f = g ≫ f - h ≫ f` olduğunu söyler. Mathlib $f \circ g$ için `g ≫ f` yazar. @prop:abc-mono-kernel önermesinin 2. maddesinin bir yönünü ispatlayın: `g ≫ f = 0`, `g = 0` olmasını gerektiriyorsa $f$ monodur.

```lean
import Mathlib.CategoryTheory.Preadditive.Basic
open CategoryTheory

example {C : Type*} [Category C] [Preadditive C] {X Y : C} (f : X ⟶ Y)
    (h : ∀ {Z : C} (g : Z ⟶ X), g ≫ f = 0 → g = 0) : Mono f := by
  sorry
```
:::

::: lean exr:abc-lean
:::

## Konuşalım

- $\mathsf{Ab}$'de iki grubun çarpımı ile koçarpımı uyuşur, $\mathsf{Grp}$'de farklıdır. $\mathsf{Ab}$'nin yapısının hangi parçasının onları uyuşturduğunu bir arkadaşınıza açıklayın.
- Bir Abel kategorisinin elemanları yoktur, yine de @sec:abc-chase kısmındaki takipler elemanları kullanır. Gömme teoreminin bunu nasıl çözdüğünü ve elemanlarla yapılan bir ispatın oklarla yapılan bir ispattan daha az kesin olup olmadığını tartışın.
- Sonlu ranklı serbest Abel grupları, çekirdekleri ve koçekirdekleri olan bir toplamsal kategori oluşturur ve bu bir Abel kategorisi değildir. Ters giden nedir ve bu, burulma hakkında ne söyler?
- $\operatorname{Hom}(\mathbb{Z}/2, -)$ funktörü tamlığı sağ uçta kaybeder. Hangi bilgiyi kaybettiğini ve türetilmiş bir funktörün bunun izini nasıl tutabileceğini sözcüklerle betimleyin.
- Küçük proje: `abelian` paketiyle, $B$, mertebesi $8$ olan $\mathbb{Z}/n_1 \oplus \mathbb{Z}/n_2$ biçiminde bir grup olmak üzere bütün $0 \to \mathbb{Z}/2 \to B \to \mathbb{Z}/4 \to 0$ kısa tam dizilerini listeleyin ve hangilerinin parçalandığına karar verin.
