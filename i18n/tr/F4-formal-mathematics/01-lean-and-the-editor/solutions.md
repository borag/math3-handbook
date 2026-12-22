---
title: Çözümler
source: content/F4-formal-mathematics/01-lean-and-the-editor/solutions.md
source_hash: "b534a09a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kontrollerin cevapları

::: answer chk:ide-install
1. `elan` en alttaki katmanın kendisidir. `lake build`, araç zincirindeki Lake'i çalıştırır ve projenizi Mathlib'e karşı denetler, yani dört katmanın hepsini kullanır. `lean --version`, elan'ın seçtiği araç zincirini çalıştırır ve sürümünü yazdırır.
2. Dosyayı kapatın ve “Open Folder” ile projenin klasörünü (`lakefile.toml` dosyasının bulunduğu klasörü) açın. Sonra klasördeki dosyalar listesinden `Basic.lean` dosyasını açın.
3. Örneğin: Lean ve Mathlib sürümünü seçmek, birbirini içe aktaran birçok dosyadan oluşan bir projeyi tutmak ve onu `lake build` ile derlemek, internet bağlantısı olmadan çalışmak.
:::

::: answer chk:ide-file
1. `#eval (3 : ℕ) - 5 + 5` çıktısı `5` olur, çünkü `ℕ` içinde $3 - 5$ farkı $0$'dır. `#eval (3 : ℤ) - 5 + 5` çıktısı `3` olur.
2. `def` ve `theorem` bir ad ekler. `example` bir önermeyi ve ispatını denetler ama ad eklemez. `#check`, `#eval` ve `#print` yalnızca bir soru sorar.
3. `\forall x \in s, x \le 3`, her kısaltmadan sonra bir boşlukla. Editör bunu `∀ x ∈ s, x ≤ 3` yapar.
:::

::: answer chk:ide-infoview
1. Değişkenler `x` ve `y`'dir, tipleri `ℝ`'dir. Hipotezler `hx` ve `hxy`'dir. Amaç `0 < y`'dir.
2. `hm` hipotezi, `m = r + r` olacak şekilde bir `r` sayısının var olduğunu söylüyordu. `obtain` sonrasında bağlamda böyle bir sayı, `a`, ve `ha` eşitliği bulunur. Bunlar `hm`'nin söylediği her şeyi, `rw`'nin kullanabileceği bir biçimde söyler.
3. İki hedef. Lean `p ∧ q ∧ r` ifadesini `p ∧ (q ∧ r)` diye okur, bu yüzden amaçlar `p` ve `q ∧ r`'dir. İkinci hedefte ikinci bir `constructor` onu yeniden böler.
:::

::: answer chk:ide-errors
1. (i) Tip uyuşmazlığı: `Nat.le_refl 3`, `3 ≤ 3` ispatlar, beklenen ise `2 ≤ 3`'tür. (ii) Bilinmeyen tanımlayıcı, `add_zeroo`; doğru ad `add_zero`'dur. (iii) Çözülmemiş hedefler: `left` geriye `p` hedefini bırakır ve onu hiçbir şey ispatlamaz. `left`'ten sonra `exact hp` ekleyin.
2. 12\. satır, ilk hata. Sonraki bir hata onun sonucu olabilir ve 12. satır düzeltilince ortadan kalkabilir.
3. `main` ispatı, doğrudan ya da başka teoremler aracılığıyla, `sorry` içeren bir bildirimi kullanır. `main`'in kullandığı teoremlerde `#print axioms` çalıştırın ve `sorryAx` listeleyenleri, uyarısı olan bildirime kadar izleyin. Projenin dosyalarında `sorry` sözcüğünü aramak da onu bulur.
:::

::: answer chk:ide-project
1. `lakefile.toml` içindeki `rev` etiketini ve `lean-toolchain` içindeki araç zincirini değiştirin. `lake update` sonrasında Lake yeni bir `lake-manifest.json` yazar.
2. `import MyProject.Sets.Basic`.
3. Mathlib'in derlenmiş dosyalarını indiren `lake exe cache get` komutu.
:::

::: answer chk:ide-help
1. Belgeler Mathlib'in en yeni sürümünü gösterir. Lemma projenizin sürümünden daha yeni olabilir ya da sürümünüzde henüz olmayan yeni bir ada sahip olabilir. (Üçüncü bir neden: sitedeki ad bir ad alanındadır ve siz onu ad alanı olmadan yazdınız.)
2. `#help tactic linarith`. `linarith` sözcüğünün üzerine gelmek aynı docstring'i gösterir.
3. Tanımı örneğe kopyalayın ya da onu aynı sorunu gösteren bir Mathlib tanımıyla değiştirin. Örnek, yalnızca `import Mathlib` içeren boş bir dosyada çalışmalıdır.
:::

