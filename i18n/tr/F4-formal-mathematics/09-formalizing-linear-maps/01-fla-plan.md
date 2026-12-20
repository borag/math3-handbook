---
title: Plan
source: content/F4-formal-mathematics/09-formalizing-linear-maps/01-fla-plan.md
source_hash: "ebfd44e2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir biçimselleştirme, Lean'in ilk satırından önce başlar. Matematiği seçmeli, önermelerini bir sıraya koymalı ve neyi kuracağımıza, neyi kütüphaneden alacağımıza karar vermeliyiz. Bu kısım, A1'in Bölüm 6'sı için bu seçimleri yapar.

## Biçimselleştirme nedir

::: definition def:fla-formalization (Biçimselleştirme ve biçimsel önerme) {lean="none: a notion about Lean files, not a Lean object"}
Bir matematik parçasının tanımlarını, sonuçlarının önermelerini ve bunların ispatlarını içeren, biçimsel bir dildeki ve bir ispat denetleyicisinin kabul ettiği metne o parçanın bir **biçimselleştirme**si (formalization) denir. Bir sonucun bu dildeki önermesine **biçimsel önerme** (formal statement) denir: bu, `Prop` tipinde bir terimdir ve denetleyici, kimse onu ispatlamadan önce onu okuyabilir ve tiplerini kontrol edebilir.
:::

Bu kitapta biçimsel dil, Mathlib ile birlikte Lean'dir. Bir biçimselleştirme üç yerde yanlış gidebilir. Bir tanım, kitaptaki tanımdan farklı olabilir. Bir önerme, kitabın söylediğinden başka bir şey söyleyebilir. Bir ispat başarısız olabilir. Denetleyici üçüncü hatayı bulur, ilk ikisini hiçbir zaman bulmaz: ispatın önermeyi ispatladığını kontrol eder, önermenin bizim kastettiğimiz önerme olduğunu kontrol etmez. Bu yüzden bir biçimselleştirmenin tanımları ve önermeleri için bir insan okuyucuya, ispatları için denetleyiciye ihtiyacı vardır. Bu nedenle bölüm, her biçimsel önermeyi, biçimselleştirdiği A1 önermesinin yanında ve A1'in etiketiyle birlikte gösterir.

## Önermeler ve sıraları

A1, Bölüm 6 yedi kısımdan oluşur. Bu bölüm, ilk dört kısmın ve altıncı kısmın özünü biçimselleştirir: aşağıdaki tablodaki önermeler. Taban değişimi üzerine Kısım 6.5 ve Kısım 6.6'nın tamamı alıştırmadır (@exr:fla-change-of-basis ve @exr:fla-section-six). Bilgisayar grafiği üzerine Kısım 6.7 dışarıda bırakılmıştır.

| A1 önermesi | Ne söylüyor | Burada |
| --- | --- | --- |
| @def:linear-map | toplamları ve skaler katları koruyan bir dönüşüm | 9.2 |
| @prop:linear-map-rules | $T\mathbf{0} = \mathbf{0}$, $T(-\mathbf{v}) = -T\mathbf{v}$, doğrusal bileşimler | 9.2, @exr:fla-linear-map-rules |
| @prop:composition-linear | doğrusal dönüşümlerin bileşkesi doğrusaldır | 9.2 |
| @def:kernel, @def:image | sıfıra giden vektörler, değerler | 9.3 |
| @prop:kernel-image-subspaces | çekirdek ve görüntü alt uzaydır | 9.3 |
| @prop:kernel-injective | ancak ve ancak çekirdek sıfır ise bire bir | 9.3 |
| @thm:matrix-of-map | $K^n$'den $K^m$'ye giden her doğrusal dönüşüm bir matristir | 9.4 |
| @thm:composition-matrix | bileşkenin matrisi çarpımdır | 9.4 |
| @def:rank-of-map, @def:nullity | görüntünün ve çekirdeğin boyutları | 9.5 |
| @thm:rank-nullity-maps | $\dim V = \dim \ker T + \dim \operatorname{im} T$ | 9.6 |
| @cor:dimension-bounds | boyutlar için sınırlar | @exr:fla-dimension-bounds |
| @cor:injective-iff-surjective | bire bir olmak örten olmakla aynıdır | 9.7 |
| @thm:isomorphic-iff-dimension | ancak ve ancak boyutlar eşit ise izomorf | 9.7 |

Sıra, ispatlardan gelir. Bir önerme ancak ispatının kullandığı önermelerden sonra ispatlanabilir. Bu yüzden her önermeden, ispatının kullandığı her önermeye bir ok çizeriz. Oklar, döngüsü olmayan yönlü bir çizge oluşturur ve @fig:fla-opening içindeki resim onu gösterir. Oklara uyan her sıra dosyanın sırası olabilir. Bölüm A1'in sırasını alır ve tek bir değişiklik yapar: Kısım 6.3'ün sonuçları Kısım 6.4'ün matrislerinden sonra gelir, çünkü bu sonuçlar rank-sıfırlık teoremine ihtiyaç duyar, başka hiçbir şeye ihtiyaç duymaz.

## Neyi kurarız, neyi alırız

