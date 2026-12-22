---
title: Çözümler
source: content/F1-proofs/09-primes-congruences/solutions.md
source_hash: "62a95a01"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pc-primes
1. $51 = 3 \cdot 17$ ve $57 = 3 \cdot 19$ bileşiktir. 53 ve 59 asaldır: 2, 3, 5 ve 7'nin hiçbiri onları bölmez ve $7^2 = 49 \leq 59 < 64 = 8^2$ olduğu için bu asallar yeterlidir (@prop:pc-trial-division).
2. $14^2 = 196 \leq 199 < 225 = 15^2$ olduğundan 14'e kadar olan asalları denemelisiniz: 2, 3, 5, 7, 11 ve 13. Hiçbiri 199'u bölmez, bu yüzden 199 asaldır.
3. $a = 4$ ve $b = 5$. Öklid lemması bir asal bölen hakkındadır ve 10 asal değildir.
4. @thm:euclid-lemma sonucunu $a \cdot a$ çarpımına uygulayın: $p \mid a$ veya $p \mid a$.
:::

::: answer chk:pc-infinite
1. $N = 2 \cdot 7 + 1 = 15 = 3 \cdot 5$. İspat yeni asallar olarak 3 ve 5'i verir.
2. $N \geq 2$ olan bir sayının bir asal böleni vardır. 1 sayısının yoktur.
3. $n = 7$ ile: $7! + 2 = 5042$ sayısından $7! + 7 = 5047$ sayısına kadar olan sayılar.
:::

::: answer chk:pc-fta
1. $1001 = 7 \cdot 11 \cdot 13$, $720 = 2^4 \cdot 3^2 \cdot 5$ ve $2024 = 2^3 \cdot 11 \cdot 23$.
2. $(4 + 1)(2 + 1)(1 + 1) = 30$.
3. En büyük ortak bölen $2 \cdot 3^2 = 18$, en küçük ortak kat $2^3 \cdot 3^4 \cdot 5 \cdot 7 = 22\,680$'dir.
4. $k = 1$, $n$'nin asal olduğu anlamına gelir; $l = 1$ de öyle. Bir asal, iki veya daha çok asalın çarpımı olamaz, çünkü böyle bir çarpımın 1'den büyük ve kendisinden küçük bir böleni vardır.
:::

::: answer chk:pc-congruences
1. Üçü de doğrudur: $39 - 4 = 35 = 5 \cdot 7$, $-3 - 11 = -14 = -2 \cdot 7$ ve $100 - 1 = 99 = 9 \cdot 11$.
2. $2^3 = 8 \equiv 1 \pmod{7}$, bu yüzden $2^{20} = (2^3)^6 \cdot 2^2 \equiv 4$. Kalan 4'tür.
3. $3^4 = 81 \equiv 1 \pmod{10}$ ve $2026 = 4 \cdot 506 + 2$, bu yüzden $3^{2026} \equiv 3^2 = 9$. Son basamak 9'dur.
4. $n = 2k$ ise $n^2 = 4k^2 \equiv 0$. $n = 2k + 1$ ise $n^2 = 4(k^2 + k) + 1 \equiv 1 \pmod{4}$.
:::

::: answer chk:pc-fermat
1. $4 \cdot 7 = 28 = 3 \cdot 9 + 1$, bu yüzden ters 7'dir.
2. 12 ile aralarında asal olan sınıflar: 1, 5, 7 ve 11. Her biri kendi tersidir: $5^2 = 25$, $7^2 = 49$ ve $11^2 = 121$ sayılarının hepsi $\equiv 1 \pmod{12}$.
3. Fermat'nın küçük teoremine göre $5^{12} \equiv 1 \pmod{13}$ ve $100 = 8 \cdot 12 + 4$. Bu yüzden $5^{100} \equiv 5^4 = 625 = 48 \cdot 13 + 1 \equiv 1$.
4. $\varphi(15) = 8$; 1, 2, 4, 7, 8, 11, 13 ve 14 sayılır.
:::

