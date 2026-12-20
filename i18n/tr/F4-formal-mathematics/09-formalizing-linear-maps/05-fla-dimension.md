---
title: Boyut
source: content/F4-formal-mathematics/09-formalizing-linear-maps/05-fla-dimension.md
source_hash: "eaf6b34e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rank-sıfırlık teoremi boyutları sayar. A1, boyutu Bölüm 5'te kurar: bağımsız listeler, tabanlar, değiştirme lemması ve bir uzayın bütün tabanlarının aynı uzunlukta olduğunu söyleyen teorem. Bu kısım, bölümün bunların hepsini neden Mathlib'den aldığını açıklar, kullandığı adları gösterir ve bir dönüşümün rankını ve sıfırlığını tanımlar.

## Neden onu alıyoruz

A1, Bölüm 5'in bir biçimselleştirmesi başlı başına bir projedir. Merkezî ispatı, yani iki tabanın aynı uzunlukta olduğunu gösteren ispat; değiştirme lemmasına, vektörlerin sonlu listelerine ve bunların doğrusal bileşimlerine, ayrıca uzunluk üzerine tümevarıma ihtiyaç duyar. Bunların her biri birkaç sayfalık Lean kodudur. Bölüm 6'nın bir biçimselleştirmesi bunların hepsini beklemek zorunda kalırdı ve hiçbiri doğrusal dönüşümlerle ilgili değildir. Mathlib'in her boyuttaki vektör uzayları için ve cisim olmayan halkalar üzerinde de eksiksiz bir teorisi vardır. Bu yüzden onu kullanır ve dikkatimizi Bölüm 6'da tutarız. Bu, yine Kısım 9.1'deki kuraldır: kullandığımızı alırız.

Bedeli, adları öğrenmek zorunda olmamızdır. Bölümü dört ad taşır.

- `Module.Basis ι K V`, `V` uzayının `ι` tipiyle indekslenen tabanlarının tipidir. Bir `b` tabanı `ι`'dan `V`'ye bir fonksiyondur, yani `b i` bir vektördür. `repr` alanı, bir vektörün tabandaki koordinatlarını verir.
- `FiniteDimensional K V` bir sınıftır ve `V`'nin sonlu bir germe kümesi olduğunu söyler.
- `Module.finrank K V : ℕ`, `V` sonlu boyutluysa `V`'nin boyutudur, değilse `0`'dır. @pit:fla-missing-hypothesis bu anlamsız değerin tehlikesini göstermişti.
- `Submodule K V`, Kısım 9.3'teki gibi alt uzayların tipidir. Kısım 8.5'in açıkladığı gibi bir `S` alt uzayı `↥S` tipine dönüşür ve `Module.finrank K S` onun boyutudur.

İşte bunlardan ikisi iş başında. `Pi.basisFun K (Fin n)`, `Kⁿ` uzayının standart tabanıdır ve `Module.finrank_fin_fun`, `Kⁿ` uzayının boyutunun `n` olduğunu söyler.

```lean
open Module

example : finrank ℝ (Fin 3 → ℝ) = 3 := Module.finrank_fin_fun ℝ

example : Pi.basisFun ℝ (Fin 3) 1 = ![0, 1, 0] := by
  ext i
  fin_cases i <;> simp
```

Tabanı olan bir uzayın boyutu, taban vektörlerinin sayısıdır. Mathlib'de bu, `Module.finrank_eq_card_basis` lemmasıdır. Bu lemma, A1'in @def:dimension tanımını ve tanımı sağlam yapan teoremi birlikte biçimselleştirir.

## Rank ve sıfırlık

`finrank` ile A1'in iki sayısı, yani @def:rank-of-map ve @def:nullity, birer satırdır. İkisi de `noncomputable` işaretlidir, çünkü Mathlib `finrank`'i hesaplanamayan kardinal sayılar üzerinden tanımlar.

```lean
open Module

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

namespace F4

noncomputable def rankOf (T : V →ₗ[K] W) : ℕ := finrank K (LinearMap.range T)

noncomputable def nullity (T : V →ₗ[K] W) : ℕ := finrank K (LinearMap.ker T)

end F4
```

Kısım 9.3'teki `T3` dönüşümü için sıfırlık $2$, rank $1$'dir.

## Bir tabanın genişletilmesi