## Çözümler

::: hint exr:ide-first-run
Lean, her büyüklükteki doğal sayıyla hesap yapar.
:::

::: solution exr:ide-first-run
Infoview aşağıdaki dört cevabı, her satır için bir tane olmak üzere gösterir.

```text
4
1267650600228229401496703205376
2 ^ 100 : ℕ
"Lean 4"
```

`2 ^ 100` sayısının tipi `ℕ`'dir ve Lean bir doğal sayıyı gereken kadar basamakla saklar. Bu yüzden `#eval`, bir hesap makinesi gibi sabit sayıda basamağa yuvarlanmış bir değer değil, kesin değeri hesaplar. `#check` satırı tipi verir ve hesap yapmaz. Son satır üç dizgiyi birleştirir.
:::

::: hint exr:ide-type-symbols
İki Yunan harfi `\e` (ya da `\epsilon`) ve `\de` (ya da `\delta`)'dır. Ters `⁻¹` için `\-1` yazılır.
:::

::: solution exr:ide-type-symbols
On iki sembol `→` (`\to`), `ℝ` (`\R`), `↦` (`\mapsto`), `∀` (`\forall`), `ε` (`\e`), `∃` (`\exists`), `δ` (`\de`), `ℕ` (`\N`), `∩` (`\cap`), `⊆` (`\sub`), `∪` (`\cup`) ve `⁻¹` (`\-1`)'dir. Lean üç satırın tiplerini aşağıdaki gibi yazdırır.

```text
fun f a => ∀ ε > 0, ∃ δ > 0, ∀ (x : ℝ), |x - a| < δ → |f x - f a| < ε : (ℝ → ℝ) → ℝ → Prop
∀ (s t : Set ℕ), s ∩ t ⊆ s ∪ t : Prop
fun x => x⁻¹ : ℝ → ℝ
```

İlk satır sözle şöyledir: her $\varepsilon > 0$ için öyle bir $\delta > 0$ vardır ki $|x - a| < \delta$ olan her $x$ için $|f(x) - f(a)| < \varepsilon$ olur. Bu, $f$'nin $a$ noktasında sürekli olduğunu söyleyen önermedir. `#check`, $f$ ve $a$'yı bu önermeye götüren fonksiyonun tipini verir: `Prop` değerli bir fonksiyon.
:::

::: solution exr:ide-predict
Lean aşağıdaki satırları yazdırır.

```text
3
7 / 2
1
2
3
1 < 2 : Prop
```

`ℕ` içinde bölme aşağı yuvarlar, bu yüzden $7 / 2 = 3$ olur. `ℚ` içinde bölme kesindir ve Lean $7/2$ kesrini `7 / 2` diye yazdırır. `%` işareti kalandır ve `ℤ` içinde kalan hiçbir zaman negatif olmaz: $-7 = 3 \cdot (-3) + 2$. `ℕ` içinde $2 - 3 = 0$ olur, bu yüzden beşinci satır $0 + 3 = 3$'tür. Son satır bir önermedir, bu yüzden tipi `Prop`'tur.
:::

::: solution exr:ide-goal-steps
Hedefler şöyle değişir.

1. İlk satırdan önce bağlam `a b c : ℕ`, `h1 : a ∣ b` ve `h2 : b ∣ c`'dir, amaç `a ∣ c`'dir.
2. İlk `obtain`, `h1`'in yerine `k : ℕ` ve `hk : b = a * k` koyar.
3. İkinci `obtain`, `h2`'nin yerine `l : ℕ` ve `hl : c = b * l` koyar.
4. `use k * l` sonrasında amaç `c = a * (k * l)`'dir ve hedefin adı `case h`'dir.
5. `rw [hl, hk]` sonrasında amaç `a * k * l = a * (k * l)`'dir. Sonra `ring` onu kapatır ve hiçbir hedef kalmaz.
:::

::: hint exr:ide-fix-five
3'te değişmesi gereken kısım hipotezdir. 5'te taktik bir kare için fazla zayıftır.
:::

