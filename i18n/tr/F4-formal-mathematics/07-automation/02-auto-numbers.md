---
title: Sayılar
source: content/F4-formal-mathematics/07-automation/02-auto-numbers.md
source_hash: "9546be96"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kâğıt üzerindeki bir ispat “$2^{10} = 1024$ olduğundan” ya da “97 asal olduğundan” der ve devam eder. Lean'de `1024` gibi bir sayı terimi, öteki terimler gibi bir terimdir ve sayılar arasındaki bir eşitliğin ispata ihtiyacı vardır. Bu kısım, bu tür ispatları hesaplayan taktikleri ve tam sayılar üzerinde doğrusal aritmetiğe karar veren `omega` taktiğini verir.

## norm_num

`norm_num` taktiği, aritmetik işlemleriyle sayılardan kurulan ifadeleri, bu işlemlerin anlamlı olduğu her tipte hesaplar:

```lean
example : (2 : ℝ) ^ 10 = 1024 := by norm_num
example : (3 : ℚ) / 4 + 1 / 4 = 1 := by norm_num
example : (17 : ℤ) ∣ 289 := by norm_num
example : Nat.Prime 97 := by norm_num
example : ¬ Nat.Prime 91 := by norm_num
```

Hesabın her adımını bir lemmayla ispatlar ve sayılarla, sıfırın ardılları olarak değil, makinenin sakladığı biçimde hesap yapar. Çekirdeğin bu sayılar üzerinde hızlı, yerleşik işlemleri vardır, bu yüzden ispatın denetimi de hızlıdır. Mathlib daha fazla fonksiyon için eklentiler sunar. `Nat.Prime` için eklenti, sayının 1'den büyük en küçük çarpanını bir ispatla birlikte hesaplar. Bu çarpan sayının kendisiyse sayı asaldır. $91 = 7 \cdot 13$ için çarpan 7'dir. Bu eklentiyle `norm_num`, bu kitabın sunucusunda 1 000 003'ün asal olduğunu, Kısım 7.6'daki iş ölçüsü olan 1000 heartbeat sınırı içinde ispatladı.

`norm_num` ayrıca `simp`'i simp kümesiyle çalıştırır, bu yüzden `x + 0 * 3 = x` gibi sayıları ve değişkenleri karıştıran birçok hedefi kapatır. `simp`'te olduğu gibi, ona daha fazla lemma vermek için `norm_num [h]` kullanın.

## decide

Kısım 4.7'de `Decidable` sınıfıyla tanıştınız. Bir `Decidable p` tip sınıfı örneği, `p`'nin ispatını ya da `¬ p`'nin ispatını döndüren bir algoritmadır. `decide` taktiği bu algoritmayı çekirdekte çalıştırır. Cevap “doğru” olduğunda `p`'nin ispatı sonuçtur:

```lean
example : 2 ^ 10 = 1024 := by decide
example : ∀ n < 10, n * n < 100 := by decide
example : Nat.Prime 97 := by decide
```

İkinci hedef sınırlı bir aralık üzerinde niceleme yapar ve tip sınıfı örneği on durumu tek tek denetler. Çekirdek tanımları açarak hesap yapar, bu yavaştır ve `decide` bir sınırda durur. `Nat.Prime 1009` için `maximum recursion depth has been reached` hatasıyla başarısız oldu. `decide +kernel` biçimi, ayrıntılandırıcının ilk değerlendirmesini atlar ve doğrudan çekirdeğe sorar; `Nat.Prime 1009`'u bu sınır olmadan ispatladı. Büyük sayılar için `norm_num` daha iyi bir araçtır.

`decide`, serbest değişken içermeyen bir hedefe ve bir `Decidable` tip sınıfı örneğine ihtiyaç duyar. `ℝ` tipinde serbest bir değişken içeren bir hedefte ikisi de yoktur:

```text
example (x : ℝ) : x ^ 2 = 4 → x = 2 := by decide
error: Expected type must not contain free variables
  x ^ 2 = 4 → x = 2
```

Bu iki taktik, otomasyonun iki fikrini gösterir. `norm_num` bir ispatı lemmalardan adım adım kurar. `decide`, doğruluğu bir teorem olan bir algoritmayı çalıştırır ve çekirdek teoremi elinde tuttuğu için sonuca güvenir. Sonraki tanım ikinci fikri kapsar.

::: definition def:auto-decision-procedure (Karar yöntemi) {lean="none: a notion about algorithms and classes of statements, not one declaration"}
Bir önerme sınıfı için **karar yöntemi** (decision procedure), sınıftan bir önerme alan, sonlu sayıda adımdan sonra duran ve ancak ve ancak önerme doğru ise “doğru” cevabını veren bir algoritmadır. Lean'de karar yöntemi, “doğru” cevabını verdiğinde bir ispat da döndüren bir taktiktir.
:::

## omega

`omega` taktiği, `ℕ` ve `ℤ` üzerinde doğrusal aritmetiğe karar verir. Hedefleri ve hipotezleri, tam sayı değişkenlerinden oluşan doğrusal ifadeler arasındaki eşitlikler, eşitsizlikler ve sabitlere bölünebilmedir. Doğrusal ifade, sabitlerle değişkenlerin çarpımlarının toplamıdır. `omega` ayrıca bir sabite göre `/` ve `%` işlemlerini ve sıfırda duran `ℕ` çıkarmasını bilir:

