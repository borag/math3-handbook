---
title: simp
source: content/F4-formal-mathematics/07-automation/01-auto-simp.md
source_hash: "bcf1c50e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

`simp` taktiği en çok kullanacağınız taktiktir. Hedefi birçok lemmayla aynı anda, hiçbir lemma uygulanamaz olana kadar tekrar tekrar yeniden yazar. Bu kısım `simp`'in hangi lemmaları kullandığını, neyi hesapladığını ve nasıl ters gidebileceğini anlatır.

## Hiçbir şey değişmeyene kadar yeniden yazmak

Bölüm 3'te `rw [h]` kullandık: `h` denkleminin sol tarafını hedefte bulur ve bir kez sağ tarafla değiştirir. `simp` aynı işi geniş bir lemma kümesiyle yapar ve tek adımda durmaz. İşte doğal sayılar üzerinde bir hedef:

```lean
example (a b : ℕ) : (a + 0) * 1 + 0 * b = a := by simp?
```

Soru işareti, `simp`'ten kullandığı lemmaları yazdırmasını ister:

```text
Try this:
  [apply] simp only [add_zero, mul_one, zero_mul]
```

@fig:auto-simp-rewrite adımları gösteriyor. `simp` ifadeyi içten dışa doğru gezer. `a + 0` ifadesini `add_zero` ile `a` olarak, sonra `a * 1` ifadesini `mul_one` ile `a` olarak, sonra `0 * b` ifadesini `zero_mul` ile `0` olarak, sonra da yeni ortaya çıkan `a + 0` ifadesini yine `add_zero` ile `a` olarak yeniden yazar. Hedef artık `a = a` olur. `simp` bunu `True` olarak yeniden yazar ve hedefi kapatır.

::: figure fig:auto-simp-rewrite {fig=f4-auto-simp-rewrite width=0.6}
`(a + 0) * 1 + 0 * b = a` üzerinde `simp`'in adımları. Her ok bir yeniden yazmadır ve lemmasıyla etiketlenmiştir. Yeniden yazılan kısım renklidir. Son adım, iki yanı eşit olan bir denklemi `True` yapar ve hedef kapanır.
:::

Lemmalar, Mathlib'in giderek kurduğu bir kümeden gelir: `@[simp]` özniteliğiyle işaretlenen bir lemma bu kümeye katılır.

::: definition def:auto-simp-set (Simp kümesi) {lean="none: a table of the elaborator, not a mathematical object"}
`simp`'in hiçbir liste verilmediğinde kullandığı lemmalar kümesine **simp kümesi** (simp set) denir. Her lemma bir `l = r` denklemi ya da bir `P ↔ Q` denkliğidir ve `simp` onu soldan sağa kullanır. İfadesi denklem olmayan bir `P` önermesi olan lemma, `P = True` olarak kullanılır. Bir lemma, `@[simp]` özniteliğiyle bildirildiğinde simp kümesine katılır.
:::

::: definition def:auto-normal-form (Normal biçim) {lean="none: a property of an expression with respect to a set of rules"}
$R$ bir yeniden yazma kuralları kümesi olsun. Bir ifadenin hiçbir parçasına $R$'nin hiçbir kuralı uygulanamıyorsa, ifade $R$ için **normal biçim**dedir (normal form). Bir $e$ ifadesinin normal biçimi, $e$'nin sonlu sayıda adımda yeniden yazılarak ulaştığı, normal biçimdeki bir ifadedir.
:::

Yani `simp`, mümkünse hedefin simp kümesi için bir normal biçimini hesaplar. Hedef `True` olduğunda hedef kapanır. Bir denklemin iki yanı aynı normal biçimi aldığında denklem de `True` olur. Hedef değişir ama `True` olmazsa `simp` yeni hedefi size bırakır. Hiçbir şey değişmezse `simp`, `simp made no progress` hatasıyla başarısız olur.

