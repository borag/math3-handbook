---
title: Çözümler
source: content/F4-formal-mathematics/07-automation/solutions.md
source_hash: "6308614a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kontrollerin cevapları

::: answer chk:auto-simp
1. Hedefi normal biçimle değiştirir ve durur. İspat yeni hedefle sürer. `simp` yalnızca hiçbir şeyi yeniden yazamadığında, `simp made no progress` iletisiyle başarısız olur.
2. `2 * n` ifadesini `F4.double n` biçiminde yeniden yazar, `F4.double_eq` ise `F4.double n` ifadesini yeniden `2 * n` biçiminde yazar. Böylece iki lemma döngüye girer. Sağ tarafı da sol tarafından daha basit değildir.
3. `simp?` komutunun yazdırdığı `simp only [...]` satırı. Lemmalarını adlarıyla belirtir, bu yüzden simp kümesindeki bir değişiklik onun yaptığını değiştirmez.
:::

::: answer chk:auto-numbers
1. `decide`, `Decidable (Nat.Prime n)` tip sınıfı örneğini çekirdekte tanımları açarak hesaplar ve 1009 için özyineleme sınırına ulaşır. `norm_num`, asallığı en küçük çarpanla ve çekirdeğin sayı terimleri üzerindeki hızlı aritmetiğiyle ispatlar, bu yüzden sayının büyüklüğü çok daha az önem taşır.
2. Birincisi için evet: $2x = 1$ denkleminin tam sayı çözümü yoktur, çünkü $2x$ çifttir ve bu, `ℤ` üzerinde doğrusal bir akıl yürütmedir. İkincisi için hayır: `omega` için `x * x` bir atom $a$'dır ve olası $a \le -1$ karşı örneğini bildirir. `nlinarith` ya da `positivity` kullanın.
3. Hayır. $a = 5$ ve $b = 7$ için sol taraf $0$, sağ taraf $-2$'dir. $b \le a$ olduğunda doğrudur.
:::

::: answer chk:auto-algebra
1. Birincisi için evet, çünkü her değişmeli halkada geçerlidir. İkincisi için hayır: `ring`, `a * b * 2 + a ^ 2 + b ^ 2 = a ^ 2 + b ^ 2` hedefini bırakır, çünkü normal biçimi `ZMod 2` içinde $2 = 0$ olduğunu kullanmaz. `grind` taktiği bunu ispatlar.
2. İki denklemin farkı: `linear_combination h1 - h2`, burada `h1 : 2 * x + y = 3` ve `h2 : x + y = 2`.
3. Lean'de $x / 0 = 0$ olduğundan `x * (x + 1) / x = x + 1` hedefi $x = 0$ için yanlıştır. Bir taktik yanlış bir hedefi ispatlayamaz. `field_simp`, bağlamdaki hipotezleri kullanır ve sayı terimleri hakkındaki $2 \ne 0$ gibi yan koşulları ispatlar, ama $x \ne 0$ hesaplayabileceği bir olgu değildir.
:::

::: answer chk:auto-inequalities
1. Hipotezleri $x - 2 \le 0$, $y - 3 \le 0$ ve $6 - x - y \le 0$ olarak yazın. $1, 1, 1$ katsayılarıyla toplam $1 \le 0$ olur.
2. $x = 8/7$, $y = 10/7$ noktası $x + 2y = 4$ ve $3x - y = 2$ koşullarını sağlar ve $x > 1$'dir. `x ≤ 1` için bir sertifika, $x \le 1$ ifadesinin kümenin her noktasında geçerli olduğunu ispatlardı, bu yüzden var olamaz.
3. `0 < x ^ 2` hedefi $x = 0$ için yanlıştır ve bir kare yalnızca $\ge 0$ işaretini alır. `x ^ 2 + 1` ifadesinde kare $\ge 0$ ve $1 > 0$ olduğundan toplam $> 0$'dır.
:::

