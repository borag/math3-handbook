---
title: Alıştırmalar
source: content/F4-formal-mathematics/06-lemma-search/exercises.md
source_hash: "a1d11072"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:srch-exact-ten {level=1 lean=true}
Her hedef için `exact?` ile bir lemma bulun, sonra `exact?` yerine yazdırdığı satırı koyun. Hedef aksini söylemedikçe değişkenler gerçek sayılardır. (a) $|a \cdot b| = |a| \cdot |b|$. (b) $a \le |a|$. (c) $0 < e^x$. (d) $a < b \to e^a < e^b$. (e) $0 \le \sqrt{x}$. (f) $\ln 1 = 0$. (g) $n : \mathbb{N}$ için $n < n + 1$. (h) $m, n : \mathbb{N}$ için $\gcd(m, n) \mid m$. (i) doğal sayılardan oluşan sonlu bir $s$ kümesi için $s \subseteq t \to |s| \le |t|$. (j) $\min(a, b) \le a$.
:::

::: exercise exr:srch-loogle-five {level=1}
Her olgu için bir Loogle sorgusu yazın, çalıştırın ve bulduğu adı verin. (a) Üstel fonksiyonun bir toplamdaki değerinin, toplananlardaki değerlerin çarpımı olması. (b) Logaritmanın $(0, \infty)$ üzerinde kesin artan olması, bir `↔` olarak. (c) Bir çarpımı bölen bir asalın çarpanlardan birini bölmesi. (d) Bir farkın mutlak değerinin simetrik olması. (e) Pozitif bir doğal sayının her böleninin en çok o sayı olması. Her sorgu için ilk adımı kaç bildirimin geçtiğini söyleyin.
:::

::: exercise exr:srch-guess-family {level=1 lean=true}
`Real.add_one_le_exp` lemması $x + 1 \le e^x$ önermesini ifade eder. Şu komşularının adlarını tahmin edin ve her tahmini `#check` ile kontrol edin: (a) $x \ne 0$ için $x + 1 < e^x$; (b) $0 < e^x$; (c) $e^a \le e^b \leftrightarrow a \le b$; (d) $e^a < e^b \leftrightarrow a < b$.
:::

::: exercise exr:srch-rw-choose {level=1 lean=true}
Gerçek sayılar için `(a + b) * c = c * (a + b)` hedefinde `rw?` çalıştırın. Hangi lemmayı öneriyor ve bu neden tuhaf bir seçim? Kendiniz hangi yeniden yazmayı yazardınız?
:::

::: exercise exr:srch-f1-steps {level=2 lean=true}
F1'in sonsuz sayıda asal olduğuna ilişkin ispatı, $n! + 1$ sayısının bir asal çarpanı $p$'yi alır ve $p > n$ olduğunu gösterir. Bu bölümün yöntemleriyle her adım için bir lemma bulun ve her hedefi tek satırda ispatlayın.

```text
example (n : ℕ) : 0 < n ! := sorry
example (n : ℕ) : n ! + 1 ≠ 1 := sorry
example (m : ℕ) (h : m ≠ 1) : (Nat.minFac m).Prime := sorry
example (m : ℕ) : Nat.minFac m ∣ m := sorry
example (p n : ℕ) (hp : 0 < p) (h : p ≤ n) : p ∣ n ! := sorry
```

`n !` gösterimi için hedeflerin üstüne `open Nat` yazın.
:::

::: exercise exr:srch-missing-style {level=2 lean=true}
Gerçek $x$ için $0 < x^2 + x + 1$ olgusunun Mathlib'de bulunmadığını `exact?` ile ve bir Loogle sorgusuyla gösterin. Onu `nlinarith` ve bir kareler toplamıyla ispatlayın. Sonra onu Mathlib tarzında yazın: en genel tipinde, adlandırma kurallarına uygun bir adla, bir docstring ile ve kendi ad alanınızda.
:::

::: exercise exr:srch-apply-read {level=2 lean=true}
Doğal sayılar için `a ^ 2 + 1 < b ^ 2 + 1` hedefinde, `h : a < b` varken `apply?` çalıştırın. İlk on öneri arasında yanlış bir hedef bırakanları işaretleyin. Yalnızca doğru hedefler bırakan birini seçin ve ispatı bitirin.
:::

