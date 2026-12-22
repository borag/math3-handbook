---
title: Alıştırmalar
source: content/F1-proofs/08-integers/exercises.md
source_hash: "bdf0d34c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:div-gcd-by-hand {level=1}
Her ikili için en büyük ortak böleni @alg:euclid ile hesaplayın, sonra genişletilmiş algoritmayla $ax + by = \gcd(a, b)$ eşitliğini sağlayan $x$ ve $y$ tam sayılarını bulun. Her cevabı kontrol edin.

1. $a = 84$, $b = 60$.
2. $a = 1001$, $b = 221$.
3. $a = 377$, $b = 233$. (Bunlar Fibonacci sayılarıdır; bölme sayısını sayın.)
:::

::: exercise exr:div-division-practice {level=1}
1. $(a, b) = (47, 6)$, $(-47, 6)$, $(0, 6)$ ve $(6, 47)$ için $a$'nın $b$'ye bölümünden elde edilen bölümü ve kalanı bulun.
2. $b < 0$ için $a = qb + r$ ve $0 \leq r < \lvert b \rvert$ koşullarını sağlayan tek bir $q$ ve tek bir $r$ vardır. Bunu @thm:division-algorithm ile ispatlayın ve $a = 47$, $b = -6$ için $q$ ile $r$'yi bulun.
:::

::: exercise exr:div-true-false {level=1}
Doğru mu, yanlış mı? Doğru olan her önermeyi @def:divides ile ispatlayın, yanlış olan her önerme için bir karşı örnek verin.

1. $a \mid b$ ise her $c$ tam sayısı için $a \mid bc$ olur.
2. $a \mid b + c$ ise $a \mid b$ ya da $a \mid c$ olur.
3. $a \mid b$ ve $c \mid d$ ise $ac \mid bd$ olur.
4. $a \mid c$ ve $b \mid c$ ise $ab \mid c$ olur.
5. $a^2 \mid b^2$ ise $a \leq b$ olur.
:::

::: exercise exr:div-bases-convert {level=1}
1. 100 sayısını 2 tabanında, 5 tabanında ve 16 tabanında yazın.
2. $(2101)_3$, $(777)_8$ ve $(BEEF)_{16}$ sayılarını 10 tabanına çevirin.
3. $(1011)_2 + (111)_2$ toplamını 2 tabanında, elde ile basamak basamak yapın ve toplamı 10 tabanında kontrol edin.
:::

::: exercise exr:int-order-proofs {level=1}
@prop:int-order-rules önermesinin 1, 2 ve 4. maddelerini @def:integers ve @def:int-order tanımlarındaki kurallardan ispatlayın.
:::

::: exercise exr:div-gcd-scaling {level=2}
$a$ ve $b$ ikisi birden 0 olmayan tam sayılar olsun ve $d = \gcd(a, b)$ olsun.

1. Her $k \geq 1$ tam sayısı için $\gcd(ka, kb) = k \gcd(a, b)$ olduğunu ispatlayın. @thm:bezout teoremini ve @cor:div-divides-gcd sonucunu kullanın.
2. $\gcd(a/d, b/d) = 1$ olduğunu ispatlayın.
3. $\gcd(4200, 3600)$ değerini Öklid algoritmasını kullanmadan, 1. madde ile hesaplayın.
:::

::: exercise exr:div-fibonacci-coprime {level=2}
$F_n$, @def:fibonacci tanımındaki Fibonacci sayıları olsun.

1. Her $n \geq 1$ için $\gcd(F_{n+1}, F_n) = 1$ olduğunu tümevarımla ispatlayın.
2. Her $n \geq 1$ için @alg:euclid algoritmasının $(F_{n+2}, F_{n+1})$ ikilisi üzerinde tam olarak $n$ bölme yaptığını ispatlayın.
:::

