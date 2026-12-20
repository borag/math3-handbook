---
title: Kitaptan Lean'e ve geri
source: content/F4-formal-mathematics/11-math3-lean/05-m3l-book.md
source_hash: "e6bf831a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım bağları iki yönde izler: kitaptaki bir önermeden onun Lean biçimine, `book.json` dosyasından da okuduğunuz PDF'ye.

## Bir önerme ve bağı

A1'in Markdown dosyasında doğrusal dönüşümler için rank-sıfırlık teoremi, bir etiketi olan bir bloktur ve başka bir şey değildir:

```markdown
::: theorem thm:rank-nullity-maps (Rank-nullity theorem)
Let $V$ be a vector space of finite dimension, and let $T \colon V \to W$ be linear. ...
:::
```

Sabitlenmiş sürümde `book.json` içinde `thm:rank-nullity-maps` etiketi, `Math3/A1/Ch06LinearMaps.lean` dosyasının 164 ile 172 arasındaki satırlarında bulunan `Math3.A1.finrank_eq_finrank_ker_add_finrank_range` teoremine aittir ve durumu `proved` olarak kayıtlıdır. Kitap derlendiğinde PDF, teoremin ardından küçük bir işaret ve bu adı basar. Biçimsel önermeler eki de onu listeler.

El kitabındaki `mhb check` aracı bağları metin tarafından denetler. Her tanım, teorem, önerme, lemma ve sonuç için `book.json` içinde bir bağ ya da `lean="none: ..."` biçiminde bir gerekçe gerekir. Eksik bir bağ bir uyarıdır, çünkü Lean kodu metni izler ve daha sonra gelebilir. Bildirimi `sorry` ya da başka bir aksiyom içeren bir bağ, okul ve lisans düzeylerinde bir hatadır. Bu cildin önermelerinin çoğu Lean'in kendisi hakkındadır, bu yüzden @def:m3l-tie ile gösterildiği gibi gerekçe taşırlar.

## Kitaptan Lean'e bir alıştırma

`lean=true` işaretli bir alıştırmanın üç biçimi vardır ve tek bir etiket bunları birleştirir. @fig:m3l-exercise-flow içindeki resim, A1'in `exr:eig-commuting` alıştırmasını izler.

::: figure fig:m3l-exercise-flow {fig=f4-m3l-exercise-flow width=1.0}
Tek bir alıştırma, üç yerde. Kitap onu sözcüklerle ifade eder. `Exercises` kütüphanesi onu etiketiyle birlikte `Prop` tipinde bir `def` olarak ve yanında `sorry` içeren bir taslakla verir. `Solutions` kütüphanesi aynı etiketle onu ispatlar. `book.json` içinde etiket için iki kayıt vardır: durumu `stated` olan bir alıştırma ve durumu `proved` olan bir çözüm.
:::

İşte sabitlenmiş sürümde denetlenen bir dosyada, küçük bir alıştırma için aynı örüntü. Önerme etiketi taşır. Etiketi olmayan taslak ise `sorry` içerir.

```lean
import Mathlib.Algebra.BigOperators.Intervals
import Mathlib.Tactic.Ring
import Math3.Core

namespace Math3.Exercises.F4

/-- **Exercise (sum of odd numbers).** The first `n` odd numbers add up to `n ^ 2`. -/
@[book "exr:m3l-odd-sum"]
def OddSum : Prop :=
  ∀ n : ℕ, ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2

end Math3.Exercises.F4
```

```text
/-- Replace `sorry` by your proof. -/
theorem oddSum : OddSum := by
  sorry
```

Çözüm başka bir kütüphanede ve başka bir ad alanında bulunur ve alıştırmanın etiketini taşır.

```lean
namespace Math3.Solutions.F4

@[book "exr:m3l-odd-sum"]
theorem oddSum : Math3.Exercises.F4.OddSum := by
  intro n
  induction n with
  | zero => simp
  | succ k ih => rw [Finset.sum_range_succ, ih]; ring

end Math3.Solutions.F4
```

`checkaxioms` taslağı kabul eder, çünkü taslak `Exercises` içindedir ve etiketi yoktur. Önerme ya da çözüm `sorry` kullansaydı onu reddederdi.

## Alıştırmalar üzerinde çalışmak

Bir cildin alıştırmalarını Lean'de yapmak için math3-lean'i klonlayın, derlenmiş Mathlib'i almak için `lake exe cache get` komutunu çalıştırın ve bir kez `lake build` çalıştırın. Sonra `Math3/Exercises/` içindeki bölüm dosyasını açın, bir `sorry` yerine kendi ispatınızı yazın ve `#print axioms` ile kontrol edin. Çözümler `Math3/Solutions/` içindedir. Birini ancak denedikten sonra okuyun.

## Bağlar ne kadar uzağa uzanıyor

@fig:m3l-coverage içindeki resim, kütüphanesi olan her cilt için metindeki biçimsel önermeleri ve sabitlenmiş sürümdeki bağlarını sayar.

::: figure fig:m3l-coverage {fig=f4-m3l-coverage width=1.0}
Sabitlenmiş sürümde kütüphanesi olan her cildin biçimsel önermeleri, durumlarına göre ayrılmış olarak: `book.json` içinde bağlı, `lean="none: ..."` gerekçesi taşıyan ya da henüz ikisi de olmayan. F1, A1, N1, S1, S11 ve S23'ün her önermesinin bir bağı ya da gerekçesi vardır. A2, N2 ve D1'in kütüphaneleri vardır ama henüz bağları yoktur ve P1, Bölüm 8'e kadar bağlanmıştır. Sayılar el kitabının Markdown dosyalarından ve onun `book.json` kopyasından gelir.
:::

Birinci yılın ciltleri, metinden sonra Lean kodunu yazan bir Lean izleyicisi tarafından, bölüm bölüm bağlanır ya da bağlanacaktır. Bu cilt de kütüphanesine aynı yolla kavuşacaktır.

::: check chk:m3l-book
1. `thm:rank-nullity-maps` etiketine hangi Lean bildirimi ve hangi dosya aittir?
2. `checkaxioms` neden taslağı kabul eder ama `sorry` içeren bir çözümü kabul etmez?
3. @fig:m3l-coverage içindeki resimde hangi ciltlerin ne bağlı ne de gerekçeli önermeleri vardır?
:::