Bölüm, A1, Bölüm 6'nın matematiğinin kendisini kurar. Bunlar doğrusal dönüşümün, çekirdeğin ve görüntünün tanımları, bir dönüşümün matrisi ve tablodaki bütün teoremlerin ispatlarıdır. Mathlib'den, A1'in Bölüm 4 ve 5'inin sağladığı her şeyi alır: cisimleri, vektör uzaylarını, alt uzayları, tabanları ve boyutu. A1, Bölüm 5'in bir biçimselleştirmesi başlı başına bir bölümdür ve Kısım 9.5 bunun nedenini daha ayrıntılı anlatır. İyi bir kural şudur: anlamak istediğinizi kurun, kullanmak istediğinizi alın.

Bu yüzden dosya, vektör uzayları için Mathlib'in hipotezleriyle başlar. Bir `K` cismi üzerinde bir vektör uzayı, toplama için `AddCommGroup V` sınıfını ve skaler çarpma için `Module K V` sınıfını taşıyan bir `V` tipidir. Bölüm 4, hipotezleri sınıflarla ifade etmenin bu yolunu açıkladı.

```lean
variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]
```

## Önce önermeler

İyi bir başlangıç yolu, dosyanın bütün biçimsel önermelerini önce yazmaktır; her birinin ispatı `sorry` olur. Lean o zaman her önermenin, bilinen adlar ve uyumlu tiplerle, `Prop` tipinde doğru bir terim olduğunu kontrol eder ve her `sorry` için uyarı verir. Rank-sıfırlık teoremi, çekirdek, görüntü ve boyut için Mathlib'in adlarıyla bu biçimde şöyledir.

```text
open Module

theorem rank_nullity [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  sorry
```

```text
warning: declaration uses `sorry`
```

Bu aşamada `sorry` uyarısı iyi haberdir: önerme anlamlıdır. Dosyanın bütün önermeleri yalnızca bu uyarıyı verdiğinde plan tamamdır ve ispatlar, oklara uyan herhangi bir sırayla gelebilir.

::: pitfall pit:fla-missing-hypothesis (Kitabın bir kez söylediği bir hipotez)
A1, Kısım 6.3'ün başında $V$'nin sonlu boyutlu olduğunu söyler ve sonra bunu yinelemez. Biçimsel bir önerme bunu taşımak zorundadır. `[FiniteDimensional K V]` olmadan yukarıdaki önerme yanlıştır ve hiçbir ispat var olamaz. Mathlib'de `V` sonsuz boyutluysa `Module.finrank K V`, `Module.finrank_of_not_finite` lemması gereğince $0$'dır. `V` için `K × (ℕ → K)` çarpımını, `T` için ikinci çarpana izdüşümü alın. Çekirdeği olan `K × {0}`'ın `finrank` değeri $1$'dir, görüntüsü olan `ℕ → K`'nın `finrank` değeri $0$'dır ve `V`'nin `finrank` değeri $0$'dır. Önerme $0 = 1 + 0$ derdi.
:::

`sorry` aşaması böyle bir hatayı yalnızca her önermeyi kitapla karşılaştırarak okursak bulur. Denetleyici, `sorry` ile yanlış önermeyi de doğru önermeyi de kabul eder.

## Dosyanın düzeni

Bölüm 11'in anlattığı math3-lean kütüphanesinde kitabın her bölümü için bir Lean dosyası vardır. A1, Bölüm 6'nın dosyası `Math3/A1/Ch06LinearMaps.lean` dosyasıdır. Dosyamız onun düzenini izler: ana tanımları sıralayan bir başlık yorumu, bütün adlar için tek bir ad alanı ve bölümün her kısmı için bir başlık.

```lean
/-!
# Linear maps

The definitions and theorems of A1, Chapter 6, built on the vector spaces of Mathlib.
-/

open Module

namespace F4

/-! ### Linear maps (Section 9.2) -/

/-! ### Kernel and image (Section 9.3) -/

/-! ### Matrices (Section 9.4) -/

/-! ### The rank-nullity theorem (Section 9.6) -/

/-! ### Corollaries (Section 9.7) -/

end F4
```

`/-! ... -/` yorumları modülün belgeleridir ve Lean'in belge araçları bunları başlık olarak gösterir. Her tanım ve teorem, A1'in önermesini sözcüklerle yineleyen kendi `/-- ... -/` yorumunu alır. math3-lean içinde her biri ayrıca, Bölüm 11'in açıkladığı gibi, kitabın etiketini de taşır. Bu bölümün her kısmı dosyanın kendi parçasını gösterir. Her parça, en üstünde `import Mathlib` ile tek başına da derlenir, bu yüzden `variable` satırını yineler.

::: check chk:fla-plan
1. Denetleyici bir biçimselleştirmedeki hangi hataları bulabilir, hangilerini bulamaz?
2. A1, @cor:injective-iff-surjective sonucunu @thm:rank-nullity-maps ve @prop:kernel-injective ile ispatlar. Bu, @fig:fla-opening içindeki resimde hangi okları verir?
3. Rank-sıfırlık teoreminin önermesi neden `[FiniteDimensional K V]` ister ama `[FiniteDimensional K W]` istemez?
:::