A1'deki rank-sıfırlık teoreminin ispatı, çekirdeğin bir $\mathbf{k}_1, \dots, \mathbf{k}_q$ tabanıyla başlar ve onu @thm:basis-exists ile $V$'nin bir $\mathbf{k}_1, \dots, \mathbf{k}_q, \mathbf{v}_1, \dots, \mathbf{v}_r$ tabanına genişletir. Mathlib bu genişletmeyi `Module.Basis.extend` olarak, fonksiyon olarak verilen bir liste için de `Module.Basis.sumExtend` olarak sunar. @fig:fla-basis-extension içindeki resim bunu `T3` için gösterir: çekirdek, $\mathbf{k}_1 = (1, -1, 0)$ ve $\mathbf{k}_2 = (0, 0, 1)$ tabanına sahip bir düzlemdir ve tek bir yeni $\mathbf{v}_1 = (1, 0, 0)$ vektörü bir $\mathbb{R}^3$ tabanını tamamlar.

::: figure fig:fla-basis-extension {fig=f4-fla-basis-extension width=0.8}
Kısım 9.3'teki `T3` dönüşümü için bir tabanın genişletilmesi. Çekirdek, $\mathbf{k}_1 = (1, -1, 0)$ ve $\mathbf{k}_2 = (0, 0, 1)$ tabanına sahip $x + y = 0$ düzlemidir. Yeni $\mathbf{v}_1 = (1, 0, 0)$ vektörü düzlemin dışındadır ve üç vektör $\mathbb{R}^3$ için bir taban oluşturur. $\mathbf{v}_1$ ile gerilen $C$ doğrusu düzlemle yalnızca $\mathbf{0}$'da kesişir ve düzlem ile doğru birlikte $\mathbb{R}^3$'ü gerer.
:::

Yeni vektörler bir $C$ alt uzayını, yani resimdeki doğruyu gerer. Bu alt uzayın iki özelliği vardır: $C$ çekirdekle yalnızca $\mathbf{0}$'da kesişir ve çekirdek ile $C$ birlikte $V$'yi gerer. Böyle bir alt uzaya çekirdeğin bir tümleyeni denir. Lean'de $\mathbf{v}_j$ vektörleriyle çalışmaktansa $C$ alt uzayıyla çalışmak çoğu zaman daha kolaydır, çünkü bir alt uzay indeks taşımaz. Mathlib bir tümleyenin varlığını şöyle ifade eder.

```lean
#check @Submodule.exists_isCompl
```

```text
@Submodule.exists_isCompl : ∀ {K : Type u_4} {V : Type u_5} [inst : DivisionRing K] [inst_1 : AddCommGroup V]
  [inst_2 : Module K V] (p : Submodule K V), ∃ q, IsCompl p q
```

`IsCompl p q` önermesi kafes teorisinden gelir. `p ⊓ q = ⊥` ve `p ⊔ q = ⊤` olduğunu söyler: iki alt uzayın kesişimi $\{\mathbf{0}\}$ alt uzayıdır ve toplamları bütün uzaydır. Bunlar $C$'nin iki özelliğidir. Mathlib, `Submodule.exists_isCompl` lemmasını `p`'nin `V` içine gömülmesinin bir sol tersiyle ispatlar ve bu sol tersi bir tabanın genişletilmesiyle kurar. Yani A1'in ispatı ile bir sonraki kısmın ispatı aynı olguya dayanır. Bir alt uzayın ve bir tümleyenin boyutları toplanır:

```lean
#check @Submodule.finrank_add_eq_of_isCompl
```

```text
@Submodule.finrank_add_eq_of_isCompl : ∀ {K : Type u_4} {V : Type u_5} [inst : DivisionRing K] [inst_1 : AddCommGroup V]
  [inst_2 : Module K V] [FiniteDimensional K V] {U W : Submodule K V},
  IsCompl U W → finrank K ↥U + finrank K ↥W = finrank K V
```

Bu, A1'in ispatındaki $\dim V = q + r$ sayımıdır: $V$'nin tabanında çekirdeğin $q$ vektörü ve $C$'nin $r$ vektörü vardır.

İki lemma da `Field` değil `DivisionRing` ister. Bölme halkası, $ab = ba$ yasası olmayan bir cisimdir. Mathlib her lemmayı ispatının ihtiyaç duyduğu en zayıf hipotezlerle ifade eder ve bir cisim bir bölme halkası olduğu için lemmalar bizim `K`'mize uygulanır. Bölüm 4, tip sınıfı örneği aramasının cisimden bölme halkasını nasıl bulduğunu açıkladı.

::: check chk:fla-dimension
1. `Module.finrank ℝ (ℕ → ℝ)` kaçtır ve neden?
2. `T3` dönüşümünün çekirdeği için $(1, 0, 0)$ noktasından geçen doğrudan başka bir tümleyen verin.
3. Bir `DivisionRing` hakkındaki bir lemma neden bir `Field` için kullanılabilir?
:::
