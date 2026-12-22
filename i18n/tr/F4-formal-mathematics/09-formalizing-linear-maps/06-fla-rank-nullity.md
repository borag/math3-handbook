---
title: Rank-sıfırlık teoremi
source: content/F4-formal-mathematics/09-formalizing-linear-maps/06-fla-rank-nullity.md
source_hash: "0e954b0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım A1, Bölüm 6'nın merkezî teoremini iki kez ispatlar. İlk ispat A1'in ispatını adım adım izler. İkinci ispat A2, Bölüm 2'deki bölüm uzayını kullanır ve beş satırdır. Sonunda ikisini de Mathlib'deki teoremle karşılaştırırız.

::: theorem thm:fla-rank-nullity (Rank-sıfırlık, biçimsel) {lean="none: the theorem rank_nullity of this chapter, below"}
Sonlu boyutlu bir `V` vektör uzayı ve her `T : V →ₗ[K] W` için `finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T)` eşitliği geçerlidir. @thm:rank-nullity-maps teoremini biçimselleştirir.
:::

## A1'in ispatı, adım adım

A1'in ispatının üç parçası vardır. Çekirdeğin bir $\mathbf{k}_1, \dots, \mathbf{k}_q$ tabanını, yeni $\mathbf{v}_1, \dots, \mathbf{v}_r$ vektörleriyle $V$'nin bir tabanına genişletir. $T\mathbf{v}_1, \dots, T\mathbf{v}_r$ vektörlerinin görüntüyü gerdiğini gösterir. Bunların bağımsız olduğunu gösterir. O zaman bunlar görüntünün bir tabanıdır, yani $\dim \operatorname{im} T = r$ ve $\dim V = q + r$ olur.

Kısım 9.5, yeni vektörlerin yerine onların gerdiği $C$ alt uzayını koydu. A1'in üç parçası böylece $C$ hakkında, indissiz önermelere dönüşür.

- Genişletme: $C$, çekirdeğin bir tümleyenidir ve $\dim \ker T + \dim C = \dim V$ olur.
- Görüntüler görüntüyü gerer: $T$, $C$'yi $T$'nin görüntüsü üzerine götürür.
- Görüntüler bağımsızdır: $T$, $C$ üzerinde birebirdir.

Son iki parça, $T$'nin $C$'ye kısıtlamasının $C$'den görüntü üzerine bir eşleme olduğunu söyler. Yani $C$ ile görüntünün boyutu aynıdır ve teorem çıkar. @fig:fla-images-basis içindeki resim bunu Kısım 9.3'teki `T3` dönüşümü için gösterir. İspatın Lean'deki hâli aşağıdadır. Her adım için bir `have` vardır.

::: figure fig:fla-images-basis {fig=f4-fla-images-basis width=1.0}
`T3` dönüşümünün $C$ tümleyenine kısıtlaması. Solda: çekirdeği (bir düzlem) ve $\mathbf{v}_1 = (1, 0, 0)$ noktasından geçen $C$ doğrusunu içeren $\mathbb{R}^3$. Sağda: görüntüyü, yani $T\mathbf{v}_1 = (1, 2)$ noktasından geçen doğruyu içeren $\mathbb{R}^2$. Düzlem $\mathbf{0}$'a gider. $C$ doğrusu görüntü üzerine gider ve $C$'nin hiçbir iki noktası aynı noktaya gitmez. Bu yüzden $\dim C = \dim \operatorname{im} T = 1$ ve $3 = 2 + 1$ olur.
:::

```lean
open Module

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

namespace F4

theorem rank_nullity [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  -- extend a basis of the kernel: the new vectors span a complement `C`
  obtain ⟨C, hC⟩ := Submodule.exists_isCompl (LinearMap.ker T)
  have hdim : finrank K (LinearMap.ker T) + finrank K C = finrank K V :=
    Submodule.finrank_add_eq_of_isCompl hC
  -- the images of the new vectors span the image
  have hspan : C.map T = LinearMap.range T := by
    apply le_antisymm
    · exact LinearMap.map_le_range
    · rintro w ⟨v, rfl⟩
      have hv : v ∈ LinearMap.ker T ⊔ C := by
        rw [hC.sup_eq_top]
        exact Submodule.mem_top
      obtain ⟨k, hk, c, hc, rfl⟩ := Submodule.mem_sup.mp hv
      refine ⟨c, hc, ?_⟩
      rw [map_add, LinearMap.mem_ker.mp hk, zero_add]
  -- the images of the new vectors are independent
  have hinj : Function.Injective (T.domRestrict C) := by
    rw [← LinearMap.ker_eq_bot, LinearMap.ker_eq_bot']
    intro c hc
    have h2 : (c : V) ∈ LinearMap.ker T ⊓ C := ⟨hc, c.2⟩
    rw [hC.inf_eq_bot] at h2
    exact Subtype.ext ((Submodule.mem_bot K).mp h2)
  -- so `C` and the image have the same dimension
  have hCdim : finrank K C = finrank K (LinearMap.range T) := by
    rw [← hspan, ← LinearMap.range_domRestrict]
    exact (LinearMap.finrank_range_of_inj hinj).symm
  omega
```

