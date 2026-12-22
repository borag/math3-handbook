---
title: Alıştırmalar
source: content/F1-proofs/09-primes-congruences/exercises.md
source_hash: "8240a9fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pc-compute-mod {level=1}
1. 1234 ve $-1234$ sayılarının 9 modülünde ve 11 modülünde kalanlarını bulun.
2. $0 \leq x < 13$ olan ve $5x \equiv 3 \pmod{13}$ denkliğini sağlayan bütün $x$ değerlerini bulun. 5'in 13 modülünde tersini kullanın.
3. $6x \equiv 4 \pmod{9}$ denkliğinin çözümü olmadığını ispatlayın.
4. $2^{50} \bmod 7$ değerini iki yolla bulun: $2^3 \equiv 1$ ile ve @alg:modpow ile.
:::

::: exercise exr:pc-last-digits {level=1}
1. $7^{2026}$ ve $2^{2026}$ sayılarının son basamağını bulun.
2. $3^{100}$ sayısının son iki basamağının 01 olduğunu ispatlayın. 100 modülünde çalışın ve $3^{10} = 59\,049$ eşitliğinden başlayın.
3. $2^{2026} + 1$ sayısı 5'e bölünür mü? 3'e bölünür mü?
:::

::: exercise exr:pc-factor {level=1}
1. 2310, 4096 ve 9999 sayılarının asal çarpanlara ayrılışlarını bulun.
2. Her birinin pozitif bölenlerini saymak için @prop:pc-divisors önermesini kullanın.
3. $\gcd(2310, 9999)$ ve $\operatorname{lcm}(2310, 9999)$ değerlerini çarpanlara ayrılışlardan bulun ve en büyük ortak böleni Öklid algoritmasıyla kontrol edin.
:::

::: exercise exr:pc-sieve-hand {level=1}
100'den 150'ye kadar olan sayılara elle Eratosthenes kalburunu uygulayın. Hangi asallarla üstünü çizmeniz gerekir ve bunlar neden yeterlidir? Bulduğunuz asalları listeleyin. Bu aralıktaki hangi sayıların üstü ilk kez 11 ile çizilir?
:::

::: exercise exr:pc-n5-n {level=2}
1. Her $n$ tam sayısı için 2, 3 ve 5 modülünde $n^5 \equiv n$ olduğunu ispatlayın.
2. Her $n$ tam sayısı için $30 \mid n^5 - n$ olduğu sonucuna varın.
3. Aynı yolla $42 \mid n^7 - n$ olduğunu ispatlayın.
:::

::: exercise exr:pc-4k3 {level=2}
1. $4k + 1$ biçimindeki sayıların çarpımının $4k + 1$ biçiminde olduğunu ispatlayın.
2. $4k + 3$ biçiminde sonsuz sayıda asal olduğunu ispatlayın. Böyle $p_1, \dots, p_r$ asalları verildiğinde $N = 4 p_1 \cdots p_r - 1$ sayısına bakın.
3. Aynı fikir neden $4k + 1$ biçimindeki asallar için işe yaramaz?
:::

::: exercise exr:pc-div-tests {level=2}
$n$ sayısının onluk tabandaki basamakları $d_k \dots d_1 d_0$ olsun.

1. $n \equiv d_k + \dots + d_1 + d_0 \pmod{3}$ olduğunu ispatlayın ve 3'e bölünebilme için bir test yazın.
2. $n \equiv d_0 - d_1 + d_2 - \dots + (-1)^k d_k \pmod{11}$ olduğunu ispatlayın ve 11'e bölünebilme için bir test yazın.
3. Testleri 918 082 sayısına uygulayın. Bu sayı 3'e, 9'a, 11'e bölünür mü?
:::

::: exercise exr:pc-lean-euclid {level=2 lean=true}
İşte @thm:infinitely-many-primes teoreminin Öklid ispatı Lean'de, iki boşlukla. Her $n$ için $p > n$ olan bir asal bulur: bu asal, $n! + 1$ sayısının en küçük asal çarpanı olan `(n.factorial + 1).minFac` sayısıdır.

```lean
theorem exists_prime_gt (n : ℕ) : ∃ p, n < p ∧ p.Prime := by
  have hp : (n.factorial + 1).minFac.Prime := by
    sorry
  refine ⟨(n.factorial + 1).minFac, ?_, hp⟩
  by_contra h
  push_neg at h
  -- now h : (n.factorial + 1).minFac ≤ n
  sorry
```