```lean
example (n : ℕ) (h : n % 2 = 1) : (n + 1) % 2 = 0 := by omega
example (a b : ℕ) (h : a ≤ b) : b - a + a = b := by omega
example (a b : ℕ) (h : a - b = 3) : a = b + 3 := by omega
example (x y : ℤ) (h1 : 2 * x + 3 * y = 7) (h2 : x - y = 1) : x = 2 := by omega
example (x : ℤ) (h : 3 * x = 5) : False := by omega
```

Son hedef `ℚ` üzerinde yanlıştır, çünkü orada $x = 5/3$ alınabilir; ama `ℤ` üzerinde doğrudur ve `omega` farkı bilir. `ℕ` içindeki bir `b - a` çıkarması için `omega`, $a \le b$ ve $b < a$ durumlarına ayrılır; bu durumlarda `b - a`, $b - a$ ya da $0$ olur.

`omega` başarısız olduğunda, okuyabildiği hipotezleri sağlayan ama hedefi sağlamayan değişken değerlerini yazdırır. İki değişkenin her çarpımı ya da doğrusal olmayan her terim, `omega` için bir atomdur: hakkında hiçbir şey bilmediği yeni bir değişkendir. Burada `a * b`'yi böyle bir atom olarak okur:

```text
example (a b : ℕ) (h : a * b = 6) : a ≤ 6 := by omega
error: omega could not prove the goal:
a possible counterexample may satisfy the constraints
  c ≥ 7
where
 c := ↑a
```

`ℝ` üzerinde `omega` hiçbir şey okumaz ve `No usable constraints found` der. Gerçek sayılar için Kısım 7.4'teki `linarith`'i kullanın.

Tam sayılar üzerindeki doğrusal aritmetiğin bir karar yöntemi vardır. Bu, mantığın eski bir teoremidir.

::: proposition prop:auto-presburger (Presburger) {lean="none: a theorem about a first-order theory; its proof by quantifier elimination belongs to F8"}
Değişkenlerden, $0$ ve $1$ sabitlerinden, toplamadan, $<$ sıralamasından ve mantıksal bağlaçlarla niceleyicilerden kurulan, tam sayılar hakkındaki birinci mertebeden önermeler için bir karar yöntemi vardır. İki değişkenin çarpımına izin verilmez.
:::

Presburger bunu 1929'da niceleyicileri teker teker yok ederek ispatladı [@presburger1929]. Çarpma ile birlikte hiçbir karar yöntemi yoktur; bunu F2'nin ifade ettiği ve F5'in ispatladığı eksiklik teoremi gösterir. `omega`, içinde niceleyici bulunmayan önermeleri ele alır; bunlar ispatlarda sık görülenlerdir. Kısım 7.6, Lean'in `omega`'sının bunların hepsine bile henüz karar vermediğini gösterir.

## Zorlamalar

`n : ℕ` sayısı ile `(n : ℤ)` sayısı farklı terimlerdir. İkincisi, `n`'nin `ℤ`'ye zorlamasıdır ve hedef gösteriminde `↑n` diye yazılır. Bir ispat çoğu zaman `ℕ`, `ℤ`, `ℚ` ve `ℝ` arasında gider gelir ve zorlamalar öteki taktiklerin işini zorlaştırır. `push_cast` taktiği, zorlamaları `Nat.cast_add` gibi lemmalarla içe doğru taşır; böylece zorlama değişkenlerin üzerinde durur:

```lean
example (n : ℕ) : ((n + 1 : ℕ) : ℤ) = (n : ℤ) + 1 := by push_cast; ring
```

`norm_cast` taktiği onları dışa doğru taşır ve `exact_mod_cast h`, hedeften yalnızca zorlamalar bakımından ayrılan bir `h` hipoteziyle hedefi kapatır:

```lean
example (a b : ℕ) (h : (a : ℤ) + 2 = b) : a + 2 = b := by exact_mod_cast h
example (a b : ℕ) (h : a + 2 = b) : (a : ℝ) + 2 = b := by exact_mod_cast h
```

`ℕ`'den `ℤ`'ye bir zorlama toplamayı ve çarpmayı korur. Çıkarma farklıdır: `((5 - 7 : ℕ) : ℤ)` sayısı $-2$ değil, $0$'dır. Bu yüzden `push_cast`, bir zorlamayı `a - b` içine ancak $b \le a$ olduğunu ispatlayabildiğinde taşır. Ona hipotezi verin ya da doğal sayıların çıkarma kuralını bilen `omega`'yı kullanın:

```lean
example (a b : ℕ) (h : b ≤ a) : ((a - b : ℕ) : ℤ) = (a : ℤ) - (b : ℤ) := by push_cast [h]; ring
example (a b : ℕ) (h : b ≤ a) : ((a - b : ℕ) : ℤ) = (a : ℤ) - (b : ℤ) := by omega
```

`[h]` olmadan `push_cast` zorlamayı `a - b` üzerinde bırakır ve `ring` bu kez `↑(a - b) = ↑a - ↑b` hedefinde başarısız olur.

::: check chk:auto-numbers
1. `norm_num` ikisini de ispatlarken, `decide` neden `Nat.Prime 97`'yi ispatlıyor ama `Nat.Prime 1009`'da duruyor?
2. `omega`, `∀ x : ℤ, 2 * x ≠ 1` önermesini ispatlar mı? `(x : ℤ) * x ≥ 0` önermesini ispatlar mı? Neden?
3. `((a - b : ℕ) : ℤ) = (a : ℤ) - (b : ℤ)` her `a b : ℕ` için doğru mudur?
:::