Adımları A1 ile karşılaştırarak okuyalım.

*Genişletme.* `Submodule.exists_isCompl`, `C` alt uzayını ve `hC : IsCompl (LinearMap.ker T) C` ispatını verir. Kısım 9.5'teki lemma, `hC`'yi `hdim` sayımına dönüştürür.

*Görüntüler gerer.* `C.map T = LinearMap.range T` hedefi, `C`'nin `T` altındaki görüntüsünün `T`'nin görüntüsü olduğunu söyler. Bir kapsama `LinearMap.map_le_range` lemmasıdır. Öbür kapsama için bir `T v` değeri alırız. Çekirdek ve `C` birlikte `V`'yi gerdiği için `Submodule.mem_sup` lemması `v`'yi `k + c` olarak yazar. Burada `k` çekirdekte, `c` ise `C`'dedir. O zaman `T v = T k + T c = T c` olur. Bu, A1'deki $T\mathbf{v} = \sum a_i T\mathbf{k}_i + \sum b_j T\mathbf{v}_j = \sum b_j T\mathbf{v}_j$ hesabıdır.

*Görüntüler bağımsızdır.* `T.domRestrict C` dönüşümü, tanım kümesi `C`'ye daraltılmış `T`'dir. Kısım 9.3, çekirdeği sıfır olan bir dönüşümün birebir olduğunu gösterdi ve `LinearMap.ker_eq_bot'` çekirdek koşulunu elemanlarla ifade eder. O hâlde `C` içinde `T c = 0` olan bir `c` alalım. Bu durumda `c` hem çekirdekte hem `C`'dedir. İkisinin kesişimi `hC` ile `⊥` olduğundan `c = 0` olur. Bu A1'in argümanıdır: çekirdekte olan bir $\sum b_j \mathbf{v}_j$ bileşimi aynı zamanda $\mathbf{k}_i$ vektörlerinin bir bileşimidir ve bağımsızlık bütün $b_j = 0$ olmasını zorunlu kılar.

*Sayım.* Birebir bir dönüşüm tanım kümesinin boyutunu korur, bunu `LinearMap.finrank_range_of_inj` söyler. `T.domRestrict C` dönüşümünün görüntü kümesi `LinearMap.range_domRestrict` ile `C.map T`'dir ve `hspan` ile bu, `T`'nin görüntüsüdür. Son olarak `omega`, doğal sayılardan oluşan `hdim` ve `hCdim` denklemlerini birleştirir.

@fig:fla-proof-outline içindeki resim ispatın yapısını bir ağaç olarak gösterir. İspat yaklaşık yirmi satırdır, yani A1'deki ispatın uzunluğundadır. A1'in her satırı Lean'de bir ya da iki adım oldu ve tek bir bakış değişikliği yapıldı: vektör listesinin yerine bir alt uzay kullanıldı.

::: figure fig:fla-proof-outline {fig=f4-fla-proof-outline width=1.0}
`rank_nullity` ispatı bir ağaç olarak. Kök, hedeftir. Son adımı `omega`, `hdim` ve `hCdim` sayımlarını kullanır. `hCdim` sayımı `hspan` (görüntüler gerer) ve `hinj` (görüntüler bağımsızdır) üzerine kuruludur. Her düğüm, adımının kullandığı Mathlib lemmalarını adlandırır. Renkler A1 ispatının üç parçasına karşılık gelir.
:::

İspat, Kısım 3.7'de açıklandığı gibi ispat çekirdeğinin üç aksiyomunu kullanır. `Classical.choice` aksiyomu tümleyenden gelir: Mathlib onu kurmak için bir taban seçer.

```lean
#print axioms rank_nullity
```

```text
'F4.rank_nullity' depends on axioms: [propext, Classical.choice, Quot.sound]
```