Her yeniden yazma bir ispatla gelir: doğru yere uygulanmış lemma. `simp` bu ispatları hedefin tek bir ispat terimi içinde birleştirir ve çekirdek bu terimi denetler. Dolayısıyla `simp` ile yapılan bir ispat, Kısım 6.2'deki nedenle, `rw` ile yapılan bir ispat kadar güvenlidir.

## simp'in geride bıraktığı

`simp` çoğu zaman bir hedefi kapatmadan değiştirir. Burada simp kümesi $a + 1 \le b + 1$ ifadesini $a \le b$ haline getirir ama hipotezlere bakmaz:

```lean
example (a b : ℕ) (h : a ≤ b) : a + 1 ≤ b + 1 := by
  simp only [add_le_add_iff_right]
  exact h
```

`simp`'in `h`'yi kullanmasını sağlamanın üç yolu vardır. Onu kural olarak verirsiniz, `simp [h]`, ve `simp` `a ≤ b` ifadesini `True` olarak yeniden yazar. Ya da hedefi ve `h`'yi aynı biçimde sadeleştirip sonra hedefi `h` ile kapatan `simpa using h` yazarsınız. Ya da `h`'nin kendisini `simp at h` ile sadeleştirirsiniz. Son biçim, bir hipotezin içeriği doğru ama biçimi kötü olduğunda yaygındır:

```lean
example (x : ℝ) (h : 2 * x + 0 = 6 * 1) : x = 3 := by
  simp only [add_zero, mul_one] at h
  linarith
```

Simp kümesindeki bazı lemmaların hipotezleri vardır. O zaman `simp`, lemmayı yalnızca hipotezlerini, yine sadeleştirerek, ispatlayabildiğinde kullanır. Gerçek sayılar üzerinde $x / x = 1$ için `simp`'in $x \ne 0$ bilgisine ihtiyacı vardır. `simp [hx]` ile hedef kapanır. Yalın `simp` ile Lean geriye kalan hedefi gösterir:

```text
x : ℝ
⊢ ¬x = 0
```

## simp only ve simp?

Mathlib'in simp kümesi binlerce lemma içerir ve her hafta büyür. `simp` ile yapılan ve bugün çalışan bir ispat, Mathlib'in bir güncellemesinden sonra, yeni bir lemma hedefi başka bir biçime yeniden yazdığında bozulabilir. `simp only [add_zero, mul_one, zero_mul]` ile yapılan bir ispat yalnızca listelenen lemmaları kullanır, bu yüzden simp kümesine bağlı değildir. Ayrıca daha hızlıdır.

Genel çalışma yolu şudur. `simp` yazın ve hedefi kapattığını görün. Sonra `simp?` yazın ve çağrıyı yazdırdığı satırla değiştirin. Yalın `simp`'i yalnızca hedefi kapattığı bir ispat dalının sonunda kullanın. Kısım 7.6 bu noktaya geri dönecek.

## Kendi simp lemmalarınız

Bir lemmanın sağ tarafı sol tarafından daha basitse, böylece her yeniden yazma hedefi bir normal biçime yaklaştırıyorsa, o lemma iyi bir simp lemmasıdır. Burada bir tanıma, onu açan bir lemma veriliyor:

```lean
def F4.double (n : ℕ) : ℕ := n + n

@[simp] theorem F4.double_eq (n : ℕ) : F4.double n = 2 * n := by
  unfold F4.double
  omega

example (n : ℕ) : F4.double n + F4.double 0 = 2 * n := by
  simp only [F4.double_eq, mul_zero, add_zero]
```

Son satırda `simp?` kullanınca Lean tam olarak `simp only [F4.double_eq, mul_zero, add_zero]` satırını yazdırdı. Mathlib, simp normal biçimi dediği bir kurala uyar. Her kavram için bir biçimi normal biçim olarak seçer ve simp lemmaları diğer biçimleri ona yeniden yazar. Örneğin `¬ (a = b)` normal biçimdir ve `a ≠ b` ona yeniden yazılır. Yukarıdaki hedefin `¬x = 0` olarak yazdırılmasının nedeni budur.

