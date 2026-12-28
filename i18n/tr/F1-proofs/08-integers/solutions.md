---
title: Çözümler
source: content/F1-proofs/08-integers/solutions.md
source_hash: "9111a7d6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:div-integers
1. Doğal sayılarda kural 5 geçersizdir: $-1$ diye bir doğal sayı yoktur. Rasyonel sayılarda kural 8 geçersizdir: pozitif rasyonel sayılar kümesinin en küçük elemanı yoktur.
2. Kural 3 gereğince $(a + b)^2 = (a + b)a + (a + b)b$ olur (çarpanı sola almak için kural 1 kullanılır). Yine kural 1 ve 3 gereğince bu, $a^2 + ba + ab + b^2$ eder. Kural 1, $ba = ab$ verir; kural 2 de $ab + ab$ toplamını gruplamamızı sağlar. Son olarak kural 4 ve 3 gereğince $ab + ab = ab \cdot 1 + ab \cdot 1 = ab(1 + 1) = 2ab$ olur.
3. Kural 1, 2 ve 5 gereğince $(b + d) - (a + c) = (b - a) + (d - c)$ olur. $b - a$ ve $d - c$ sayılarının ikisi de pozitif ya da 0'dır. İkisi de pozitifse toplam kural 6 gereğince pozitiftir. Biri 0 ise toplam diğerine eşittir. Böylece toplam pozitif ya da 0'dır, bu da $a + c \leq b + d$ demektir.
:::

::: answer chk:div-divides
1. Evet, çünkü $20 = (-4)(-5)$. Hayır, çünkü $-4 = 20k$ olması $0 < \lvert k \rvert < 1$ gerektirirdi. Evet, çünkü $0 = 0 \cdot 0$.
2. 18: 1, 2, 3, 6, 9, 18. 30: 1, 2, 3, 5, 6, 10, 15, 30. Ortak olanlar: 1, 2, 3, 6.
3. $b = ak$ ise $b^2 = a^2 k^2$ olur.
4. $a = 2$, $b = 1$, $c = 1$.
:::

::: answer chk:div-division
1. $100 = 14 \cdot 7 + 2$, yani $q = 14$ ve $r = 2$. $-100 = (-15) \cdot 7 + 5$, yani $q = -15$ ve $r = 5$.
2. $q = -\lvert a \rvert$ seçimi $a - qb = a + \lvert a \rvert b$ yapar ve bu sayı en az $a + \lvert a \rvert \geq 0$ kadardır. $a = -7$ ve $b = 5$ için: $q = -7$ seçimi $-7 + 35 = 28 \geq 0$ verir, yani $28 \in S$.
3. $n \bmod 2 = 0$ ise $n = 2k$ ve $n(n + 1) = 2k(n + 1)$ olur. $n \bmod 2 = 1$ ise $n + 1 = 2k + 2 = 2(k + 1)$ ve $n(n + 1) = 2n(k + 1)$ olur. Her iki durumda da çarpım 2'nin katıdır.
:::

::: answer chk:div-gcd
1. 36'nın bölenleri 1, 2, 3, 4, 6, 9, 12, 18, 36'dır ve bunlardan 84'ü bölen en büyüğü 12'dir. Algoritmayla: $84 = 2 \cdot 36 + 12$ ve $36 = 3 \cdot 12 + 0$, yani en büyük ortak bölen 12'dir.
2. $13 = 0 \cdot 21 + 13$, bu yüzden ilk tur $(13, 21)$ ikilisini $(21, 13)$ ikilisine çevirir. Sayıların yerini değiştirir ve fazladan bir bölmeye mal olur.
3. $(55, 34)$ için sekiz: kalanlar 21, 13, 8, 5, 3, 2, 1, 0'dır. $(55, 33)$ için üç: kalanlar 22, 11, 0'dır.
4. $n + 1 = 1 \cdot n + 1$, bu yüzden @lem:gcd-step gereğince $\gcd(n + 1, n) = \gcd(n, 1) = 1$ olur.
:::