::: answer chk:auto-search
1. Hayır. $p$ yanlış ve $q$ doğru için $p \to q$ ve $\neg p$ sağlanır, $\neg q$ sağlanmaz. `tauto` başarısız olur ve iletisi hedefi gösterir.
2. Sınıflar $\{b, f(a)\}$, $\{c, f(b)\}$, $\{a\}$ ve $\{f(c)\}$'dir ve değillenmiş hedef $f(c) \ne c$ bir çelişkiyle karşılaşmaz. Hedef ispatlanamaz: $f(n) = n + 1$, $a = 0$, $b = 1$ ve $c = 2$ alın.
3. Önermeler mantığı karar verilebilirdir ve `tauto` onun için tamdır. `aesop`, tam bir aramanın bulunmadığı bir mantıkta sonlu bir kural kümesi ve sınırlarla arar, bu yüzden bir ispat bulmadan durabilir.
:::

::: answer chk:auto-limits
1. Hedef yanlıştır; hedef taktiğin sınıfının dışındadır, örneğin bir atom yüzünden; ya da taktik tam değildir veya süresi dolmuştur. Birincisini `omega`'nın yazdığı gibi bir karşı örnek gösterir. İkincisini hata iletisindeki atomlar gösterir. Üçüncüsünü daha küçük bir durum ya da daha büyük bir `maxHeartbeats` gösterir.
2. Heartbeat'ler ayrılan belleği sayar ve bu her makinede aynıdır. Saniyeler makineye ve yüküne bağlıdır, bu yüzden saniye cinsinden bir sınır bir ispatın bir makinede geçmesine, bir başkasında başarısız olmasına yol açardı.
3. Lemmanın adını verin ya da hedefi `simpa` ile kapatın:

```lean
example (a b : ℕ) (h : a = b) : a + 0 = b := by rw [add_zero]; exact h
example (a b : ℕ) (h : a = b) : a + 0 = b := by simpa using h
```

İkinci biçim de simp kümesini kullanır, ama hedefi kapatır, bu yüzden simp kümesindeki bir değişiklik sonraki satır için farklı bir hedef bırakamaz.
:::

## Çözümler

::: solution exr:auto-one-tactic
`ring` özdeşliği, `norm_num` sayı terimlerini ve asalı ispatlar. `omega` kalanları, `linarith` zinciri, `positivity` ise bir üstel ifadeyle bir karenin toplamını ispatlar. `tauto` mantığı, `fun_prop` sürekliliği, `field_simp` `hx` ile kesri, `gcongr` toplamı ispatlar.

```lean
example (x : ℝ) : (x + 1) ^ 2 = x ^ 2 + 2 * x + 1 := by ring
example : (7 : ℝ) / 2 - 1 / 2 = 3 := by norm_num
example (n : ℕ) (h : n % 4 = 3) : n % 2 = 1 := by omega
example (x y z : ℝ) (h1 : x < y) (h2 : y < z) : x < z + 1 := by linarith
example (x : ℝ) : 0 < Real.exp x + x ^ 2 := by positivity
example (p q : Prop) : p ∧ q → q ∧ p := by tauto
example : Continuous (fun x : ℝ => Real.exp x * x) := by fun_prop
example : Nat.Prime 101 := by norm_num
example (x : ℝ) (hx : x ≠ 0) : 1 / x * x = 1 := by field_simp
example (a b c : ℝ) (h : a ≤ b) : a + c ≤ b + c := by gcongr
```
:::

::: solution exr:auto-simp-question
Bu kitabın sabitlenmiş sürümünde `simp?` şu satırları sırayla yazdırdı:

```text
simp only [List.append_nil]
simp only [mul_one, add_zero, pow_one]
simp only [lt_add_iff_pos_left, Order.lt_add_one_iff, zero_le]
simp only [Std.le_refl, inf_of_le_left]
simp only [ne_eq, Decidable.not_not]
```

Üçüncü ve dördüncü satırları tahmin etmek zordur. `0 < n + 1` için simp kümesi hedefi sıralar üzerine bir lemma ile yeniden yazar ve `s ∩ s`, kümeler kafesinin infimumu `s ⊓ s`'dir. Mathlib'in başka bir sürümü başka adlar yazdırabilir.
:::

::: solution exr:auto-which-tactic
Tablo, sabitlenmiş sürümdeki sonucu verir; bir işaret, taktiğin hedefi ispatladığı anlamına gelir.

