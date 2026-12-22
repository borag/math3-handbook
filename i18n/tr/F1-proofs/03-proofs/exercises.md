---
title: Alıştırmalar
source: content/F1-proofs/03-proofs/exercises.md
source_hash: "2d5b7f1f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pf-parity-facts {level=1}
$m$ ve $n$ birer tam sayı olsun. Her önermeyi @def:even ve @def:odd kullanarak ispatlayın.

1. $m$ çift ise $mn$ çifttir.
2. $m$ çift ve $n$ tek ise $m + n$ tektir.
3. $n$ tek ise $n + 1$ çifttir.
4. $m$ ve $n$ tek ise $m - n$ çifttir.
5. $n$ çift ise $-n$ çifttir.
:::

::: exercise exr:pf-odd-square {level=1}
@prop:pf-odd-product kullanmadan, tek sayı olan bir tam sayının karesinin tek sayı olduğunu doğrudan ispatlayın. Sonra tek sayı olan her $n$ tam sayısı için $n^2 + 3n$ sayısının çift sayı olduğunu ispatlayın.
:::

::: exercise exr:sum-of-two-evens {level=1 lean=true}
İki çift tam sayının toplamının çift olduğunu gösterin. Önce ispatı kâğıda yazın. Sonra aşağıdaki Lean ispatını tamamlayın. @sec:proofs-in-lean kısmındaki ilk listeyi örnek alın.

```lean
example : ∀ m n : ℤ, Even m → Even n → Even (m + n) := by
  intro m n hm hn
  sorry
```

Mathlib'in `Even m` ifadesini “`m = r + r` olacak şekilde bir `r` vardır” diye yazdığını hatırlayın.
:::

::: exercise exr:pf-write-contrapositive {level=1}
Her önermenin karşıt tersini yazın. Sonra iki biçimden hangisinin ispatının daha kolay olduğunu söyleyin ve onu ispatlayın.

1. $n^2$ tek sayı ise $n$ tek sayıdır.
2. $3n + 1$ çift ise $n$ tektir.
3. $x$ bir gerçek sayı olsun. $x^2 + x < 0$ ise $x < 0$ olur.
:::

::: exercise exr:pf-find-counterexamples {level=1}
Her önerme için bir karşı örnek verin.

1. Her $n$ doğal sayısı için $2^n + 1$ sayısı asaldır.
2. Bütün $a$ ve $b$ tam sayıları için, $a$, $b^2$'yi bölüyorsa $a$, $b$'yi böler.
3. Her $x > 0$ gerçek sayısı için $\frac1x \le x$.
4. 2'den büyük her çift sayı, iki farklı asalın toplamıdır.
:::

::: exercise exr:pf-lean-change-line {level=1 lean=true}
İşte @sec:proofs-in-lean kısmındaki ilk liste.

```lean
example : ∀ m n : ℤ, Odd m → Odd n → Even (m + n) := by
  intro m n hm hn
  rcases hm with ⟨k, hk⟩
  rcases hn with ⟨l, hl⟩
  exact ⟨k + l + 1, by omega⟩
```

Önermeyi ve bir satırı daha değiştirin, öyle ki ispat şunu göstersin:

1. iki tek tam sayının $m - n$ farkı çifttir;
2. $m$ ve $n$ tek olduğunda $m + n + 4$ sayısı çifttir.
:::

::: exercise exr:pf-sqrt-three {level=2}
$x^2 = 3$ olan bir rasyonel $x$ sayısının olmadığını ispatlayın. Önce $n^2$ sayısı 3'ün katı ise $n$'nin de 3'ün katı olduğunu ispatlayın. Karşıt tersi ve $n = 3k + 1$ ile $n = 3k + 2$ durumlarını kullanın.
:::

::: exercise exr:pf-sqrt-six {level=2}
$x^2 = 6$ olan bir rasyonel $x$ sayısının olmadığını ispatlayın.
:::

::: exercise exr:pf-two-and-three {level=2}
$2^a = 3^b$ olan pozitif $a$ ve $b$ tam sayılarının olmadığını ispatlayın.
:::

::: exercise exr:pf-squares-mod-three {level=2}
Her tam sayının karesinin, bir $j$ tam sayısı için $3j$ veya $3j + 1$ biçiminde olduğunu ispatlayın. Buradan, $3j + 2$ biçimindeki hiçbir tam sayının bir kare olmadığını çıkarın.
:::