::: answer chk:div-bezout
1. Bölmeler $21 = 13 + 8$, $13 = 8 + 5$, $8 = 5 + 3$, $5 = 3 + 2$ ve $3 = 2 + 1$'dir. Genişletilmiş algoritma $x = 5$ ve $y = -8$ verir: $105 - 104 = 1$.
2. $\gcd(6, 15) = 3$. $3 \mid 9$ olduğu için birincinin çözümü vardır, örneğin $x = -6$, $y = 3$. $3 \nmid 10$ olduğu için ikincinin çözümü yoktur (@prop:div-linear-solvable).
3. $\gcd(21, 6) = 3$, bu yüzden $\operatorname{lcm}(21, 6) = 126 / 3 = 42$.
4. $d$, $a$ ile $a + b$ sayılarının bir ortak böleni olsun. O zaman $d \mid (a + b) - a = b$, yani $d$, $a$ ile $b$ sayılarının bir ortak bölenidir ve $d \mid 1$ olur. Demek ki $\gcd(a, a + b) = 1$.
:::

::: answer chk:div-bases
1. $45 = (101101)_2 = (140)_5$.
2. $(2101)_3$: $2 \to 2 \cdot 3 + 1 = 7 \to 7 \cdot 3 + 0 = 21 \to 21 \cdot 3 + 1 = 64$. $(777)_8$: $7 \to 63 \to 511$.
3. $2^{20} = (1 0 \dots 0)_2$ ve sonunda yirmi sıfır vardır, yani 21 basamaklıdır. $2^{20} = 4^{10}$ olduğundan 4 tabanında 11 basamaklıdır.
:::

## Alıştırmalar

::: solution exr:div-gcd-by-hand
1. $84 = 60 + 24$, $60 = 2 \cdot 24 + 12$, $24 = 2 \cdot 12$. Yani en büyük ortak bölen 12'dir ve $84 \cdot (-2) + 60 \cdot 3 = -168 + 180 = 12$.
2. $1001 = 4 \cdot 221 + 117$, $221 = 117 + 104$, $117 = 104 + 13$, $104 = 8 \cdot 13$. Yani en büyük ortak bölen 13'tür ve $1001 \cdot 2 + 221 \cdot (-9) = 2002 - 1989 = 13$.
3. Sonuncusu dışındaki bütün bölümler 1'dir ve kalanlar 144, 89, 55, ..., 1, 0 Fibonacci sayılarını izler. Algoritma 12 bölme yapar, en büyük ortak bölen 1'dir ve $377 \cdot 89 - 233 \cdot 144 = 33553 - 33552 = 1$.
:::

::: solution exr:div-division-practice
1. $47 = 7 \cdot 6 + 5$; $-47 = (-8) \cdot 6 + 1$; $0 = 0 \cdot 6 + 0$; $6 = 0 \cdot 47 + 6$.
2. @thm:division-algorithm teoremini $a$ ve $\lvert b \rvert = -b > 0$ için uygulayın: $a = q' (-b) + r$ ve $0 \leq r < \lvert b \rvert$ olacak biçimde $q'$ ve $r$ vardır ve bunlar tektir. $q = -q'$ alın. O zaman $a = qb + r$ olur. Ayrıca $0 \leq r_1 < \lvert b \rvert$ için $a = q_1 b + r_1$ ise $a = (-q_1)(-b) + r_1$ olur ve teoremdeki teklik $-q_1 = q'$ ile $r_1 = r$ verir. $a = 47$ ve $b = -6$ için: $47 = (-7)(-6) + 5$, yani $q = -7$ ve $r = 5$.
:::

::: solution exr:div-true-false
1. Doğru. $b = ak$ ise $bc = a(kc)$ olur.
2. Yanlış: $2 \mid 1 + 1$ ama $2 \nmid 1$.
3. Doğru. $b = ak$ ve $d = cl$ ise $bd = (ac)(kl)$ olur.
4. Yanlış: $4 \mid 12$ ve $6 \mid 12$ ama $24 \nmid 12$. $\gcd(a, b) = 1$ hipotezini isteyen @cor:div-coprime-product sonucuyla karşılaştırın.
5. Yanlış: $a = 5$ ve $b = 0$ için $25 \mid 0$ olur, $a = 2$, $b = -2$ için $4 \mid 4$ olur. Pozitif $a$ ve $b$ için doğrudur; bunu @prop:divides-rules (madde 4) ve @prop:int-order-rules verir.
:::