| hedef | `ring` | `linarith` | `omega` | `positivity` |
| --- | --- | --- | --- | --- |
| $(a + b)^2 = a^2 + 2ab + b^2$ | evet | evet | | |
| $2x \le x + y$ | | evet | | |
| $n - 3 \le n$, `ℕ` içinde | | | evet | |
| $0 \le x^2 + y^2$ | | | | evet |
| $n \% 2 = 0 \lor n \% 2 = 1$ | | | evet | |
| $x < 3 \to x \le 2$, `ℤ` içinde | | evet | evet | |
| $0 < 2^n$ | | | | evet |
| $a/2 + a/2 = a$ | | evet | | |
| $0 \le x^2 - 2x + 1$ | | | | |
| $n \cdot 0 + 5 = 5$ | evet | evet | evet | |

`omega` yalnızca `ℕ` ve `ℤ` üzerinde çalışır, `positivity` ise yalnızca `0 < e`, `0 ≤ e` ya da `e ≠ 0` biçimindeki hedeflerde. İki işaret şaşırtıcıdır. `linarith` ilk denklemi ispatlar, çünkü başlamadan önce çarpımları ve kuvvetleri tek terimlilere açar. İkinci dereceden her tek terimli bir atom olur ve iki taraf bu atomlarda aynı doğrusal ifade olur. `linarith` altıncı hedefi de ispatlar, çünkü `ℤ` üzerinde $x < 3$ ifadesini $x + 1 \le 3$ ile değiştirir. $0 \le x^2 - 2x + 1$ hedefi $(x - 1)^2$ karesini ister: `positivity` bir fark görür, diğerleri bir kare görmez.

```lean
example (x : ℝ) : 0 ≤ x ^ 2 - 2 * x + 1 := by nlinarith [sq_nonneg (x - 1)]
```
:::

::: solution exr:auto-simp-lemma
```lean
def F4.triple (n : ℕ) : ℕ := 3 * n

@[simp] theorem F4.triple_add (a b : ℕ) :
    F4.triple (a + b) = F4.triple a + F4.triple b := by
  unfold F4.triple; ring

example (a b c : ℕ) :
    F4.triple (a + b + c) = F4.triple a + F4.triple b + F4.triple c := by
  simp only [F4.triple_add]
```

`simp?` şunu yazdırır: `simp only [F4.triple_add, Nat.add_left_cancel_iff]`. Bu satırı çalıştırdığımızda, kullanılmayan simp argümanları için linter `Nat.add_left_cancel_iff` lemmasının gerekli olmadığını söyler, bu yüzden yukarıdaki ispat yalnızca `F4.triple_add` lemmasını tutar. Lemma, `Nat.cast_add` bir zorlamayı ittiği gibi, `F4.triple` fonksiyonunu içeri, değişkenlere doğru iter. Sonra diğer simp lemmaları toplamlar üzerinde çalışabilir. Aynı simp kümesinde öbür yön de olsaydı, iki lemma `F4.f_eq` ve `F4.g_eq` gibi ileri geri yeniden yazardı.
:::

::: solution exr:auto-linear-combination
(a) $(x + 2y - 5) + 2(3x - y - 1) = 7x - 7$, bu yüzden $x - 1 = 0$ hedefi toplamın 7'ye bölünmüş hâlidir. (b) Hedef $(a - 1)^2 - 4 = 0$'dır. $a - b - 1 = 0$ ile $a - 1 + b$ çarpımından $(a - 1)^2 - b^2$ elde edersiniz ve $b^2 - 4$ ikinci hipotezdir.

```lean
example (x y : ℝ) (h1 : x + 2 * y = 5) (h2 : 3 * x - y = 1) : x = 1 := by
  linear_combination (h1 + 2 * h2) / 7
example (a b : ℝ) (h1 : a = b + 1) (h2 : b ^ 2 = 4) : a ^ 2 - 2 * a + 1 = 4 := by
  linear_combination (a - 1 + b) * h1 + h2
```
:::

::: solution exr:auto-casts
```lean
example (n : ℕ) : ((n * (n + 1) : ℕ) : ℝ) = (n : ℝ) ^ 2 + n := by push_cast; ring
example (n : ℕ) (h : 1 ≤ n) : ((n - 1 : ℕ) : ℤ) = (n : ℤ) - 1 := by push_cast [h]; ring
example (n : ℕ) (h : 1 ≤ n) : ((n - 1 : ℕ) : ℤ) = (n : ℤ) - 1 := by omega
example : ¬ ∀ n : ℕ, ((n - 1 : ℕ) : ℤ) = (n : ℤ) - 1 := by
  intro h
  have h0 := h 0
  norm_num at h0
example (n : ℕ) (h : ((n : ℝ) - 1) ^ 2 = 0) : n = 1 := by
  have : (n : ℝ) = 1 := by nlinarith [sq_nonneg ((n : ℝ) - 1)]
  exact_mod_cast this
```