::: exercise exr:pf-fourth-powers {level=2}
Bir $n$ tam sayısının dördüncü kuvveti $n^4$ sayısının 0, 1, 5 veya 6 basamağıyla bittiğini ispatlayın. @ex:pf-last-digit örneğindeki gibi tüketme yoluyla ispat kullanın.
:::

::: exercise exr:pf-find-the-error {level=2}
Her “ispat”ta bir hata var. Hatayı bulun ve iddianın doğru olup olmadığını söyleyin.

1. İddia: iki tek tam sayının çarpımı bir karedir. İspat: $m = 2k + 1$ ve $n = 2k + 1$ olsun. O zaman $mn = (2k + 1)^2$ olur ve bu bir karedir.
2. İddia: $n^2$ sayısı 4'ün katı ise $n$ de 4'ün katıdır. İspat: $n = 4k$ ise $n^2 = 16k^2 = 4(4k^2)$ olur.
3. İddia: her $n$ tam sayısı için $n^2 \ge n$. İspat: $n = 0, 1, 2, 3$ için $0 \ge 0$, $1 \ge 1$, $4 \ge 2$ ve $9 \ge 3$ buluruz.
:::

::: exercise exr:pf-lean-parity {level=2 lean=true}
Her Lean ispatını tamamlayın. Bir hipotezi parçalamak için `rcases`, bir tanık vermek için `exact`, denklem için de `omega` ya da `ring` kullanın.

```lean
example (n : ℤ) (h : Odd n) : Odd (n + 2) := by
  sorry

example (n : ℤ) (h : Even n) : Even (n * n) := by
  sorry

example (n : ℤ) : Odd (2 * n + 7) := by
  sorry
```
:::

::: exercise exr:pf-sqrt2-plus-sqrt3 {level=3}
$\sqrt2 + \sqrt3$ sayısının irrasyonel olduğunu ispatlayın. @thm:no-rational-square-two ve @exr:pf-sqrt-six kullanabilirsiniz.
:::

::: exercise exr:pf-four-consecutive {level=3}
Ardışık dört tam sayının çarpımına bir eklenince bir kare elde edildiğini ispatlayın: her $n$ tam sayısı için $n(n + 1)(n + 2)(n + 3) + 1$ bir karedir. Önce $n = 1, 2, 3$ için kareyi bulun.
:::

::: exercise exr:pf-sum-of-two-squares {level=3}
$4j + 3$ biçimindeki hiçbir tam sayının, iki tam sayının karesinin toplamı olmadığını ispatlayın.
:::

::: exercise exr:pf-primes-six {level=3}
3'ten büyük her asal sayının, bir $k$ tam sayısı için $6k + 1$ veya $6k + 5$ biçiminde olduğunu ispatlayın. Karşıtı doğru mu?
:::

::: exercise exr:pf-irrational-power {level=4 source=jarden1953}
$a^b$ rasyonel olacak şekilde $a$ ve $b$ irrasyonel sayılarının var olduğunu ispatlayın. $\sqrt2^{\sqrt2}$ sayısını düşünün. Bu sayı ya rasyoneldir ya da irrasyoneldir. Her durumda $a$ ve $b$ sayılarını bulun.

Sonra ispatın iki durumdan hangisinin geçerli olduğunu neden söylemediğini açıklayın. Bu türden bir ispat, bir nesnenin var olduğunu o nesneyi vermeden gösterir.
:::

## Konuşalım

- Bir milyon kontrolün iki tek sayının toplamının çift olduğunu neden ispatlamadığını, ama açılıştaki noktaların neden ispatladığını bir arkadaşınıza açıklayın.
- Bir okul kitabından, hem doğrudan hem de karşıt tersle ispatlayabileceğiniz bir önerme bulun. Hangi ispatı tercih edersiniz ve neden?
- Bazı matematikçiler bir varlık ispatını yalnızca nesneyi verdiğinde kabul eder. @exr:pf-irrational-power alıştırmasını bu açıdan tartışın.
- Bilgisayarla tüketme yoluyla ispatta milyonlarca durum olabilir. Böyle bir ispata güvenir miydiniz? Neyi kontrol etmek isterdiniz?
- Bir arkadaşınızla tartışın: bilinen bir ispatı olmayan bir önerme ile yanlış bir önerme arasındaki fark nedir?