::: answer chk:pc-crt
1. $\equiv 2 \pmod{5}$ olan sayılar 2, 7, 12, 17 ve böyle devam eder. $\equiv 1 \pmod{4}$ olan ilk sayı 17'dir. Bu yüzden $x \equiv 17 \pmod{20}$.
2. 2, 3, 4 ve 6 modülündeki koşullar $x \equiv 1 \pmod{12}$ koşulundan çıkar, bu yüzden sistem $x \equiv 1 \pmod{60}$ ve $x \equiv 0 \pmod{7}$ olur. $61, 121, 181, 241, 301$ sayılarını deneyin: bunlardan 7'nin katı olan ilk sayı $301 = 43 \cdot 7$'dir.
3. 1'den 100'e kadar olan sayılardan 50'si çifttir, 20'si 5'in katıdır ve 10'u her ikisidir. Bu yüzden $50 + 20 - 10 = 60$ sayı 100 ile ortak çarpan paylaşır ve $100 - 60 = 40$ sayı 100 ile aralarında asaldır.
:::

::: answer chk:pc-rsa
1. $n = 55$ ve $\varphi(n) = 4 \cdot 10 = 40$. $3 \cdot 27 = 81 = 2 \cdot 40 + 1$ olduğundan $d = 27$. Şifreleme $2^3 = 8$ verir, şifre çözme $8^{27} \bmod 55 = 2$ verir.
2. Bob'un $e$'nin $\varphi(n)$ modülündeki bir tersi olan $d$'ye ihtiyacı vardır ve @prop:inverse-mod-n gereğince bu ters yalnızca $\gcd(e, \varphi(n)) = 1$ iken vardır.
3. Fermat'nın küçük teoremi $p \nmid m$ ister, bu yüzden $p \mid m$ durumu için ayrı bir akıl yürütme gerekir. Örnek: $m = 61$.
:::

## Alıştırmalar

::: solution exr:pc-compute-mod
1. $1234 \equiv 1 + 2 + 3 + 4 = 10 \equiv 1 \pmod{9}$, bu yüzden $-1234 \equiv -1 \equiv 8$. Ayrıca $1234 = 112 \cdot 11 + 2$, bu yüzden $1234 \equiv 2$ ve $-1234 \equiv 9 \pmod{11}$.
2. $5 \cdot 8 = 40 = 3 \cdot 13 + 1$, bu yüzden 8, 5'in tersidir. 8 ile çarpın: $x \equiv 24 \equiv 11$. Tek çözüm $x = 11$'dir ve $5 \cdot 11 = 55 = 4 \cdot 13 + 3$.
3. $9 \mid 6x - 4$ ise $3 \mid 6x - 4$ olur ve böylece $3 \mid 6x - (6x - 4) = 4$. Bu yanlıştır.
4. $50 = 3 \cdot 16 + 2$, bu yüzden $2^{50} \equiv 2^2 = 4$. Kare alarak: $2^2 \equiv 4$, $2^4 \equiv 2$, $2^8 \equiv 4$, $2^{16} \equiv 2$, $2^{32} \equiv 4$ ve $50 = 32 + 16 + 2$ olduğundan $2^{50} \equiv 4 \cdot 2 \cdot 4 = 32 \equiv 4$.
:::

::: solution exr:pc-last-digits
1. $7^4 \equiv 1 \pmod{10}$ ve $2026 \equiv 2 \pmod{4}$, bu yüzden $7^{2026} \equiv 7^2 \equiv 9$. $2^1, 2^2, 2^3, 2^4, \dots$ kuvvetleri $2, 4, 8, 6$ ile biter ve sonra tekrarlanır. Bu yüzden $2^{2026}$ 4 ile biter.
2. $3^{10} = 59\,049 \equiv 49 \pmod{100}$, bu yüzden $3^{20} \equiv 49^2 = 2401 \equiv 1$. O zaman $3^{100} = (3^{20})^5 \equiv 1 \pmod{100}$.
3. 5 modülünde $2^{2026} \equiv 4$, bu yüzden $2^{2026} + 1 \equiv 0$: evet. 3 modülünde $2 \equiv -1$, bu yüzden $2^{2026} + 1 \equiv 1 + 1 = 2$: hayır.
:::