(c) için $n = 0$, `ℕ` içinde $0 - 1 = 0$ verir, yani sol taraf $0$, sağ taraf $-1$'dir. (d) içinde `nlinarith` denklemi `ℝ` üzerinde iki eşitsizlikten ispatlar ve `exact_mod_cast` zorlamayı kaldırır.
:::

::: solution exr:auto-gcongr
```lean
example (x y : ℝ) (hx : 0 ≤ x) (h : x ≤ y) : x ^ 3 + 1 ≤ y ^ 3 + 1 := by gcongr
example (b c : ℝ) (hb : 0 < b) (h : b ≤ c) : 1 / c ≤ 1 / b := by gcongr
example (x y : ℝ) (h : x ≤ y) : Real.exp x ≤ Real.exp y := by gcongr
```

`hb` olmadan `gcongr`, `0 < b` hedefini bırakır. O zaman önerme yanlıştır: $b = -1$ ve $c = 1$ için $1 \le -1$ der.
:::

::: solution exr:auto-congruence-by-hand
$f$ fonksiyonunun $k$ kez uygulanmasına $f^k(a)$ yazın. Birinci hipotezle ve kongrüansla $f^5(a) = f^2(f^3(a)) = f^2(a)$ olur, bu yüzden ikinci hipotez $f^2(a) = a$ verir. Sonra $f^3(a) = f(f^2(a)) = f(a)$ olur ve birinci hipotez $f(a) = a$ verir.

```lean
example (f : ℕ → ℕ) (a : ℕ) (h1 : f (f (f a)) = a)
    (h2 : f (f (f (f (f a)))) = a) : f a = a := by grind
example (f : ℕ → ℕ) (a : ℕ) (h1 : f (f (f a)) = a)
    (h2 : f (f (f (f (f a)))) = a) : f a = a := by
  have h3 : f (f a) = a := by rw [h1] at h2; exact h2
  rw [h3] at h1; exact h1
```

İlk `rw`, `h2` içindeki iç `f (f (f a))` ifadesini `a` ile, ikincisi `h1` içindeki iç `f (f a)` ifadesini `a` ile değiştirir.
:::

::: solution exr:auto-farkas-two
(a) $1 \cdot (3 - 2x) + 2 \cdot (x - 1) = 1$, bu yüzden $3 - 2x \le 0$ ile $x - 1 \le 0$ eşitsizliğinin iki katının toplamı $1 \le 0$ olur. (b) $4 - x - y \le 0$, $x - y \le 0$ ve $y - 1 \le 0$ için $1, 1, 2$ katsayılarıyla toplam $2 \le 0$ olur. (c) Üst sınır $y \le 1$, alt sınırlar $y \ge 4 - x$ ve $y \ge x$'tir. İki çift $4 - x \le 1$ ve $x \le 1$ verir, yani $x \ge 3$ ve $x \le 1$. $x$'in yok edilmesi $3 \le 1$ verir. Bu yok etmenin topladığı çarpanlar yine $1, 1, 2$'dir.

```lean
example (x : ℝ) (h1 : 2 * x ≥ 3) (h2 : x ≤ 1) : False := by linarith
example (x y : ℝ) (h1 : x + y ≥ 4) (h2 : x - y ≤ 0) (h3 : y ≤ 1) : False := by linarith
```
:::

::: solution exr:auto-simp-loop
`add_comm` yalnızca değişkenlerinin yerini değiştirir ve `simp` böyle bir lemmayı yalnızca sonuç, terimler üzerindeki sabit bir sıralamada daha küçükse kullanır. Bu yüzden `b + a` ifadesini `a + b` ya da tersi olarak yeniden yazar, ama asla geri dönmez. `F4.f_eq` ve `F4.g_eq` permütasyon değildir: fonksiyonu değiştirirler ve iki sonuç eşit büyüklüktedir, bu yüzden `simp` onları her seferinde kullanır. Bir yönü tutun ve öbür fonksiyonu açın:

