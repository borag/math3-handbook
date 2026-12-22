---
title: exact?, apply? ve rw?
source: content/F4-formal-mathematics/06-lemma-search/02-srch-library-search.md
source_hash: "4fec6d65"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tahmin başarısız olduğunda aramayı Lean'e bırakın. `exact?`, `apply?` ve `rw?` taktikleri kütüphanenin bildirimlerini birbiri ardına hedefe karşı dener. Bu kısım, bu taktiklerin neyi aradığını, ne yazdırdığını ve neye mal olduğunu anlatır.

## exact? ne yazdırır

Bir ispatın bir adımının yerine `exact?` yazın. İşte dört hedef. İlk üçü, bu kitabın sunucusunda şu cevapları verir.

```lean
example (a b c : ℝ) (h : a ≤ b) : a + c ≤ b + c := by exact?
example (p : ℕ) (hp : p.Prime) (h2 : p ≠ 2) : Odd p := by exact?
example (x : ℝ) (hx : 0 < x) (h1 : x ≠ 1) : Real.log x < x - 1 := by exact?
```

```text
Try this:
  [apply] exact add_le_add_left h c
Try this:
  [apply] exact Nat.Prime.odd_of_ne_two hp h2
Try this:
  [apply] exact Real.log_lt_sub_one_of_pos hx h1
```

Dördüncü hedef bir cevap ve bir uyarı verir:

```text
example (n : ℕ) (h : 2 ≤ n) : n < 2 ^ n := by exact?
```

```text
Try this:
  [apply] exact Nat.lt_two_pow_self
warning: Variable name `h` is not explicitly referenced.
```

@fig:srch-exact-output içindeki resim ilk cevabı editörün gösterdiği biçimde gösterir. Her cevap ispatın bir satırıdır. Ona tıklayın ya da onu `exact?` yerine kopyalayın. Son cevap `h` hipotezini kullanmaz: arama daha güçlü bir lemma, her $n$ için $n < 2^n$ eşitsizliğini buldu ve kullanılmayan değişkenler için olan linter bu yüzden `h`'ye gerek olmadığı uyarısını verir.

::: figure fig:srch-exact-output {fig=f4-srch-exact-output width=0.9}
`exact?` sonrasında editör ve infoview. Hedef, imlecin altında infoview içindedir. `Try this:` iletisinin ardından aramanın bulduğu ispat satırı gelir ve `[apply]` üzerine tıklamak bu satırı dosyada `exact?` yerine koyar.
:::

::: definition def:srch-library-search (Kütüphane araması) {lean="none: a procedure of the elaborator, not a declaration"}
$\Gamma$ hipotezleriyle bir $G$ hedefi için yapılan **kütüphane araması** (library search), kapsamdaki ve tipi $\forall x_1 \ldots x_n, C$ biçiminde olan her $c$ bildirimini dener. $x_i$ değişkenlerini bilinmeyenlerle değiştirir ve $C$ ile $G$'yi birleştirmeye çalışır. Bu başarılı olursa $c$'nin geriye kalan her hipotezini $\Gamma$'dan kapatmaya çalışır. `exact?` taktiği, tek bir bildirim hepsini kapattığında başarılı olur. `apply?` ise sonucu $G$ ile birleşen bildirimleri listeler.
:::

## Arama nasıl çalışır

Mathlib'in 270 000 teoreminin hepsini, her seferinde tam bir birleştirmeyle tek tek denemek saatler alırdı. Lean kaynağındaki arama [@lean2026librarysearch] bunu üç adımda yapar.