1. İlk boşluğu `Nat.minFac_prime : n ≠ 1 → n.minFac.Prime` ile doldurun. $n! + 1 \neq 1$ eşitsizliğine ihtiyacınız var. Bu, `Nat.factorial_pos n` ve `omega` ile elde edilir.
2. İkinci boşluğu doldurun. Mathlib'de `Nat.Prime.dvd_factorial : p.Prime → (p ∣ n ! ↔ p ≤ n)`, `Nat.minFac_dvd n : n.minFac ∣ n` ve `Nat.dvd_add_right : k ∣ m → (k ∣ m + n ↔ k ∣ n)` vardır. Asalın 1'i böldüğünü gösterin ve `hp.one_lt` ile bir çelişki elde edin.
3. Lean ispatının her adımını @sec:infinitely-many-primes içindeki ispatın bir cümlesi olarak yazın.
:::

::: exercise exr:pc-rsa-compute {level=2 compute=true}
@sec:rsa içindeki Go paketini $p = 101$, $q = 113$ ve $e = 3$ ile kullanın.

1. $n$, $\varphi(n)$ ve $d$ değerlerini bulun.
2. Her $0 \leq m < n$ mesajı için şifre çözmenin şifrelemeyi geri aldığını kontrol edin.
3. $m^e \bmod n = m$ olan, yani şifrelemenin gizlemediği mesajları sayın. 0, 1 ve $n - 1$ sayılarının neden her zaman bunların arasında olduğunu açıklayın.
4. Aynı asallarla $e = 5$ deneyin. Ne ters gider ve neden?
:::

::: exercise exr:pc-sqrt-irrational {level=2}
1. $p$ bir asal olsun. $a^2 = p b^2$ eşitliğinin iki yanındaki $p$ çarpanlarını sayarak $\sqrt{p}$ sayısının irrasyonel olduğunu ispatlayın.
2. Tam kare olmayan her $n$ doğal sayısı için $\sqrt{n}$ sayısının irrasyonel olduğunu ispatlayın.
3. $\sqrt[3]{2}$ sayısının irrasyonel olduğunu ispatlayın.
:::

::: exercise exr:pc-wilson {level=3}
$p$ bir asal olsun. Wilson teoremini ispatlayın: $(p - 1)! \equiv -1 \pmod{p}$.

1. $p = 2, 3, 5, 7$ için kontrol edin.
2. $a^2 \equiv 1 \pmod{p}$ denkliğinin yalnızca $a \equiv 1$ ve $a \equiv -1$ için geçerli olduğunu ispatlayın.
3. $2, 3, \dots, p - 2$ sayılarının her birini $p$ modülünde tersiyle eşleyin ve ispatı bitirin.
4. Karşıtını ispatlayın: $n \geq 2$ ve $(n - 1)! \equiv -1 \pmod{n}$ ise $n$ asaldır.
:::

::: exercise exr:pc-divisor-count {level=3}
$n = p_1^{a_1} \cdots p_r^{a_r}$ olsun. $\tau(n)$, $n$'nin pozitif bölenlerinin sayısı, $\sigma(n)$ ise bu bölenlerin toplamı olsun.

1. $\tau(n) = (a_1 + 1) \cdots (a_r + 1)$ olduğunu ispatlayın.
2. $\tau(n)$ sayısının ancak ve ancak $n$ tam kare ise tek sayı olduğunu ispatlayın. Her $d$ bölenini $n / d$ ile eşleyen ikinci bir ispat verin.
3. $\sigma(n) = \prod_i (1 + p_i + \dots + p_i^{a_i})$ olduğunu ispatlayın ve $\sigma(28)$ değerini hesaplayın.
4. $\tau(n) = 12$ olan en küçük $n$ sayısını bulun.
:::

::: exercise exr:pc-necklace-proof {level=3}
@sec:fermat-euler içindeki $a^p \equiv a \pmod{p}$ denkliğinin sayma ispatını ayrıntılı yazın. Bir dizgi, renklerin $(c_0, \dots, c_{p-1})$ listesidir ve $k$ kadar döndürülmüşü $(c_k, c_{k+1}, \dots, c_{k-1})$ listesidir. İndisler $p$ modülünde alınır.

1. “Bir dizgi, ötekinin döndürülmüşüdür” bağıntısının bir denklik bağıntısı olduğunu ispatlayın.
2. $0 < k < p$ olmak üzere $k$ kadar döndürme bir dizgiyi aynı bırakıyor olsun. $1$ kadar döndürmenin de onu aynı bıraktığını, dolayısıyla dizginin tek bir renk kullandığını ispatlayın. $k$'nin $p$ modülünde bir tersini kullanın.
3. İki veya daha çok renk içeren bir dizginin her sınıfında tam $p$ dizgi olduğu sonucuna varın ve ispatı bitirin.
4. İspat, $p$'nin asal olduğunu nerede kullanır? Yalnızca 2 farklı döndürülmüşü olan, 4 boncuklu bir dizgi bulun.
:::

::: exercise exr:pc-lean-congr {level=3 lean=true}
Kitap kendi denkliğini tanımlar ve sonra onu Mathlib'in `a ≡ b [ZMOD n]` diye yazılan `Int.ModEq` tanımına bağlar:

```lean
def Congr (n a b : ℤ) : Prop := n ∣ b - a

theorem congr_iff_modEq (n a b : ℤ) : Congr n a b ↔ a ≡ b [ZMOD n] := by
  sorry

theorem Congr.add {n a b c d : ℤ} (h1 : Congr n a b) (h2 : Congr n c d) :
    Congr n (a + c) (b + d) := by
  sorry

theorem Congr.mul {n a b c d : ℤ} (h1 : Congr n a b) (h2 : Congr n c d) :
    Congr n (a * c) (b * d) := by
  sorry
```

1. `congr_iff_modEq` teoremini `Int.modEq_iff_dvd : a ≡ b [ZMOD n] ↔ n ∣ b - a` ile ispatlayın.
2. `Congr.add` teoremini ispatlayın. Tanıkları `obtain ⟨k, hk⟩ := h1` ile ayırın ve hedefi `linear_combination` ile kapatın.
3. `Congr.mul` teoremini aynı yolla ispatlayın. Hangi tanığa ihtiyacınız var? @prop:pc-congruence-arithmetic önermesinin ispatıyla karşılaştırın.
:::

::: exercise exr:pc-phi-formula {level=3}
1. $\varphi(n) = n \prod_{p \mid n} (1 - 1/p)$ olduğunu ispatlayın. Burada çarpım, $n$'yi bölen asallar üzerinden alınır.
2. $\varphi(n) = 4$ olan bütün $n$ sayılarını bulun.
3. $n \geq 3$ olan her $n$ için $\varphi(n)$ sayısının çift olduğunu ispatlayın.
4. $\sum_{d \mid 12} \varphi(d) = 12$ eşitliğini kontrol edin. Burada $d$, 12'nin pozitif bölenleri üzerinden gider. Bunu, $1/12, 2/12, \dots, 12/12$ kesirlerini en sade biçimdeki paydalarına göre sıralayarak açıklayın.
:::

::: exercise exr:pc-zagier {level=4 source=zagier1990}
$p = 4k + 1$ bir asal olsun. Bu alıştırma, Zagier'in bir yöntemiyle, bazı $x$ ve $y$ doğal sayıları için $p = x^2 + y^2$ olduğunu ispatlar. Şu kümeyi alın:
$$ S = \{ (x, y, z) \in \mathbb{N}^3 : x, y, z \geq 1, \; x^2 + 4yz = p \} . $$

1. $S$ kümesinin sonlu olduğunu ispatlayın.
2. $S$ üzerinde $f$ fonksiyonunu şöyle tanımlayın:
$$ f(x, y, z) = \begin{cases} (x + 2z, \, z, \, y - x - z) & \text{eğer } x < y - z, \\ (2y - x, \, y, \, x - y + z) & \text{eğer } y - z < x < 2y, \\ (x - 2y, \, x - y + z, \, y) & \text{eğer } x > 2y. \end{cases} $$
Üç durumun $S$'yi kapsadığını, $f$'nin $S$'yi $S$'ye gönderdiğini ve her $s \in S$ için $f(f(s)) = s$ olduğunu ispatlayın.
3. $f$ fonksiyonunun tek bir sabit noktası olduğunu, bunun da $(1, 1, k)$ olduğunu ispatlayın.
4. Bir involüsyon, sabit bırakmadığı noktaları ikişer ikişer eşler. $S$ kümesinin tek sayıda elemanı olduğu sonucuna varın.
5. $g(x, y, z) = (x, z, y)$ involüsyonunu kullanarak $y = z$ olan bir nokta bulun ve ispatı bitirin.
6. $p = 13$ ve $p = 29$ için noktayı bulun.
:::

## Konuşalım

- Öklid, sonsuz sayıda asal olduğunu ispatladı ama bir sonrakinin nasıl bulunacağını ispatlamadı. Bir şeyin var olduğunu gösteren ispat, onu bulan ispattan daha mı az yararlıdır?
- $n$ modülünde tam sayıların kendi toplaması ve çarpması vardır. $\mathbb{Z}_7$ hangi yönlerden $\mathbb{Q}$'ya benzer, $\mathbb{Z}_{10}$ hangi yönlerden ona benzemez?
- RSA yalnızca çarpanlara ayırma zor olduğu sürece güvenlidir ve bunu kimse ispatlamadı. Bir inanca dayanan bir sisteme güvenmeli miyiz? Biri çarpanlara ayırmanın hızlı bir yolunu bulsa ne değişirdi?
- Sayı teorisi uzun süre matematiğin en saf, hiçbir işe yaramayan dalı olarak görüldü. Bugün Fermat teoremi her telefonda çalışıyor. Bu, hangi matematiği öğrenmeniz gerektiği konusunda size ne söylüyor?