```lean
example (a b : ℕ) : a + b = b + a := by simp [add_comm]

def F4.f (n : ℕ) : ℕ := n
def F4.g (n : ℕ) : ℕ := n
theorem F4.f_eq (n : ℕ) : F4.f n = F4.g n := rfl

example (n : ℕ) : F4.f n = n := by simp [F4.f_eq, F4.g]
```
:::

::: solution exr:auto-omega-linarith
`omega` üç hedefi de ispatlar. `linarith` (a) ve (b) hedeflerinde, $b \le a$ hipoteziyle bile başarısız olur: ona göre `a - b` bir atomdur, $a$ ve $b$ ile ilişkisi olmayan yeni bir değişkendir. `omega`, `ℕ` çıkarmasının kuralını bilir: $b \le a$ durumuna, yani $a - b$ olağan fark olduğunda, ve $a < b$ durumuna, yani $a - b = 0$ olduğunda ayrılır. `ℝ` üzerinde `linarith`, $(a - b) + b = a$ hedefini hemen ispatlar. (b) için lemma `Nat.sub_add_cancel`'dır.

```lean
example (a b : ℕ) : a ≤ a - b + b := by omega
example (a b : ℕ) (h : b ≤ a) : a - b + b = a := by omega
example (a b : ℕ) : a - (a - b) = min a b := by omega
example (a b : ℝ) : a - b + b = a := by linarith
example (a b : ℕ) (h : b ≤ a) : a - b + b = a := Nat.sub_add_cancel h
```
:::

::: solution exr:auto-ringnf-compute
Paketin testlerindeki `counts` fonksiyonu, $a, b, c, d$ değişkenleriyle kuvvetleri hesaplar ve `TestCounts` testi sonuçlarını yazdırır:

```go file=examples/F4/ringnf/ringnf_test.go region=count
// counts returns the number of monomials and the sum of the coefficients
// of the normal form of (x1 + ... + xk)^n, with the variables a, b, c, d.
func counts(k, n int) (int, *big.Int) {
    vars := []string{"a", "b", "c", "d"}
    sum := variable(vars[0])
    for _, v := range vars[1:k] {
        sum = Add(sum, variable(v))
    }
    p := Pow(sum, n)
    total := new(big.Int)
    for _, c := range p {
        total.Add(total, c)
    }
    return len(p), total
}
```

$k = 3$ için $3, 6, 10, 15, 21, 28$ sayımlarını ve $3, 9, 27, 81, 243, 729$ toplamlarını yazdırır; $k = 4$ için $4, 10, 20, 35, 56, 84$ sayımlarını ve $4^n$ toplamlarını. Tek terimlilerin sayısı $\binom{n + k - 1}{k - 1}$, katsayıların toplamı $k^n$'dir.

$k$ değişkenli $n$. dereceden bir tek terimli, $e_1 + \dots + e_k = n$ ve $e_i \ge 0$ olan bir üs listesidir. Bir sıraya $n$ yıldız ve $k - 1$ çubuk yazın; ilk çubuktan önceki yıldızlar $e_1$'i, ilk iki çubuk arasındaki yıldızlar $e_2$'yi verir, böyle sürer. Bu bir eşlemedir ve böyle $\binom{n + k - 1}{k - 1}$ sıra vardır. Toplam için her değişkeni $1$ alın: kuvvet $k^n$ olur ve her tek terimli kendi katsayısına dönüşür.

$(a + b + c)^n$ için sayı $(n + 1)(n + 2)/2$'dir ve bu sayı $n = 2$ ile $n = 16$ arasında 6'dan 153'e büyür, katsayılar ise $3^n$ gibi büyür. `ring` iki tarafın da normal biçimini kurar, bu yüzden süresi ikisiyle birlikte, sayıdan daha hızlı büyür: @fig:auto-timing içinde yaklaşık 70 katı kadar büyür.
:::

::: solution exr:auto-fm-compute
`TestPugh` testi her sınırı bir `Ineq` olarak yazar, sistemi çözer, $y$'yi yok eder ve gölgenin yakınındaki tam sayı noktalarını arar:

