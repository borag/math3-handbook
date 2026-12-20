---
title: Bir arama, adım adım
source: content/F4-formal-mathematics/06-lemma-search/06-srch-worked.md
source_hash: "29b6c736"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, tek bir aramayı önermeden son ispata kadar izler. Her adım ve sonucu, sunucunun verdiği biçimde gösterilir. Olgu, N1'deki @exr:elem-exp-inequalities alıştırmasından gelir: $x > -1$ ve $x \ne 0$ olan her gerçek $x$ için
$$
\ln(1 + x) < x .
$$
@fig:srch-worked içindeki resim adımları tek bir sırada gösteriyor.

::: figure fig:srch-worked {fig=f4-srch-worked width=1.0}
Bu kısımdaki aramanın adımları. İlk üçü başarısız olur: adın tahmini, hedef üzerinde `exact?` ve hedef için bir Loogle kalıbı. Dördüncü adım hedefi $\ln y < y - 1$ biçimine çevirir, sonra `exact?` Kısım 6.1'deki lemmayı bulur. `linarith` taktiği ispatı bitirir.
:::

## Adım 1: adı tahmin edin

Sonuç `Real.log (1 + x) < x` biçimindedir. Adlandırma kurallarına göre bu, `log`, `one_add`, `lt` ve `self` diye okunur, çünkü sağ taraf sol tarafın değişkenidir. İlk tahmin bu yüzden `Real.log_one_add_lt_self` olur.

```text
#check Real.log_one_add_lt_self
```

```text
error: Unknown constant `Real.log_one_add_lt_self`
```

## Adım 2: exact?

```text
example (x : ℝ) (hx : -1 < x) (h0 : x ≠ 0) : Real.log (1 + x) < x := by exact?
```

```text
error: `exact?` could not close the goal. Try `apply?` to see partial suggestions.
```

## Adım 3: bir kalıp

Loogle'da `⊢ Real.log (1 + _) < _` sorgusu, sabitlerini kullanan 27 bildirimin hiçbirini bulamadı. Daha gevşek olan `Real.log (1 + _)` sorgusu 15 lemma buldu. Bunlardan biri, $x > -1$ için $\ln(1 + x) \le x$ ifadesini veren `Real.log_one_add_le_self` lemmasıdır. Ama bu, kesin olmayan eşitsizliktir ve sabitlenmiş sürümde `#check` `Unknown constant` bildirir: Kısım 6.3'ün uyardığı gibi lemma, sabitlenmiş sürümden daha yenidir. Yani üç aramanın hiçbiri, yazıldığı biçimiyle hedef için bir lemma bulamadı.

## Adım 4: hedefi değiştirin

Kısım 6.1, $\ln y < y - 1$ için lemmayı bulmuştu ve bu aynı olgudur. $y = 1 + x$ alınırsa $x > -1$ ve $x \ne 0$ hipotezleri $y > 0$ ve $y \ne 1$ olur, sonuç da $\ln(1 + x) < (1 + x) - 1 = x$ olur.

O hâlde `exact?` neden bulamadı? Lemmanın sonucu `Real.log ?y < ?y - 1` biçimindedir. Bunu `Real.log (1 + x) < x` ile birleştirmek için arama `?y` yerine `1 + x` koyar, sonra `1 + x - 1` terimini `x` terimine eşitlemesi gerekir. Bu iki terim gerçek sayılar olarak eşittir ama aynı terim değildir ve birleştirme gerçek sayılar üzerinde cebir yapmaz. Bir arama yalnızca kütüphanenin biçimindeki bir hedef için lemma bulur. Öyleyse hedefi bu biçime getirin ve $y$ için hipotezleri bağlama koyun:

```lean
example (x : ℝ) (hx : -1 < x) (h0 : x ≠ 0) : Real.log (1 + x) < 1 + x - 1 := by
  have h1 : 0 < 1 + x := by linarith
  have h2 : 1 + x ≠ 1 := by
    intro h
    apply h0
    linarith
  exact?
```

```text
Try this:
  [apply] exact Real.log_lt_sub_one_of_pos h1 h2
```

## Adım 5: ispat

Geri kalanı aritmetiktir. Lemma $\ln(1 + x) < 1 + x - 1$ verir ve `linarith` bunu $\ln(1 + x) < x$ biçimine çevirir.

```lean
theorem F4.log_one_add_lt_self {x : ℝ} (hx : -1 < x) (h0 : x ≠ 0) :
    Real.log (1 + x) < x := by
  have h1 : 0 < 1 + x := by linarith
  have h2 : 1 + x ≠ 1 := by
    intro h
    apply h0
    linarith
  have h3 := Real.log_lt_sub_one_of_pos h1 h2
  linarith
```

İki `have` adımı lemmanın hipotezlerini ispatlar ve ikisini de `linarith` bitirir. Teoremin adı Adım 1'deki addır ve teorem `F4` ad alanındadır, çünkü sabitlenmiş sürümde Mathlib'de yoktur.

## Aramanın öğrettiği

Maliyeti sayın. Başarısız üç adım birlikte bir dakikadan az sürdü ve Adım 4 tek bir fikir gerektirdi: $y = 1 + x$ yerine koyma. Olağan durum budur. Kütüphanede bir olgunun temiz biçimi vardır, burada $\ln y < y - 1$. Hedefte ise bir yerine koymayla ya da cebirsel bir özdeşlikle kaydırılmış bir biçim vardır. Arama bu kaymanın ötesini görmez. Siz görürsünüz, sonra gerisini arama yapar.

N1 aynı olguyu, iki tarafın logaritmasını alarak $e^x > 1 + x$ eşitsizliğinden ispatlamıştı. @exr:srch-worked-exp, bu yolu Lean'de `Real.add_one_lt_exp` ile izlemenizi ister.

::: check chk:srch-worked
1. `exact?` neden `Real.log (1 + x) < x` hedefinde başarısız oldu ama `Real.log (1 + x) < 1 + x - 1` hedefinde başarılı oldu?
2. Adım 5'in sonunda `linarith` hedefi kapatmak için neyi kullanır?
3. Loogle'ın daha yeni Mathlib sürümünde `Real.log_one_add_le_self` vardır. Bu lemma bu kısmın hedefini neden ispatlamaz?
:::