::: solution exr:ide-fix-five
1. Tip uyuşmazlığı: `hab`, `a < b` ispatlar, beklenen ise `a ≤ b`'dir. `hab.le` kullanın.
2. Bilinmeyen tanımlayıcı: lemma `mul_add`'dir.
3. Başarısız taktik: `x = 5` amacında `rw [h]`'nin aradığı `x + 0` yoktur. Önce `h`'yi sadeleştirin: `rw [add_zero] at h` onu `x = 5` yapar.
4. Çözülmemiş hedefler: `constructor` iki hedef yaptı ve `exact hq` yalnızca birincisini kapattı. İkincisini `exact hp` ile ispatlayın.
5. Başarısız taktik: `linarith` yalnızca doğrusal bilgileri kullanır ve $x^2$'yi sınırlamak için $x \geq 2$'yi kullanamaz. İddia doğrudur. `nlinarith` taktiği hipotezleri birbiriyle çarpar ve $(x - 2)(x - 2) \geq 0$ ile ispatı bulur.

```lean
example (a b : ℝ) (hab : a < b) : a ≤ b := hab.le

example (a b c : ℕ) : a * (b + c) = a * b + a * c := mul_add a b c

example (x : ℕ) (h : x + 0 = 5) : x = 5 := by
  rw [add_zero] at h
  exact h

example (p q : Prop) (hp : p) (hq : q) : q ∧ p := by
  constructor
  · exact hq
  · exact hp

example (x : ℝ) (hx : 2 ≤ x) : 4 ≤ x ^ 2 := by
  nlinarith
```
:::

::: solution exr:ide-sorry-hunt
Yalnızca `t1` uyarı alır, çünkü yalnızca `t1` içinde `sorry` sözcüğü vardır. `t2` teoremi `t1`'i, `t4` ise `t2`'yi kullanır, bu yüzden ikisi de `sorryAx`'e bağlıdır. `t3` bağlı değildir ve ispatı hiçbir aksiyom kullanmaz.

```text
warning: declaration uses `sorry`
't2' depends on axioms: [sorryAx]
't3' does not depend on any axioms
't4' depends on axioms: [sorryAx]
```

Mathlib'de `exact?`'in bulduğu `Nat.le_mul_self` lemması vardır. Onunla geriye `sorryAx` kalmaz.

```lean
theorem t1' (n : ℕ) : n ≤ n * n := Nat.le_mul_self n
```
:::

::: solution exr:ide-bullets
Her `constructor` iki hedef yapar ve her hedef bir nokta alır. İkinci nokta, ikinci `constructor`'ı ve onun iki hedefini bir düzey daha derinde tutar.

```lean
example (p q r : Prop) (hp : p) (hq : q) (hr : r) : p ∧ (q ∧ r) := by
  constructor
  · exact hp
  · constructor
    · exact hq
    · exact hr
```
:::

::: solution exr:ide-mwe
`u` tanımının ve `u_pos` teoreminin başarısızlıkta payı yoktur. Başarısızlık, `linarith`'in bir doğal sayı $y$ için $y \leq y^2$ ispatlayamamasıdır ve `u n` böyle bir sayıdır. Yani üç satırlık bir dosya, kendi tanımı olmadan aynı hatayı gösterir.

Dosyada `import Mathlib` satırı ve altında `example (x : ℕ) : x ≤ x ^ 2 := by linarith` vardır. İleti aşağıdadır.

```text
linarith failed to find a contradiction
x : ℕ
a✝ : x ^ 2 < x
⊢ False
failed
```

@pit:ide-false-claim içindeki `nlinarith` taktiği bunu ispatlar, $n \neq 0$ için $a \leq a^n$ diyen `Nat.le_self_pow` lemması da öyle.

```lean
example (x : ℕ) : x ≤ x ^ 2 := by
  nlinarith

example (x : ℕ) : x ≤ x ^ 2 := Nat.le_self_pow two_ne_zero x
```
:::

::: solution exr:ide-read-docs
Lean aşağıdaki üç önermeyi yazdırır.

```text
@Finset.sum_range_succ : ∀ {M : Type u_1} [inst : AddCommMonoid M] (f : ℕ → M) (n : ℕ),
  ∑ x ∈ Finset.range (n + 1), f x = ∑ x ∈ Finset.range n, f x + f n
@Nat.lt_two_pow_self : ∀ {n : ℕ}, n < 2 ^ n
@Nat.lt_add_one_of_le : ∀ {n m : ℕ}, n ≤ m → n < m + 1
```

Sözle: $\{0, \dots, n\}$ kümesindeki $x$ üzerinden $f(x)$'in toplamı, $\{0, \dots, n - 1\}$ üzerinden toplam artı $f(n)$'dir. Her doğal sayı $n$, $2^n$'den küçüktür. $a \leq b$ ise $a < b + 1$'dir. İlk lemma `Mathlib.Algebra.BigOperators.Group.Finset.Basic` modülünde, yani `Mathlib/Algebra/BigOperators/Group/Finset/Basic.lean` dosyasındadır.
:::