1. **Dizin.** Bir süreçteki ilk çağrıda arama, içe aktarılan her bildirimin sonucunu okur ve sonucun baş sembollerine göre dizinlenmiş bir ağaca koyar. Bu ağaç bir ayrım ağacıdır (discrimination tree). `↔` içeren bir lemma ağaca üç kez girer: bir kez olduğu gibi, bir kez de her yön için. Kullanımdan kaldırılmış adlar dışarıda bırakılır.
2. **Adaylar.** Hedefin baş sembolleri, ağaçtan sonucu eşleşebilecek bildirimleri seçer. `a + c ≤ b + c` için bunlar, sonucu `_ + _ ≤ _ + _`, `_ ≤ _` ve birkaç başka biçimde olan lemmalardır. Bunlar yüz binlerce değil, yüzlerce olur.
3. **Deneme.** Arama her aday için, @fig:srch-unify içindeki gibi sonucu hedefle birleştirir. Yeni hedefler lemmanın hipotezleridir. Arama bunları bağlamdan kapatır; bunun için lemmaları 6 derinliğe kadar yine uygular. Hedefi iki tarafının yeri değiştirilmiş biçimde de dener.

::: figure fig:srch-unify {fig=f4-srch-unify width=1.0}
`add_le_add_left` lemmasının sonucunun `a + c ≤ b + c` hedefiyle birleştirilmesi. Lemmanın `?b`, `?c` ve `?a` bilinmeyenleri, hedefin `a`, `b` ve `c` değerlerini alır. Lemmanın hipotezi yeni hedef olan `a ≤ b` olur ve `h` hipotezi onu kapatır.
:::

Bu adımlar, `exact?` taktiğinin neyi yapıp neyi yapamayacağını açıklar. Sonucu, bilinmeyenlerin değerleri farkıyla hedefin kendisi olan bir lemma bulur. Aynı ağırlıktaki iki lemmayı bir araya getirmez, hedefi yeniden yazmaz ve bölmez. Bu yüzden iki adım gerektiren bir hedefte başarısız olur:

```text
example (a b : ℕ) (h : a < b) : a ^ 2 + 1 < b ^ 2 + 1 := by exact?
```

```text
error: `exact?` could not close the goal. Try `apply?` to see partial suggestions.
```

`exact? using h` ile arama yalnızca `h`'yi kullanan cevapları tutar. Bu, daha güçlü bir lemma hedefi istemediğiniz bir yolla kapattığında işe yarar.

## apply? ve rw?

`apply?` taktiği, 3. adımın adaylarından hedefle birleşenleri, hipotezleri açık kalsa bile yazdırır. Yukarıdaki hedefte sunucuda 388 öneri yazdırdı. İlk ikisi şunlardı:

```text
Try this:
  [apply] refine Nat.add_lt_add ?_ ?_
  -- Remaining subgoals:
  -- ⊢ a ^ 2 < b ^ 2
  -- ⊢ 1 < 1
Try this:
  [apply] refine Nat.add_lt_add_right ?_ 1
  -- Remaining subgoals:
  -- ⊢ a ^ 2 < b ^ 2
```

İlk öneri, yanlış olan `1 < 1` hedefini bırakır. Arama, yeni hedeflerin ispatlanıp ispatlanamayacağını denetlemez. Her önerinin geriye kalan hedeflerini okuyun ve hedefleri doğru ve daha kolay olan birini seçin. İkincisi iyidir; ardından `Nat.pow_lt_pow_left h two_ne_zero`, `a ^ 2 < b ^ 2` hedefini kapatır.

`rw?` taktiği, sol ya da sağ tarafı hedefte geçen bir denklemi ya da `↔` önermesini arar ve yeniden yazımları, her birinden sonraki hedefle birlikte yazdırır.

```lean
example (a b : ℕ) : a * (b + 1) = a * b + a := by rw?
```

```text
Try this:
  [apply] rw [Nat.mul_add_one]
  -- no goals
```