::: exercise exr:srch-worked-exp {level=2 lean=true}
N1, $e^x > 1 + x$ eşitsizliğinden $\ln(1 + x) < x$ sonucunu ispatlar. Bu yolu Lean'de izleyin. `Real.add_one_lt_exp` ile başlayın ve $1 + x > 0$ için $1 + x < e^x$ eşitsizliğini $\ln(1 + x) < x$ eşitsizliğine çeviren lemmayı bir arama ile bulun. İspatınızın uzunluğunu Kısım 6.6'daki ispatın uzunluğuyla karşılaştırın.
:::

::: exercise exr:srch-unify {level=2}
Bir hedef ve bir lemmanın sonucundan oluşan her çift için, onları birleştiren bilinmeyenlerin değerlerini verin ya da neden böyle değerlerin olmadığını söyleyin. (a) `a * c ≤ b * c` ve `?a * ?c ≤ ?b * ?c`. (b) `2 * x = x + x` ve `2 * ?a = ?a + ?a`. (c) `x + x = 2 * x` ve `2 * ?a = ?a + ?a`. (d) `Real.log (x * y) = Real.log x + Real.log y` ve `Real.log (?a * ?b) = Real.log ?a + Real.log ?b`. (e) `Real.log (1 + x) < x` ve `Real.log ?y < ?y - 1`. Bir denklemin iki tarafının yerini değiştirmeyi de hesaba katarsak `exact?` bunlardan hangilerini yine de kapatabilir?
:::

::: exercise exr:srch-words-translate {level=2 lean=true}
Her olguyu bir Lean önermesi olarak yazın, lemmasını herhangi bir yöntemle bulun ve adını verin. (a) İki birebir fonksiyonun bileşkesi birebirdir. (b) Bir asal, iki doğal sayının çarpımını ancak ve ancak onlardan birini bölüyorsa böler. (c) $x^2$'nin karekökü $|x|$'tir. (d) $\mathbb{R}$'den $\mathbb{R}$'ye iki sürekli fonksiyonun toplamı süreklidir.
:::

::: exercise exr:srch-a1-fact {level=3 lean=true}
A1, sonlu boyutlu bir uzay üzerindeki bir $T \colon V \to V$ doğrusal dönüşümünün ancak ve ancak örten ise birebir olduğunu ispatlar. Bu olguyu Mathlib'de, adını kullanmadan, arayarak bulun. Denediğiniz her sorguyu ve sonucunu yazın, sonra olguyu bir `K` cismi ve bir `V` uzayı için Lean'de ifade edin ve lemma ile ispatlayın.
:::

::: exercise exr:srch-time-imports {level=3 lean=true}
Bir dosyadaki ilk `exact?` çağrısının süresini, doğal sayılar için `a + c ≤ b + c` hedefinde bir kez `import Mathlib` ile, bir kez `import Mathlib.Order.Basic` ile ölçün. Sonra her dosyaya başka bir hedefle ikinci bir `exact?` koyun. İkinci aramanın neden birincisinden daha ucuz olduğunu Kısım 6.2'deki adımlarla açıklayın.
:::

::: exercise exr:srch-generalize {level=3 lean=true}
Gerçek sayılar için $2ab \le a^2 + b^2$ eşitsizliğini ispatlayın. Sonra ispatınızın çalıştığı en genel tipi bulun, lemmayı orada adlandırma kurallarına uygun bir adla ifade edin ve Mathlib'de arayın. Orada varsa, adını ve sınıflarını sizinkilerle karşılaştırın.
:::

::: exercise exr:srch-discrimination-tree {level=4 source=lean2026librarysearch}
Lean 4'teki kütüphane aramasının kaynağını (`v4.36.0` etiketindeki `src/Lean/Meta/Tactic/LibrarySearch.lean`) ve kullandığı ayrım ağaçlarını okuyun. Ağacın bir lemmanın sonucunu nasıl sakladığını bir sayfada açıklayın. Sonucu yalnızca `?p` gibi bir bilinmeyen olan bir lemmanın neden özel bir özen istediğini ve aramanın bir `↔` ile ne yaptığını söyleyin.
:::

::: exercise exr:srch-history {level=4 source=mathlib2020}
2020 tarihli Mathlib makalesi, Lean 3'teki bazı arama taktiklerinin başarılı bir aramanın izini bildirebildiğini, böylece çağrının kendi yerine geçebildiğini söyler. Bu pasajı okuyun. Sonra onu `exact?`, `apply?` ve `simp?` taktiklerinin Lean 4'te yazdırdıklarıyla karşılaştırın ve kendi yerine geçen çağrıların kazancı ve sınırları üzerine bir sayfa yazın.
:::