```go file=examples/F4/fm/fm_test.go region=pugh
sys := []Ineq{
    ineq(false, -27, -11, -13), // 27 <= 11x + 13y
    ineq(false, 45, 11, 13),    // 11x + 13y <= 45
    ineq(false, 10, -7, 9),     // -10 <= 7x - 9y
    ineq(false, 4, 7, -9),      // 7x - 9y <= 4
}
x, _ := Solve(sys, 2)
t.Logf("rational solution %v", x)
// eliminate y and print the inequalities without y
rows := make([]row, len(sys))
for i, q := range sys {
    rows[i] = row{Ineq: q}
}
for _, r := range eliminate(rows, 1) {
    t.Logf("%v x <= %v", r.A[0], r.B)
}
// search the integer points with x in [0, 3] and y in [-5, 5]
found := 0
for i := int64(0); i <= 3; i++ {
    for j := int64(-5); j <= 5; j++ {
        if Satisfies(sys, []*big.Rat{rat(i), rat(j)}) {
            found++
        }
    }
}
t.Logf("integer solutions: %d", found)
```

```text
rational solution [3/2 3/2]
0/1 x <= 234/1
190/1 x <= 457/1
-190/1 x <= -113/1
0/1 x <= 126/1
integer solutions: 0
```

Demek ki rasyonel çözümler $113/190 \le x \le 457/190$ aralığındadır, yani yaklaşık $0.59 \le x \le 2.41$. Bu aralıktaki tam sayılar $1$ ve $2$'dir. $x = 1$ için $y$ sınırları $16/13 \le y \le 17/9$, yaklaşık $1.23$ ile $1.89$ arasıdır; $x = 2$ için $10/9 \le y \le 23/13$, yaklaşık $1.11$ ile $1.77$ arasıdır. İki aralıkta da tam sayı yoktur, bu yüzden sistemin tam sayı çözümü yoktur. `linarith` sıralı cisimler üzerinde çalışır ve Farkas lemmasına göre bir sertifika yalnızca rasyonel çözüm olmadığında vardır. Burada $(3/2, 3/2)$ bir çözümdür, bu yüzden sertifika yoktur.
:::

::: solution exr:auto-nlinarith-hints
(a) $((a + b)/2)^2 - ab = (a - b)^2/4$. (b) $a^2 + b^2 + c^2 - ab - bc - ca = \frac{1}{2}((a - b)^2 + (b - c)^2 + (c - a)^2)$. (c) $a^3 + b^3 - a^2 b - a b^2 = (a + b)(a - b)^2$, iki negatif olmayan çarpanın çarpımı. İpuçları olmadan `nlinarith` (b) hedefinde başarısız olur.

```lean
example (a b : ℝ) : a * b ≤ ((a + b) / 2) ^ 2 := by nlinarith [sq_nonneg (a - b)]
example (a b c : ℝ) : a * b + b * c + c * a ≤ a ^ 2 + b ^ 2 + c ^ 2 := by
  nlinarith [sq_nonneg (a - b), sq_nonneg (b - c), sq_nonneg (c - a)]
example (a b : ℝ) (ha : 0 ≤ a) (hb : 0 ≤ b) : a ^ 3 + b ^ 3 ≥ a ^ 2 * b + a * b ^ 2 := by
  nlinarith [mul_nonneg (add_nonneg ha hb) (sq_nonneg (a - b))]
```
:::

::: solution exr:auto-aesop-rule
`F4.Od` için bir kural olmadan `aesop` hemen başarısız olur:

```text
error: Tactic `aesop` failed, made no progress
Initial goal:
  ⊢ F4.Od 5
```

Tümce ile hedefi ispatlar ve `aesop?` adımları yazdırır:

```lean
inductive F4.Od : ℕ → Prop
  | one : F4.Od 1
  | step (n : ℕ) : F4.Od n → F4.Od (n + 2)

example : F4.Od 5 := by aesop (add safe constructors F4.Od)
example : F4.Od 5 := by
  apply F4.Od.step
  apply F4.Od.step
  apply F4.Od.one
```

Bir kural, ispatlanabilir bir hedefi asla ispatlanamaz bir hedefe çevirmiyorsa güvenlidir. `step` kurucusu yalnızca `F4.Od (n + 2)` hedefine uygulanır ve `F4.Od n` bırakır. `F4.Od (n + 2)` ispatlanabilirse ispatı `step` ile bitmelidir, çünkü `one` yalnızca `F4.Od 1` ispatlar, bu yüzden `F4.Od n` de ispatlanabilirdir. `one` kurucusu hiç hedef bırakmaz.
:::