::: solution exr:pc-factor
1. $2310 = 2 \cdot 3 \cdot 5 \cdot 7 \cdot 11$, $4096 = 2^{12}$ ve $9999 = 3^2 \cdot 11 \cdot 101$.
2. $2^5 = 32$, $13$ ve $3 \cdot 2 \cdot 2 = 12$ bölen.
3. En büyük ortak bölen $3 \cdot 11 = 33$, en küçük ortak kat $2 \cdot 3^2 \cdot 5 \cdot 7 \cdot 11 \cdot 101 = 699\,930$'dur. Öklid: $9999 = 4 \cdot 2310 + 759$, $2310 = 3 \cdot 759 + 33$ ve $759 = 23 \cdot 33$.
:::

::: solution exr:pc-sieve-hand
$13^2 = 169 > 150$ olduğundan 150'ye kadar olan bir bileşik sayının en çok 11 olan bir asal çarpanı vardır (@prop:pc-trial-division). Bu yüzden 2, 3, 5, 7 ve 11'in katlarının üstünü çizin. Asallar 101, 103, 107, 109, 113, 127, 131, 137, 139 ve 149'dur. Aralıktaki 11'in katları 110, 121, 132 ve 143'tür. Bunlardan 110 ve 132 çifttir, bu yüzden üstü ilk kez 11 ile çizilenler yalnızca $121 = 11^2$ ve $143 = 11 \cdot 13$'tür.
:::

::: solution exr:pc-n5-n
1. 2 modülünde $n \equiv 0$ veya 1'dir ve ikisi de $n^5 = n$ koşulunu sağlar. 3 modülünde, Fermat teoreminin $a^p \equiv a$ biçimine göre $n^3 \equiv n$, bu yüzden $n^5 = n^3 n^2 \equiv n^3 \equiv n$. 5 modülünde bu Fermat teoremidir.
2. Böylece 2, 3 ve 5, $n^5 - n$ sayısını böler. İkişer ikişer aralarında asaldırlar, bu yüzden @cor:div-coprime-product iki kez kullanılırsa $30 \mid n^5 - n$.
3. 7 modülünde bu Fermat teoremidir. 3 modülünde $n^7 = (n^3)^2 n \equiv n^2 \cdot n = n^3 \equiv n$. 2 modülünde 1. maddedeki gibi $n^7 \equiv n$. $42 = 2 \cdot 3 \cdot 7$ olduğundan $42 \mid n^7 - n$.
:::

::: solution exr:pc-4k3
1. $(4a + 1)(4b + 1) = 4(4ab + a + b) + 1$. Tümevarımla bu, istenen sayıda çarpana genişler.
2. $p_1, \dots, p_r$, $4k + 3$ biçiminde asallar olsun ve $N = 4 p_1 \cdots p_r - 1$ olsun. O zaman $N \equiv 3 \pmod{4}$ ve $N$ tek sayıdır, bu yüzden $N$'nin her asal çarpanı $4k + 1$ veya $4k + 3$ biçimindedir. 1. maddeye göre hepsi $4k + 1$ biçiminde olamaz. Demek ki $q \equiv 3 \pmod{4}$ olan bir $q$ asalı $N$'yi böler. $q = p_i$ ise $q$, $4 p_1 \cdots p_r - N = 1$ sayısını böler ve bu olanaksızdır. Bu yüzden $q$, $4k + 3$ biçiminde yeni bir asaldır. Yalnızca 3'ten oluşan listeyle başlayın.
3. $4k + 1$ biçimindeki bir sayının $4k + 1$ biçiminde bir asal çarpanı olmak zorunda değildir: örneğin $21 = 3 \cdot 7$. Bu yüzden bu yöntem o biçimde yeni bir asal bulamaz.
:::