::: solution exr:div-bases-convert
1. $100 = (1100100)_2 = (400)_5 = (64)_{16}$.
2. $(2101)_3 = 64$, $(777)_8 = 511$, $(BEEF)_{16} = 11 \cdot 4096 + 14 \cdot 256 + 14 \cdot 16 + 15 = 48879$.
3. $(1011)_2 + (111)_2 = (10010)_2$. 10 tabanında: $11 + 7 = 18 = 16 + 2$.
:::

::: solution exr:int-order-proofs
*Madde 1.* $c - a = (c - b) + (b - a)$ iki pozitif tam sayının toplamıdır, bu yüzden kural 6 gereğince pozitiftir.

*Madde 2.* $(b + c) - (a + c) = b - a$ ve bu sayı pozitiftir.

*Madde 4.* $b - a$ pozitiftir ve kural 7 gereğince $-c$ de pozitiftir. Kural 6 gereğince çarpımları $(b - a)(-c) = ac - bc$ pozitiftir, yani $bc < ac$.
:::

::: solution exr:div-gcd-scaling
1. $d = \gcd(a, b)$ ve $e = \gcd(ka, kb)$ olsun. $kd$ sayısı $ka$ ve $kb$ sayılarını böler, bu yüzden $kd \leq e$. @thm:bezout gereğince $d = ax + by$, yani $kd = (ka)x + (kb)y$. $e$ sayısı $ka$ ve $kb$ sayılarını böldüğü için $kd$ sayısını da böler, dolayısıyla @prop:divides-rules (madde 4) gereğince $e \leq kd$. Demek ki $e = kd$.
2. $a = d a'$ ve $b = d b'$ yazın. 1. madde, $k = d$ için $d = \gcd(a, b) = d \gcd(a', b')$ verir, yani $\gcd(a', b') = 1$.
3. $4200 = 600 \cdot 7$ ve $3600 = 600 \cdot 6$, bu yüzden en büyük ortak bölen $600 \gcd(7, 6) = 600$'dür.
:::

::: solution exr:div-fibonacci-coprime
1. $n = 1$ için: $\gcd(F_2, F_1) = \gcd(1, 1) = 1$. Adım: $F_{n+2} = 1 \cdot F_{n+1} + F_n$, bu yüzden @lem:gcd-step lemmasına ve tümevarım hipotezine göre $\gcd(F_{n+2}, F_{n+1}) = \gcd(F_{n+1}, F_n) = 1$.
2. $n = 1$ için ikili $(2, 1)$'dir ve $2 = 2 \cdot 1 + 0$ tek bir bölmedir. $n \geq 2$ olsun. O zaman $0 < F_n < F_{n+1}$, bu yüzden ilk bölme $F_{n+2} = 1 \cdot F_{n+1} + F_n$'dir ve geriye $(F_{n+1}, F_n)$ ikilisi kalır. $n - 1$ için tümevarım hipotezine göre bu ikili $n - 1$ bölme daha ister. Toplam $n$ olur.
:::

::: solution exr:div-remainders
1. $n = 2k + 1$ yazın. O zaman $n^2 = 4k(k + 1) + 1$. $k$ ve $k + 1$ sayılarından biri çifttir, bu yüzden $8 \mid 4k(k + 1)$.
2. $n^3 - n = (n - 1)n(n + 1)$. İki ardışık tam sayıdan biri çifttir, bu yüzden 2 çarpımı böler. Bölme algoritmasına göre $r \in \{0, 1, 2\}$ için $n = 3q + r$ olur ve o zaman 3, $n$, $n - 1$ ya da $n + 1$ sayısını böler. Yani 3 çarpımı böler. $\gcd(2, 3) = 1$ olduğundan @cor:div-coprime-product sonucu $6 \mid n^3 - n$ verir.
3. $n = 8q + r$ ile $n^2$ sayısının kalanı $r^2$ sayısının kalanıyla aynıdır ve $r = 0, \dots, 7$ için $r^2$ sayısı 0, 1, 4, 1, 0, 1, 4, 1 kalanlarını verir. $\{0, 1, 4\}$ kümesinden alınan üç sayının toplamı 0, 1, 2, 3, 4, 5, 6, 8, 9 ya da 12'dir. 8'e bölündüğünde bunlar 0, 1, 2, 3, 4, 5, 6, 0, 1 ve 4 kalanlarını verir. 7 kalanı hiç görünmez.
:::