::: solution exr:auto-omega-shadows
Alıştırmadaki gösterimle sistemin $y$ için iki alt sınırı, $27 - 11x \le 13y$ ve $7x - 4 \le 9y$, ve iki üst sınırı, $13y \le 45 - 11x$ ve $9y \le 7x + 10$, vardır. Dört çift şunu verir:

| çift | gerçek gölge | karanlık gölge |
| --- | --- | --- |
| $27 - 11x \le 13 y$, $13 y \le 45 - 11x$ | $234 \ge 0$ | $234 \ge 144$ |
| $27 - 11x \le 13 y$, $9 y \le 7x + 10$ | $190x \ge 113$ | $190x \ge 209$ |
| $7x - 4 \le 9 y$, $13 y \le 45 - 11x$ | $190x \le 457$ | $190x \le 361$ |
| $7x - 4 \le 9 y$, $9 y \le 7x + 10$ | $126 \ge 0$ | $126 \ge 64$ |

Gerçek gölge, 1 ve 2 tam sayılarını içeren $113/190 \le x \le 457/190$ aralığıdır. Karanlık gölge, hiçbir tam sayı içermeyen, yaklaşık $1.1$ ile $1.9$ arasındaki $209/190 \le x \le 361/190$ aralığıdır. Karanlık gölgede bir tam sayı noktası bir çözümün var olduğunu ispatlardı, boş bir gerçek gölge ise hiç çözüm olmadığını ispatlardı. Burada ikisi de geçerli değildir, bu yüzden Omega testi gri gölgeyi aramalıdır: her biri $y$ için bir denklem içeren ve onu tam olarak çözdüğü, daha küçük problemlerden oluşan sonlu bir küme. Sabitlenmiş sürümdeki Lean `omega` taktiğinde, belgelerinin söylediği gibi, ne karanlık ne de gri gölge vardır. Gerçek gölgede bir çelişki bulamaz, bu yüzden olası bir karşı örnek bildirir.
:::

::: solution exr:auto-grind-congruence
Terimler $a, f(a), f^2(a), f^3(a), f^4(a), f^5(a)$'dir ve başlangıçta her biri kendi sınıfındadır.

1. $f^3(a) = a$ hipotezi $\{a, f^3(a)\}$ sınıfını oluşturur.
2. Kongrüans: $f^3(a)$ ve $a$ aynı sınıftadır, bu yüzden $f^4(a)$ ve $f(a)$ da öyledir: $\{f(a), f^4(a)\}$.
3. Kongrüans: $f^4(a)$ ve $f(a)$ aynı sınıftadır, bu yüzden $f^5(a)$ ve $f^2(a)$ da öyledir: $\{f^2(a), f^5(a)\}$.
4. $f^5(a) = a$ hipotezi $\{a, f^2(a), f^3(a), f^5(a)\}$ sınıfını oluşturur.
5. Kongrüans: $f^2(a)$ ve $a$ aynı sınıftadır, bu yüzden $f^3(a)$ ve $f(a)$ da öyledir. Artık altı terimin hepsi tek sınıftadır, yani $f(a) = a$.

Sağlamlık: adımlar üzerinde tümevarımla, bir sınıfın herhangi iki teriminin hipotezlerle ve dört kuralla eşit olduğunu ispatlarız. Başlangıçta her sınıfın bir terimi vardır ve $t = t$ yansımayla geçerlidir. Bir $s = t$ hipoteziyle yapılan birleştirme, $s$'nin sınıfıyla $t$'nin sınıfını oluşturur. İlk sınıftan $u$ ve ikinci sınıftan $v$ için tümevarımla $u = s$ ve $t = v$ geçerlidir ve $u = v$ geçişkenlikle çıkar. Kongrüansla yapılan birleştirme, $f(s)$ ve $f(t)$ sınıflarını birleştirir, burada $s = t$ tümevarımla geçerlidir; kongrüans $f(s) = f(t)$ verir ve gerisi öncekiyle aynıdır. Simetri, denklemleri öbür yönde verir.
:::