::: solution exr:pc-div-tests
1. $10 \equiv 1 \pmod{3}$, bu yüzden $10^i \equiv 1$ ve $n = \sum d_i 10^i \equiv \sum d_i$. Böylece ancak ve ancak 3 basamaklar toplamını bölüyorsa $3 \mid n$ olur.
2. $10 \equiv -1 \pmod{11}$, bu yüzden $10^i \equiv (-1)^i$ ve $n \equiv \sum (-1)^i d_i$. Böylece ancak ve ancak 11, basamakların son basamaktan başlayarak alınan dönüşümlü toplamını bölüyorsa $11 \mid n$ olur.
3. Basamaklar toplamı 28'dir ve bu hem 3 hem 9 modülünde $\equiv 1$'dir, bu yüzden 918 082 ikisine de bölünmez. Dönüşümlü toplam $2 - 8 + 0 - 8 + 1 - 9 = -22$'dir, bu yüzden 11 onu böler. Gerçekten $918\,082 = 11 \cdot 83\,462$.
:::

::: solution exr:pc-lean-euclid
```lean
theorem exists_prime_gt (n : ℕ) : ∃ p, n < p ∧ p.Prime := by
  have hp : (n.factorial + 1).minFac.Prime :=
    Nat.minFac_prime (by have := Nat.factorial_pos n; omega)
  refine ⟨(n.factorial + 1).minFac, ?_, hp⟩
  by_contra h
  push_neg at h
  have h1 : (n.factorial + 1).minFac ∣ n.factorial := (hp.dvd_factorial).mpr h
  have h2 := Nat.minFac_dvd (n.factorial + 1)
  have h3 := (Nat.dvd_add_right h1).mp h2
  exact hp.one_lt.ne' (Nat.dvd_one.mp h3)
```

Sözle: $p$, $n! + 1$ sayısının en küçük asal çarpanı olsun. $n! + 1 \neq 1$ olduğundan bu asaldır. $p \leq n$ olduğunu varsayalım. O zaman $p \mid n!$ (`h1`). Ayrıca $p \mid n! + 1$ (`h2`), bu yüzden $p \mid 1$ (`h3`). O zaman $p = 1$ olur, ama bir asal 1'den büyüktür.
:::

::: solution exr:pc-rsa-compute
1. $n = 11\,413$, $\varphi(n) = 100 \cdot 112 = 11\,200$ ve $3 \cdot 7467 = 22\,401 = 2 \cdot 11\,200 + 1$ olduğundan $d = 7467$.
2. Bütün $m < 11\,413$ üzerindeki döngü hiçbir başarısızlık bulmaz, tıpkı @prop:pc-rsa-correct sonucunun vaat ettiği gibi.
3. Böyle 9 mesaj vardır: 0, 1, 1920, 4746, 4747, 6666, 6667, 9493 ve 11 412. Her zaman $0^e = 0$ ve $1^e = 1$. $e$ tek sayı olduğundan $(n - 1)^e \equiv (-1)^e = -1 \equiv n - 1$.
4. $\gcd(5, 11\,200) = 5$, bu yüzden 5'in 11 200 modülünde tersi yoktur ve `NewKey` bir hata döndürür. $e = 5$ ile şifreleme ayrıca farklı mesajları aynı $c$ değerine gönderir, bu yüzden hiçbir $d$ onu geri alamaz.
:::