::: solution exr:div-gcd-sum
$d \mid a$ ve $d \mid b$ ise $d \mid b + ka$ olur. $d \mid a$ ve $d \mid b + ka$ ise $d \mid (b + ka) - ka = b$ olur. Yani iki ikilinin ortak bölenleri aynıdır, en büyük ortak bölenleri de aynıdır. O zaman $\gcd(n, 2n + 1) = \gcd(n, 1) = 1$ ve $\gcd(2n + 1, 3n + 1) = \gcd(2n + 1, n) = \gcd(1, n) = 1$.
:::

::: solution exr:div-lean-division
```lean
theorem div_alg (a b : ℤ) (hb : 0 < b) :
    ∃ q r : ℤ, a = q * b + r ∧ 0 ≤ r ∧ r < b := by
  refine ⟨a / b, a % b, ?_, ?_, ?_⟩
  · have h := Int.mul_ediv_add_emod a b
    linear_combination -h
  · exact Int.emod_nonneg a hb.ne'
  · exact Int.emod_lt_of_pos a hb
```

İlk hedef $a = (a / b) b + a \bmod b$ eşitliğidir. Bu, `h` eşitliğinden yalnızca bir çarpımın sırası ve tarafları bakımından ayrılır. `linear_combination -h` iki denklemin farkının halka aritmetiğiyle 0 olduğunu kontrol eder. İkinci hedef $b \neq 0$ ister ve bunu `hb.ne'` verir.
:::

::: solution exr:div-steps-compute
1. En büyük bölme sayısı $a = 2, 3, 5, 8, 13, 21, 34, 55, 89$ değerlerinde birer artar ve @fig:gcd-steps-cost içindeki resimde olduğu gibi $a \leq 100$ için 9'a ulaşır.
2. $N = 100$ için yaklaşık 3.5, $N = 1000$ için 5.4 ve $N = 10000$ için 7.3. Ortalama, $N$ her 10 katına çıktığında yaklaşık 1.9 artar, yani bir sabit çarpı $\log N$ gibi büyür.
3. İyi bir $b$, $a / \varphi$ değerinin yakınındadır; burada $\varphi = (1 + \sqrt{5})/2$. Çünkü o zaman bölümler birçok tur boyunca 1 olur. $b = 618033988749894848$ civarındaki bir arama, 67 bölmeyle $b = 618033988749894611$ değerini bulur. @prop:div-euclid-halving önermesi bölme sayısını yaklaşık $2 \log_2 10^{18} \approx 120$ ile, Lamé teoremi (@exr:div-lame) ise $5 \cdot 18 = 90$ ile sınırlar. İkisi de $10^{18}$'in altında olan $(F_{87}, F_{86})$ Fibonacci ikilisi 85 bölme ister.
:::

::: hint exr:div-lame
1. $n = 1$ için: $b \geq 1 = F_2$ ve $a > b$, bu yüzden $a \geq 2 = F_3$. Adım için, ilk bölme $a = qb + r$ geriye $(b, r)$ ikilisini bırakır ve bu ikili $n - 1$ bölme ister. Yani $b \geq F_{n+1}$ ve $r \geq F_n$ olur, $q \geq 1$ olduğundan $a \geq b + r$.
2. $b$ sayısı $k$ basamaklıysa $F_{n+1} \leq b < 10^k$. $F_7 = 13 > 10$ ile başlayarak $F_{m+5} > 10 F_m$ eşitsizliğini tekrar tekrar uygulayıp $F_{5k+2} > 10^k$ olduğunu gösterin. Böylece $n + 1 < 5k + 2$.
:::

