---
title: Tanımsal eşitlik
source: content/F4-formal-mathematics/02-terms-and-types/08-typ-defeq.md
source_hash: "8603f52d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean bazı eşitlikleri `rfl` ile ispatlar, bazıları için ise bir ispat gerekir. Aradaki çizgi, kolay ve zor olgular arasındaki çizgi değildir: `n + 0 = n` için `rfl` yeter, `0 + n = n` için yetmez. Bu kısım çizginin nereden geçtiğini ve nedenini anlatıyor.

## Hesaplamayla eşit

Lean, terimlerle birkaç kurala göre hesap yapar. `def` ile tanımlanan bir ad, tanımıyla değiştirilebilir. `a`'ya uygulanan `fun x => b` fonksiyonu, `x` yerine `a` konmuş `b` olur. Bir kurucuyla oluşturulmuş terime uygulanan özyineleyici, o kurucunun durumuna dönüşür. Bu kurallar iki terimi aynı terime getiriyorsa iki terim hesaplamayla eşittir.

::: definition def:typ-definitional-equality (Tanımsal eşitlik) {lean="none: a relation of the kernel, not a proposition of Lean"}
Hesaplama kuralları (bir tanımı açmak, bir `fun`'ı argümanına uygulamak, bir özyineleyiciyi bir kurucu üzerinde hesaplamak) iki terimi aynı terime getiriyorsa bu iki terim arasında **tanımsal eşitlik** (definitional equality) vardır. Çekirdek, tipleri denetlerken bu bağıntıya karar verir. `a` ve `b` tanımsal olarak eşitse `rfl : a = b` olur.
:::

@fig:typ-defeq-unfold, `2 + 2` için adımları gösteriyor. `ℕ` üzerindeki toplama, ikinci argüman üzerinden özyineleme ile tanımlanır: `m + 0 = m` ve `m + (n + 1) = (m + n) + 1`. Böylece `2 + 2` hesaplanınca `4` olur ve `rfl`, `2 + 2 = 4` eşitliğini ispatlar.

::: figure fig:typ-defeq-unfold {fig=f4-typ-defeq-unfold width=1.0}
`2 + 2` terimi adım adım hesaplanıyor. İkinci argüman olan `2`, `succ 1`'dir. Bu yüzden `succ` kuralı uygulanır ve `succ (2 + 1)` verir. Aynı kural `succ (succ (2 + 0))` verir, `0` kuralı da `succ (succ 2)` verir, bu da `4`'tür. Her adım bir hesaplama kuralıdır.
:::

```lean
example : 2 + 2 = 4 := rfl
example (n : ℕ) : n + 0 = n := rfl
example (n : ℕ) : n + 1 = Nat.succ n := rfl
example : (fun x : ℕ => x * x) 7 = 49 := rfl
```

İkinci satırda `n` bir değişkendir ve yine de `0` kuralı uygulanır, çünkü kural yalnızca ikinci argümana bakar. Aynı kural `0 + n` için işe yaramaz: ikinci argüman `n`'dir, bu ne `0`'dır ne de bir terimin `succ`'ı, bu yüzden hesaplama durur.

```text
example (n : ℕ) : 0 + n = n := rfl
```

Lean bu satırı bir hatayla reddeder.

```text
error: Type mismatch
  rfl
has type
  ?m.9 = ?m.9
but is expected to have type
  0 + n = n
```

`?m.9` terimi, Lean'in dolduramadığı bir boşluktur: hiçbir `a` terimi, `a = a` ifadesini hesaplamayla `0 + n = n` ile aynı yapmaz.

## Tümevarımla bir ispat

`0 + n = n` önermesi her `n` için doğrudur ama ispatı tümevarım ister: iki taraf `n`'nin her değeri için eşittir, ancak `n` bilinmezken hesaplamayla eşit değildir.

::: proposition prop:typ-zero-add (Solda sıfır)
Her `n : ℕ` için `0 + n = n`.
:::

::: proof
`n` üzerinde tümevarımla. `0` için `0 + 0 = 0` hesaplamayla doğrudur. `0 + k = k` ise `0 + (k + 1)` hesaplanınca `(0 + k) + 1` olur, bu da hipotezle `k + 1`'dir. Terim olarak bu, @sec:typ-recursion kısmındaki gibi `fun n => 0 + n = n` motifiyle `Nat.rec`'tir. Taktik ispatı olarak ise `induction`'dır.

```lean
theorem F4.zero_add (n : ℕ) : 0 + n = n :=
  Nat.rec (motive := fun n => 0 + n = n) rfl
    (fun _ ih => congrArg (· + 1) ih) n

theorem F4.zero_add' (n : ℕ) : 0 + n = n := by
  induction n with
  | zero => rfl
  | succ k ih => rw [Nat.add_succ, ih]
```
:::

::: lean prop:typ-zero-add
:::

Terim ispatının adımında `congrArg (· + 1) ih` terimi `0 + k + 1 = k + 1` tipindedir, hedef ise `0 + (k + 1) = k + 1`'dir. İki tip farklıdır ama tanımsal olarak eşittir, bu yüzden çekirdek terimi kabul eder. Bir ispat asistanının işinin büyük bölümü böyle denetimlere gider.

## İki tür eşitlik

Demek ki Lean'de iki eşitlik var. Tanımsal eşitlik, çekirdeğin hesaplamayla karar verdiği bir bağıntıdır. Onu hiçbir zaman ispatlamazsınız, kullanırsınız, çoğu zaman da görmeden. `a = b` eşitliği ise `Prop` içinde bir tip olan bir önermedir ve ispatları vardır: iki taraf tanımsal olarak eşitse `rfl`, değilse daha uzun bir ispat. Her tanımsal eşitlik önermenin bir ispatını verir ama önermenin, bir tanımsal eşitlikten gelmeyen ispatları da vardır.

Tanımın seçimi çizgiyi kaydırır. Toplama birinci argüman üzerinden özyinelemeyle tanımlanmış olsaydı `0 + n = n` için `rfl` yeterdi, `n + 0 = n` için ise tümevarım gerekirdi. Mathlib, ihtiyaç duyduğu eşitlikleri `Nat.zero_add` ve `Nat.add_zero` gibi lemmalar olarak yazar. Böylece bir ispat, böyle bir seçime bağlı kalmaz. Hesaplamalar için `rfl`, olgular için lemmalar kullanın.

## Hesaplamayla karar vermek

`#reduce` komutu hesaplamanın sonucunu gösterir. `decide` taktiği ise doğruluğu hesaplanabilen bir önermeyi ispatlar. Taktik, önerme için bir algoritma bulur, onu çekirdekte çalıştırır ve cevabın “doğru” olduğunu denetler.

```lean
#reduce (fun x : ℕ => x + 1) 2
#reduce fun n : ℕ => n + 0
example : 10 ∣ 100 := by decide
example : ∀ k < 5, k * k < 30 := by decide
```

```text
3
fun n => n
```

Bütün doğal sayılar hakkındaki bir önerme için böyle bir algoritma yoktur ve `decide` onu ispatlamaz. Bu, tümevarımın işidir. Bir hesaplama çekirdek için fazla uzun da olabilir. Lean'in çekirdeği sayı terimleriyle ikili düzende hesap yapar, bu yüzden `2 ^ 64` hızlıdır ama bin durumu kapsayan bir önermede `decide` yine de zamanı aşabilir. Bölüm 7, böyle işleri daha iyi yollarla yapan taktikleri gösteriyor.

::: check chk:typ-defeq
1. `rfl` şunlardan hangilerini ispatlar: `3 * 1 = 3`, `n : ℕ` için `1 * n = n`, `n : ℕ` için `n * 1 = n`? `ℕ` üzerindeki çarpma, ikinci argüman üzerinden özyinelemeyle tanımlanır: `m * 0 = 0` ve `m * (n + 1) = m * n + m`.
2. Önerme `n`'nin her değeri için doğru olduğu hâlde `rfl` neden `0 + n = n` eşitliğini ispatlamaz?
3. `decide`, `∀ n : ℕ, n + 0 = n` önermesini ispatlar mı? Neden?
:::