::: exercise exr:div-remainders {level=2}
1. Tek sayı olan her tam sayının karesinin 8'e bölümünden kalanın 1 olduğunu ispatlayın.
2. Her $n$ tam sayısı için $n^3 - n$ sayısının 6 ile bölünebildiğini, $n \bmod 6$ üzerinden durumlara ayırarak ya da @cor:div-coprime-product ile daha kısa bir akıl yürütmeyle ispatlayın.
3. $8k + 7$ biçimindeki hiçbir tam sayının üç karenin toplamı olmadığını ispatlayın. (Önce karelerin 8'e bölümünden kalanlarını bulun.)
:::

::: exercise exr:div-gcd-sum {level=2}
Her $a$, $b$ ve $k$ tam sayısı için $\gcd(a, b) = \gcd(a, b + ka)$ olduğunu ispatlayın. Sonra her $n \geq 1$ tam sayısı için $\gcd(n, 2n + 1)$ ve $\gcd(2n + 1, 3n + 1)$ değerlerini hesaplayın.
:::

::: exercise exr:div-lean-division {level=2 lean=true}
Lean'de tam sayıların bölümü ve kalanı `a / b` ve `a % b` ile yazılır. Mathlib şunları ispatlar: `Int.mul_ediv_add_emod a b : b * (a / b) + a % b = a`, `Int.emod_nonneg a : b ≠ 0 → 0 ≤ a % b` ve `Int.emod_lt_of_pos a : 0 < b → a % b < b`. Bunları kullanarak @thm:division-algorithm teoreminin varlık yarısını ispatlayın:

```lean
theorem div_alg (a b : ℤ) (hb : 0 < b) :
    ∃ q r : ℤ, a = q * b + r ∧ 0 ≤ r ∧ r < b := by
  sorry
```

Tanıkları `refine ⟨a / b, a % b, ?_, ?_, ?_⟩` ile verin ve ilk hedefi `linear_combination` ile kapatın.
:::

::: exercise exr:div-steps-compute {level=2 compute=true}
@sec:gcd kısmındaki `GCD` Go fonksiyonunu kullanın. Bu fonksiyon bölme sayısını da döndürür.

1. Her $n \leq 100$ için, $a \leq n$ olan $a > b \geq 1$ ikilileri arasında en büyük bölme sayısını bulun ve bu sayının, @fig:gcd-steps-cost içindeki resimde olduğu gibi, ancak ve ancak $n$ bir Fibonacci sayısı ise arttığını kontrol edin.
2. $N = 100$, 1000 ve 10000 için bütün $1 \leq b < a \leq N$ ikilileri üzerinden ortalama bölme sayısını bulun. Bu sayı $N$ ile nasıl büyür?
3. $a = 10^{18}$ için algoritmanın olabildiğince çok bölme yapmasını sağlayan bir $b < a$ bulun ve sonucu @prop:div-euclid-halving önermesindeki sınırla karşılaştırın.
:::

::: exercise exr:div-lame {level=3}
Bu alıştırma Lamé teoremini ispatlar. $F_n$ Fibonacci sayıları olsun.

1. @alg:euclid algoritmasının bir $a > b \geq 1$ ikilisi üzerinde $n \geq 1$ bölme yaptığını varsayın. $n$ üzerinden tümevarımla $b \geq F_{n+1}$ ve $a \geq F_{n+2}$ olduğunu ispatlayın.
2. $n \geq 2$ için $F_{n+5} > 10 F_n$ eşitsizliğini kullanarak bölme sayısının en çok $b$'nin ondalık basamak sayısının beş katı olduğunu gösterin.
:::

::: exercise exr:div-all-solutions {level=3}
$a$ ve $b$ ikisi birden 0 olmayan tam sayılar olsun, $d = \gcd(a, b)$ olsun ve $(x_0, y_0)$, $ax + by = c$ denkleminin tam sayılardan oluşan bir çözümü olsun.

1. Tam sayı çözümlerinin, $t \in \mathbb{Z}$ olmak üzere $x = x_0 + (b/d) t$, $y = y_0 - (a/d) t$ ikilileri ve yalnızca bunlar olduğunu ispatlayın. @exr:div-gcd-scaling alıştırmasını ve @lem:div-coprime-divides lemmasını kullanın.
2. $3x + 5y = 1$ ve $252x + 198y = 36$ denklemlerinin bütün tam sayı çözümlerini bulun.
3. $7x + 11y = 100$ denkleminin $x, y \geq 0$ olan bütün çözümlerini bulun.
:::

::: exercise exr:div-gcd-of-powers {level=3}
1. $m = qn + r$ ise bir $s$ tam sayısı için $2^m - 1 = (2^n - 1) \cdot s + (2^r - 1)$ olduğunu ispatlayın.
2. Öklid algoritmasını üsler üzerinde izleyerek $m, n \geq 1$ için $\gcd(2^m - 1, 2^n - 1) = 2^{\gcd(m, n)} - 1$ sonucunu çıkarın.
3. $\gcd(2^{36} - 1, 2^{24} - 1)$ değerini hesaplayın.
:::

::: exercise exr:div-balanced-ternary {level=3}
Negatif olanlar da dâhil her $n$ tam sayısının, $d_i \in \{-1, 0, 1\}$ olmak üzere ve $n \neq 0$ iken $d_k \neq 0$ olacak biçimde, $n = \sum_{i=0}^{k} d_i 3^i$ olarak tek bir biçimde yazılabildiğini ispatlayın. Bölme algoritmasını, $0, 1, 2$ yerine $-1, 0, 1$ kalanlarıyla kullanın. 10 ve $-10$ sayılarını bu biçimde yazın. Bu gösterimler, iki kefeli bir teraziyle 1, 3, 9 ve 27 gramlık ağırlıklar kullanarak nesne tartmak hakkında ne söylüyor?
:::

::: exercise exr:div-lean-gcd {level=3 lean=true}
İşte Lean'de Öklid algoritması ve algoritmanın durduğunun ispatı: ikinci argüman her çağrıda küçülür.

```lean
def euclidGcd (a b : ℕ) : ℕ :=
  if h : b = 0 then a else euclidGcd b (a % b)
termination_by b
decreasing_by exact Nat.mod_lt a (Nat.pos_of_ne_zero h)

#eval euclidGcd 252 198   -- 18

theorem euclidGcd_eq_gcd (a b : ℕ) : euclidGcd a b = Nat.gcd a b := by
  sorry
```

Teoremi, tanımı izleyen `induction a, b using euclidGcd.induct` tümevarımıyla ispatlayın. İkinci durumda, @lem:gcd-step lemmasının Mathlib'deki biçimi olan `Nat.gcd_rec` ile `Nat.gcd_comm` kullanın. `decreasing_by` satırı @thm:euclid-algorithm teoreminin hangi parçasını ispatlar?
:::

::: exercise exr:div-frobenius {level=4 source=ramirezalfonsin2005}
$a$ ve $b$, $a, b \geq 2$ olan aralarında asal tam sayılar olsun. Bir $n$ doğal sayısı, @ex:ind-stamps örneğindeki $a$ ve $b$ sentlik pullarda olduğu gibi, $x$ ve $y$ doğal sayıları için $n = ax + by$ ise ödenebilirdir.

1. $ab - a - b$ sayısının ödenebilir olmadığını ispatlayın.
2. Her $n > ab - a - b$ sayısının ödenebilir olduğunu ispatlayın. $ax + by = n$ denkleminin tam sayılarda bir çözümünden başlayın ve $x$'i $0 \leq x < b$ aralığına taşımak için @exr:div-all-solutions alıştırmasını kullanın.
3. Ödenebilir olmayan doğal sayıların sayısının tam olarak $(a - 1)(b - 1)/2$ olduğunu ispatlayın. $n$ ile $ab - a - b - n$ sayısını eşleyin.
:::

## Konuşalım

- @def:integers tanımındaki kurallar rasyonel sayılar için de geçerlidir. $\mathbb{Q}$ içinde bölme algoritmasında ve en büyük ortak bölende ne bozulur?
- @thm:bezout teoreminin ispatı $x$ ve $y$ sayılarının var olduğunu gösterir, genişletilmiş algoritma ise onları bulur. Hangi ispatı tercih ediyorsunuz ve bir matematikçi neden ikisini de isteyebilir?
- Bir bilgisayar sayıları neden 10 tabanında değil de 2 tabanında saklar? Bu bölümün algoritmalarında 10 tabanında ne değişirdi?
- @prop:div-euclid-halving en çok yaklaşık $2 \log_2 a$ bölme verir, Lamé teoremi ise daha iyi bir sınır verir. Maliyetin sayıların büyüklüğüyle değil, basamak sayısıyla büyümesi neden önemlidir?