::: hint exr:div-all-solutions
1. $(x, y)$ bir çözümse $a(x - x_0) = -b(y - y_0)$ olur. $d$ ile bölün ve $\gcd(a/d, b/d) = 1$ ile @lem:div-coprime-divides lemmasını kullanarak $(b/d) \mid x - x_0$ elde edin.
2. $3x + 5y = 1$ için: $x = 2 + 5t$, $y = -1 - 3t$. İkincisi için $252 \cdot 4 - 198 \cdot 5 = 18$ eşitliğini 2 ile çarpın.
3. Bir çözüm $x = 8$, $y = 4$'tür. Genel çözüm $x = 8 + 11t$, $y = 4 - 7t$'dir ve $x, y \geq 0$ koşulunu yalnızca $t = 0$ sağlar.
:::

::: hint exr:div-gcd-of-powers
1. $2^m - 1 = 2^r (2^{qn} - 1) + (2^r - 1)$ ve $2^n - 1$ sayısı, @prop:finite-geometric-sum önermesindeki geometrik toplama göre $2^{qn} - 1 = (2^n)^q - 1$ sayısını böler.
2. 1\. madde ile, $a = qb + r$ olan her $q$ ve $r$ için geçerli olan @lem:gcd-step gereğince $\gcd(2^m - 1, 2^n - 1) = \gcd(2^n - 1, 2^r - 1)$ olur. Bunlar, $(m, n)$ üzerindeki Öklid algoritmasının adımlarının aynısıdır. $n$ üzerinde güçlü tümevarım kullanın.
3. $2^{12} - 1 = 4095$.
:::

::: hint exr:div-balanced-ternary
Her $n$ tam sayısı, $d \in \{-1, 0, 1\}$ olmak üzere tek bir biçimde $n = 3q + d$ olarak yazılır. Varlığı $\lvert n \rvert$ üzerinde güçlü tümevarımla gösterin; $\lvert n \rvert \geq 2$ iken $\lvert q \rvert < \lvert n \rvert$ olur. $10 = 9 + 1$ sayısının basamakları $1, 0, 1$'dir, $-10$ sayısının basamakları $-1, 0, -1$'dir. Bir terazide 1 basamağı öbür kefedeki bir ağırlıktır, $-1$ basamağı ise nesnenin bulunduğu kefedeki bir ağırlıktır. 1, 3, 9 ve 27 gramlık ağırlıklarla 1 ile 40 arasındaki her tam sayı gramı tartabilirsiniz.
:::

::: hint exr:div-lean-gcd
```lean
theorem euclidGcd_eq_gcd (a b : ℕ) : euclidGcd a b = Nat.gcd a b := by
  induction a, b using euclidGcd.induct with
  | case1 a => simp [euclidGcd]
  | case2 a b hb ih =>
    rw [euclidGcd]
    simp only [hb, ↓reduceDIte]
    rw [ih, Nat.gcd_comm a b, Nat.gcd_rec b a, Nat.gcd_comm]
```

`decreasing_by` satırı algoritmanın durduğunu ispatlar: ikinci sayı her çağrıda küçülür. Bu, @thm:euclid-algorithm teoreminin ilk yarısıdır.
:::

::: hint exr:div-frobenius
1. $x, y \geq 0$ için $ab - a - b = ax + by$ olduğunu varsayın. O zaman $ab = a(x + 1) + b(y + 1)$ olur. Yani $a \mid b(y + 1)$ ve @lem:div-coprime-divides lemması $a \mid y + 1$ verir, dolayısıyla $y + 1 \geq a$. Aynı biçimde $x + 1 \geq b$. O zaman $ab \geq ab + ab$ olur ve bu yanlıştır.
2. $0 \leq x \leq b - 1$ olan çözümü seçin. O zaman $by = n - ax > (ab - a - b) - a(b - 1) = -b$, yani $y > -1$.
3. $0 \leq n \leq ab - a - b$ için $n$ ve $ab - a - b - n$ sayılarından tek birinin ödenebilir olduğunu gösterin. @ex:ind-stamps örneğiyle, $a = 4$ ve $b = 5$ için ödenemeyen sayılar 1, 2, 3, 6, 7 ve 11'dir: altı tane, ve $3 \cdot 4 / 2 = 6$.
:::