## Bölüm uzayıyla bir ispat

A2, Bölüm 2 bir uzayın bir alt uzaya göre $V/U$ bölüm uzayını kurar ve onun hakkında iki olguyu ispatlar. Birincisi @thm:quo-dimension ile verilen $\dim V/U + \dim U = \dim V$ boyut formülüdür. İkincisi @thm:quo-first-isomorphism ile verilen birinci izomorfizma teoremidir: $V/\ker T$, $T$'nin görüntüsüne izomorftur. Bu iki olguyla rank-sıfırlık teoremi kısa bir hesaptır ve @fig:fla-quotient-proof içindeki resim onun fikrini gösterir.

::: figure fig:fla-quotient-proof {fig=f4-fla-quotient-proof width=1.0}
Bölüm uzayıyla ispat. Solda: $\mathbf{v} + \ker T$ yan kümelerine, yani çekirdeğe paralel düzlemlere bölünmüş $V$. Ortada: her yan küme için bir nokta içeren $V \mathbin{/} \ker T$ bölüm uzayı. Sağda: $T$'nin görüntüsü. Bölüm dönüşümü her düzlemi tek bir noktaya götürür ve `LinearMap.quotKerEquivRange T`, bölüm uzayının noktalarını birebir olarak görüntü üzerine götürür.
:::

```lean
theorem rank_nullity' [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  have h1 := Submodule.finrank_quotient_add_finrank (LinearMap.ker T)
  have h2 := LinearEquiv.finrank_eq (LinearMap.quotKerEquivRange T)
  omega

end F4
```

`h1` hipotezi `LinearMap.ker T` alt uzayı için boyut formülüdür ve `h2`, izomorf uzayların aynı boyuta sahip olduğunu söyler. Mathlib bölüm uzayını, Kısım 8.6'daki bölüm tipleriyle `V ⧸ LinearMap.ker T` olarak yazar. `omega` taktiği iki denklemi ve hedefi üç bilinmeyen doğal sayıda doğrusal denklemler olarak görür ve onları çözer.

Kısa ispat bedava değildir. İşi A2'nin iki teoremine taşır ve A2 boyut formülünü, A1'in yaptığı gibi bir tabanın genişletilmesiyle ispatlar. Bir ispatın uzunluğu, altındaki kütüphaneye bağlıdır. Bir biçimselleştirme ispatlarını kütüphaneyi düşünerek seçer. Kütüphanede tabanlar olup bölüm uzayları yoksa A1'in ispatı doğru olandır.

## Mathlib'deki teorem

Mathlib teoremi `LinearMap.finrank_range_add_finrank_ker` adıyla içerir.

```lean
#check @LinearMap.finrank_range_add_finrank_ker
```

```text
@LinearMap.finrank_range_add_finrank_ker : ∀ {K : Type u_4} {V : Type u_5} [inst : Ring K] [HasRankNullity.{u_5, u_4} K]
  [StrongRankCondition K] [inst_3 : AddCommGroup V] [inst_4 : Module K V] {V₂ : Type u_6} [inst_5 : AddCommGroup V₂]
  [inst_6 : Module K V₂] [Module.Finite K V] (f : V →ₗ[K] V₂), finrank K ↥f.range + finrank K ↥f.ker = finrank K V
```

Üç fark göze çarpar. Toplamın sırası ters, önce rank gelir ve eşitliğin yönü de ters. Skalerler üzerindeki hipotez daha zayıftır: `HasRankNullity` ve `StrongRankCondition` sınıflarına sahip bir halka. Bunlar her cisimde ve bazı başka halkalarda geçerlidir. Sonlu boyut ise `Module.Finite` sınıfıdır ve bir cisim için `FiniteDimensional` ile aynıdır. Yani `omega` ya da `add_comm`, Mathlib'in teoremini bizimkine çevirir ve Mathlib'in teoremi daha çok durumu kapsar. Bir kitap önermesinin Mathlib'de genel bir biçimi varsa, Bölüm 11 tarzındaki bir Mathlib bağı bu biçimi gösterir.

::: check chk:fla-rank-nullity
1. İlk ispatta, A1'deki $T\mathbf{v}_j$ vektörlerinin görüntüyü gerdiği iddiasına hangi `have` karşılık gelir?
2. `rintro w ⟨v, rfl⟩` neden `LinearMap.range T ≤ C.map T` hedefinde işe yarar?
3. `omega` ilk ispatta `finrank K C` hakkında ne bilir? Bu neden yeterlidir?
:::