## Döngüler

Bir kurallar kümesi sonsuza kadar yeniden yazabilir. İşte ileri geri yeniden yazan iki lemma:

```lean
def F4.f (n : ℕ) : ℕ := n
def F4.g (n : ℕ) : ℕ := n
theorem F4.f_eq (n : ℕ) : F4.f n = F4.g n := rfl
theorem F4.g_eq (n : ℕ) : F4.g n = F4.f n := rfl
```

İki lemma da doğrudur ama birlikte normal biçimleri yoktur: `F4.f n` ifadesi `F4.g n` olur, o da yeniden `F4.f n` olur (@fig:auto-simp-loop). `F4.f n = n` hedefi üzerinde `simp [F4.f_eq, F4.g_eq]` çağrısı iki uyarı ve bir hata verir:

```text
warning: Possibly looping simp theorem: `F4.f_eq`

Note: Possibly caused by: `F4.g_eq`

Hint: You can disable a simp theorem from the default simp set by passing `- theoremName` to `simp`.
error: Tactic `simp` failed with a nested error:
maximum recursion depth has been reached
use `set_option maxRecDepth <num>` to increase limit
use `set_option diagnostics true` to get diagnostic information
```

(`F4.g_eq` için uyarı, adlar yer değiştirmiş olarak aynıdır.) Çare, tek bir yönü tutmaktır. Normal olmasını istediğiniz biçimi seçin ve yalnızca ona yeniden yazan lemmayı verin. İki yönü de asla `@[simp]` ile işaretlemeyin. Döngüye simp kümesindeki bir lemma yol açıyorsa, onu tek bir çağrıdan `simp [-F4.g_eq]` ile çıkarın.

::: figure fig:auto-simp-loop {fig=f4-auto-simp-loop width=0.7}
İleri geri yeniden yazan iki lemma. Her lemmanın tek başına bir normal biçimi vardır ama birlikte bir döngü oluştururlar ve `simp` özyineleme sınırında durur.
:::

Değişme özelliği tek bir lemmayla döngü veriyormuş gibi görünür: `add_comm`, `a + b` ifadesini `b + a` olarak, sonra geri yeniden yazar. `simp`, yalnızca değişkenlerin yerini değiştiren bu tür lemmaları özel bir biçimde ele alır. Onları yalnızca sonuç, terimler üzerinde sabit bir sıraya göre öncekinden küçükse kullanır. Böylece `a + b` ya `b + a` olarak yeniden yazılır ya da yazılmaz, ama asla geri yazılmaz. `add_comm` ve `add_left_comm` ile, toplamlardan oluşan bir denklemin iki yanı aynı sırayı alır:

```lean
example (a b c : ℕ) : a + b + c = c + b + a := by
  simp only [add_comm, add_left_comm]
example (a b c : ℕ) : a + b + c = c + b + a := by ac_rfl
```

Bu iki lemma olmadan `simp` burada `simp made no progress` ile başarısız olur, çünkü simp kümesi onları içermez. `ac_rfl` taktiği yalnızca birleşme ve değişme özelliklerine ihtiyaç duyan denklemleri ispatlar ve Kısım 7.3'teki `ring` daha fazlasını yapar.

::: check chk:auto-simp
1. `simp`, `True` olmayan bir normal biçime ulaştığında hedefe ne yapar?
2. Yukarıdaki `F4.double_eq` simp kümesindeyken `@[simp] theorem foo (n : ℕ) : 2 * n = F4.double n` neden kötü bir simp lemmasıdır?
3. Bir ispatın ortasında `simp` yazdınız ve ispat Mathlib'in bir güncellemesinden sonra bozuldu. Ne yazmalıydınız?
:::