::: solution exr:pc-sqrt-irrational
1. $\sqrt{p} = a/b$ ise $a^2 = p b^2$. $a^2$ içinde $p$'nin üssü çifttir, $p b^2$ içinde ise tektir. Bu, @thm:fundamental-theorem-arithmetic sonucuyla çelişir.
2. $n$ tam kare değilse $n$ içindeki üssü tek sayı olan bir $p$ asalı vardır. $a^2 = n b^2$ eşitliğinde $p$'nin üssü solda çift, sağda tektir.
3. $a^3 = 2 b^3$ eşitliğinde 2'nin üssü solda 3'ün bir katıdır, sağda ise 3'ün bir katından 1 fazladır.
:::

::: hint exr:pc-wilson
İkinci madde için $p \mid a^2 - 1 = (a - 1)(a + 1)$ ve Öklid lemması uygulanır. 3. madde için $2, \dots, p - 2$ sayıları, $a \neq a^{-1}$ olan $\{a, a^{-1}\}$ çiftlerine ayrılır ve her çiftin çarpımı $\equiv 1$'dir. Geriye kalan $1 \cdot (p - 1) \equiv -1$'dir. 4. madde için $n = ab$ ve $1 < a < n$ ise $a \mid (n - 1)!$ olur, bu yüzden $a \nmid (n-1)! + 1$.
:::

::: hint exr:pc-divisor-count
@prop:pc-divisors sonucunu kullanın: bir bölen, her $b_i$ üssünün $0, \dots, a_i$ arasından seçilmesidir. 2. madde için $(a_1 + 1) \cdots (a_r + 1)$ çarpımı ancak ve ancak her $a_i$ çift sayıysa tek sayıdır. $d \leftrightarrow n/d$ eşleştirmesinin sabit noktası yalnızca $d^2 = n$ iken vardır. 3. madde için çarpımı açın: her terim bir bölendir. $\sigma(28) = 56$ ve $\tau(n) = 12$ olan en küçük $n$ sayısı 60'tır.
:::

::: hint exr:pc-necklace-proof
İkinci madde için $k$ kadar döndürüp sonra yine $k$ kadar döndürmek, $2k$ kadar döndürmektir. $kx \equiv 1 \pmod{p}$ ise $kx$ kadar döndürmek 1 kadar döndürmektir. 4. madde için renkleri $A, B, A, B$ olan dizgiyi deneyin.
:::

::: hint exr:pc-lean-congr
`congr_iff_modEq`, `Int.modEq_iff_dvd.symm` ile aynıdır. `Congr.add` için `k + l` tanığını ve `linear_combination hk + hl` ifadesini kullanın. `Congr.mul` için $bd - ac = c(b - a) + b(d - c)$ yazın. Bu, `c * k + b * l` tanığını ve `linear_combination c * hk + b * hl` ifadesini önerir.
:::

::: hint exr:pc-phi-formula
Birinci madde için @prop:pc-phi-multiplicative sonucunu ve $\varphi(p^k) = p^k (1 - 1/p)$ eşitliğini kullanın. 2. madde için $n$'yi bölen her $p$ asalı $\varphi(n)$'ye bir $p - 1$ çarpanı katar, bu yüzden $p \in \{2, 3, 5\}$. Cevaplar 5, 8, 10 ve 12'dir. 3. madde için $p$ tek iken $p - 1$ çarpanı çifttir ve $\varphi(2^k) = 2^{k-1}$. 4. madde için paydası $d$ olan en sade biçimdeki kesirler, $\gcd(a, d) = 1$ olan $a/d$ kesirleridir.
:::

::: hint exr:pc-zagier
İkinci madde için $x = y - z$ ve $x = 2y$ durumları olamaz: bunlar $p = (y + z)^2$ veya $p = 4y(y + z)$ verir. 3. madde için sabit nokta, $x = y$ olan orta durumdadır, bu yüzden $p = x(x + 4z)$ ve $x = 1$. 5. madde için $g$ da $S$ üzerinde bir involüsyondur ve tek sayıda elemanı olan bir kümedeki involüsyonun bir sabit noktası vardır. O zaman $p = x^2 + (2y)^2$. $p = 13$ için $9 + 4$, $p = 29$ için $25 + 4$ bulursunuz.
:::