Ancak `rw?` hedefin her alt terimini dener, `1` sayısı gibi küçük olanını da. `Real.log (1 + x) = Real.log (x + 1)` hedefinde ilk cevaplar `rw [Real.ext_cauchy_iff]` (iki tarafı Cauchy dizilerine çevirir) ve `rw [MonCat.one_of]` (`1`'i kategori teorisinden bir sabitle yeniden yazar) oldu. Gereken adım, `rw [add_comm]`, bunların hepsinden kısadır. Arama bütün adları dener. Hangisinin doğal olduğunu bilmez.

## Cevap neden güvenlidir

Arama çekirdeğin dışında bir program olarak çalışır ve sezgisel yöntemler ile bir zaman sınırı kullanır. Bu, ispatı daha az güvenli yapmaz.

::: proposition prop:srch-exact-question (Aramaya güvenmek gerekmez) {lean="none: a statement about the tactic, not about a mathematical object"}
`exact?` bir hedefi kapatırsa, kurduğu ispat terimi hedef tipinin bir terimidir ve çekirdek onu öbür terimleri denetlediği gibi denetler. Aramanın yanlış bir cevabı çekirdek tarafından reddedilir.
:::

::: proof
Arama, bir $c$ bildiriminden ve argümanları için $t_i$ terimlerinden $c\,t_1 \ldots t_n$ terimini kurar, sonra `exact` taktiğinin yaptığı gibi bunu hedefe atar. Bildirimin sonunda çekirdek bütün terimi belirtilen tipe karşı denetler (@def:tac-proof-kernel). Arama, bir terim öneren bir programdır. Terimin denetimini değiştiremez.
:::

Yani aramadaki bir hata, aramayı yalnızca başarısız ya da yavaş yapabilir. Saklanacak olanın yazdırılan satır olmasının nedeni de budur: bu satır, aramaya hiç bağlı olmayan bir ispattır.

## Aramanın maliyeti

Bir süreçteki ilk `exact?`, 1. adımın dizinini kurar ve süresi içe aktarılan bildirim sayısıyla artar. @fig:srch-cost içindeki resim, `ℕ` üzerinde `a + c ≤ b + c` hedefi için sunucudaki süreyi, altı farklı büyüklükte içe aktarmayla verir.

::: figure fig:srch-cost {fig=f4-srch-cost width=0.85}
Sunucuda bir dosyayı kontrol etme süresi, dosyanın içe aktardığı modül sayısına karşı. İçi boş noktalar: yalnızca içe aktarmayı içeren dosya. Dolu noktalar: aynı dosya, `a + c ≤ b + c` üzerinde bir `exact?` ile. Her nokta, iki çalıştırmadan hızlı olanıdır.
:::

`import Mathlib.Order.Basic` ile, yani 1509 modülle, arama 6 saniye süren bir dosyaya 5 saniye ekledi. `import Mathlib` ile, yani 11 125 modülle, 25 saniyeye 73 saniye ekledi. Sunucu aynı anda başka işler de çalıştırdı, bu yüzden aynı dosyanın iki çalıştırmasından birinin süresi ötekinin iki katına kadar çıkabilir; ama eğilim açıktır. Aynı dosyadaki sonraki bir arama, ilkinin ağacını kullanır. Çalıştırmalarımızda 0.08 ile 2.6 saniye arasında sürdü (@exr:srch-time-imports).

Bitmiş bir dosyada `exact?` bırakmayın. Yazdırdığı satırı kontrol etmek hiç zaman almaz ve bu satır kütüphane büyüdüğünde değişmez.

::: check chk:srch-library-search
1. `2 ≤ n` hipoteziyle `n < 2 ^ n` hedefi için `exact?` neden `Nat.lt_two_pow_self` lemmasını bulur?
2. `apply?`, geriye `1 < 1` hedefini bırakan bir lemma öneriyor. Bu, `apply?` taktiğinin neyi denetlediği hakkında size ne söylüyor?
3. Bir arkadaşınız, `exact?` sezgisel yöntemler kullandığı için ispatlarının daha az güvenilir olduğunu söylüyor. @prop:srch-exact-question ile cevap verin.
:::