::: solution exr:ide-project
`MyProject/Odd.lean` dosyası:

```lean
def oddSum (n : ℕ) : ℕ := ∑ i ∈ Finset.range n, (2 * i + 1)

theorem oddSum_eq (n : ℕ) : oddSum n = n ^ 2 := by
  induction n with
  | zero => simp [oddSum]
  | succ k ih =>
    rw [oddSum, Finset.sum_range_succ, ← oddSum, ih]
    ring
```

Dosya `import Mathlib` ile başlar. `MyProject/OddUse.lean` dosyası `import MyProject.Odd` ile başlar ve aşağıdaki teoremi içerir.

```lean
theorem oddSum_hundred : oddSum 100 = 10000 := by
  rw [oddSum_eq]
  norm_num
```

`MyProject.lean` dosyasında `import MyProject.Odd` ve `import MyProject.OddUse` satırları vardır. `Odd.lean` da `MyProject.OddUse` dosyasını içe aktarırsa iki dosya birbirini içe aktarmış olur ve Lake, içe aktarma döngüsünü adlandıran bir hatayla durur. Bir dosya yalnızca kendisinden önce denetlenenleri kullanabilir, bu yüzden içe aktarmaların bir sırası olmalıdır.
:::

::: hint exr:ide-twice-sum
`n` üzerinde tümevarım. Adımda `Finset.sum_range_succ` son terimi ayırır, `mul_add` onu açar, sonra `ih` ve `ring` işi bitirir.
:::

::: solution exr:ide-twice-sum
```lean
example (n : ℕ) : 2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, mul_add, ih]
    ring
```

Önermede 2 çarpanı vardır, çünkü `ℕ` içinde bölme aşağı yuvarlar. $n(n + 1) / 2$ ile yazılan biçim de doğrudur, çünkü $n(n + 1)$ çifttir, ama ispatının her adımı yuvarlamayla uğraşmak zorundadır. 2 çarpanlı biçim yalnızca `ring` ister.
:::

::: solution exr:ide-source
Lemma `Mathlib/Algebra/BigOperators/Group/Finset/Basic.lean` dosyasındadır. Editör, $\{0, \dots, n\}$ üzerindeki çarpımın, $\{0, \dots, n - 1\}$ üzerindeki çarpım çarpı $f(n)$ olduğunu söyleyen `prod_range_succ` teoremini gösterir. Onun üstündeki satır `@[to_additive]`'dir. Bu öznitelik, birinciden her çarpımı toplama ve her `*` işaretini `+` işaretine çevirerek ikinci bir teorem üretir ve bu teorem `Finset.sum_range_succ`'tur. Yani toplam sürümünün kendi kaynağı yoktur ve tıklama çarpım sürümüne gider. `to_additive` hakkında daha fazlasını Bölüm 5 söyler.

Ondan önceki teorem, $f(n)$'nin çarpımın önünde olduğu aynı önerme olan `prod_range_succ_comm`'dur. Dosyanın başındaki docstring “Big operators” başlığını taşır ve dosyanın bir `Finset` ile indekslenen çarpımlar ve toplamlar hakkındaki teoremleri ispatladığını söyler.
:::

::: solution exr:ide-release-notes
Cevap seçtiğiniz sürümlere bağlıdır. Notların her maddesi için şunu sorun: daha önce çalışan bir dosya şimdi başarısız olabilir mi? Dört tür madde bir dosyayı bozabilir. Bunlar, adı değişen ya da kaldırılan bir bildirim, sonucu değişen bir taktik (`simp`'in kullandığı lemmalarda olduğu gibi), varsayılan değeri değişen bir seçenek ve bir söz dizimi değişikliğidir. Yeni bir özellik tek başına hiçbir şeyi bozmaz.

Bir kullanıcı bunu yeni sürümde `lake build` ile öğrenir. Adı değişen bir bildirimin çoğu zaman önce, uyarısı yeni adı söyleyen kullanımdan kaldırılmış bir takma adı olur. Değişen bir taktik, onu kullanan satırda başarısız taktik ya da çözülmemiş hedefler verir.

Eski adları ve eski davranışları korumak emek ister ve tasarımın iyileşmesini engeller. Lean 4, Lean 3'ün söz dizimini korumadı [@demoura2021] ve Mathlib'in tamamı taşınmak zorunda kaldı. Bu yüzden topluluk her değişikliği bir kullanımdan kaldırma ve bir notla görünür kılar, her proje de ne zaman taşınacağını kendisi seçer.
:::
