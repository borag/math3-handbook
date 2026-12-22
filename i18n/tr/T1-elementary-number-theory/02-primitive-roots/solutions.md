---
title: Çözümler
source: content/T1-elementary-number-theory/02-primitive-roots/solutions.md
source_hash: "37a5a92e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ord-order
1. $3^3 = 27 \equiv 1$, bu yüzden $\operatorname{ord}_{13}(3) = 3$. 2 için 12'nin bölenlerini test ederiz: $2^2 = 4$, $2^3 = 8$, $2^4 \equiv 3$ ve $2^6 = 64 \equiv 12$ sayıları 1 değildir, bu yüzden $\operatorname{ord}_{13}(2) = 12$.
2. Ancak ve ancak $3 \mid m$ ise. $100 = 3 \cdot 33 + 1$ olduğu için $2^{100} \equiv 2 \pmod 7$.
3. $a^8$'in mertebesi $12/\gcd(8, 12) = 3$, $a^5$'in mertebesi $12/\gcd(5, 12) = 12$'dir.
:::

::: answer chk:ord-counting
1. 20'nin bölenleri 1, 2, 4, 5, 10 ve 20'dir ve $1 + 1 + 2 + 4 + 4 + 8 = 20$.
2. $\varphi(5) = 4$ tersinir elemanın mertebesi 5, $\varphi(6) = 2$ tersinir elemanın mertebesi 6'dır. 7, 30'u bölmediği için hiçbirinin mertebesi 7 değildir.
3. 15 modülünde mertebesi 2 olan tersinir elemanlar 4, 11 ve 14'tür. Bunlar üç tanedir ve $\varphi(2) = 1$'den fazladır, çünkü 15 asal değildir.
:::

::: answer chk:ord-primitive-p
1. 3 ve 5. 3'ün kuvvetleri $3, 2, 6, 4, 5, 1$'dir ve $\gcd(5, 6) = 1$ olmak üzere $5 \equiv 3^5$.
2. $28 = 2^2 \cdot 7$, bu yüzden 14 ve 4 üslerini test ederiz. $2^4 = 16$ ve $2^7 = 128 \equiv 12$, dolayısıyla $2^{14} \equiv 144 \equiv -1$. İkisi de 1 değildir.
3. $k$ tek sayı olmak üzere $3^k$ kuvvetleri: 3, 10, 5, 11, 14, 7, 12 ve 6.
:::

::: answer chk:ord-which-n
1. $18 = 2 \cdot 9$, $25$, $50 = 2 \cdot 25$ ve $54 = 2 \cdot 27$ için vardır. $28 = 4 \cdot 7$ ve $100 = 4 \cdot 25$ için yoktur.
2. 9 modülünde $2^2 = 4$ ve $2^3 = 8$ sayıları 1 değildir, bu yüzden 2'nin mertebesi $6 = \varphi(9)$'dur. $2^{3-1} = 4 \not\equiv 1 \pmod 9$ olduğu için @prop:ord-lift-prime-power önermesinin 1. maddesi, 2'nin 27 modülünde de bir ilkel kök olduğunu gösterir.
3. $5^2 = 25 \equiv 9$ ve $7 \equiv -9$, bu yüzden $7 \equiv -5^2 \pmod{16}$.
:::

::: answer chk:ord-indices
1. $\operatorname{ind}_2(10) = 10$ ve $\operatorname{ind}_2(12) = 6$. Şimdi $120 \equiv 3 \pmod{13}$ ve $\operatorname{ind}_2(3) = 4 \equiv 10 + 6 \pmod{12}$.
2. Burada $\gcd(3, 12) = 3$, bu yüzden bir tersinir eleman ancak ve ancak indeksi 3'ün katıysa bir küptür. Yani 2 (indeksi 1) bir küp değildir, 5 (indeksi 9) ve 8 (indeksi 3) ise küptür: $7^3 \equiv 5$ ve $2^3 = 8$.
3. Anahtar $19^3 \bmod 23$'tür. $19^2 = 361 \equiv 16$ ve $16 \cdot 19 = 304 \equiv 5$, bu yüzden anahtar 5'tir.
:::

::: answer chk:ord-carmichael
1. $\lambda_C(100) = \operatorname{lcm}(\lambda_C(4), \lambda_C(25)) = \operatorname{lcm}(2, 20) = 20$ ve $\lambda_C(1001) = \operatorname{lcm}(6, 10, 12) = 60$.
2. 2'nin 15 modülündeki mertebesi 4'tür: $2^2 = 4$ ve $2^4 = 16 \equiv 1$.
3. $\lambda_C(65) = \operatorname{lcm}(\lambda_C(5), \lambda_C(13)) = \operatorname{lcm}(4, 12) = 12$.
:::

::: answer chk:ord-decimals
1. $\operatorname{ord}_{21}(10) = \operatorname{lcm}(\operatorname{ord}_3(10), \operatorname{ord}_7(10)) = \operatorname{lcm}(1, 6) = 6$ ve $1/21 = 0.047619\ldots$. $1000 = 37 \cdot 27 + 1$ olduğu için $\operatorname{ord}_{27}(10) = 3$ ve $1/27 = 0.037037\ldots$.
2. 4 bir karedir. Tek sayı olan bir $p$ asalı için $4^{(p-1)/2} = 2^{p-1} \equiv 1$, bu yüzden 4'ün mertebesi en çok $(p - 1)/2$'dir.
3. Periyot ancak ve ancak $p \mid 10^5 - 1$ ve $p \nmid 10 - 1$ ise 5'tir. Yani $p = 41$ ya da $p = 271$: $1/41 = 0.02439\ldots$ ve $1/271 = 0.00369\ldots$.
:::

## Alıştırmalar

::: solution exr:ord-by-hand
17 modülünde $2^4 = 16 \equiv -1$, bu yüzden $2^8 \equiv 1$ ve 2'nin mertebesi 8'dir. Sonra $3^4 = 81 \equiv 13$ ve $3^8 \equiv 169 \equiv -1$, bu yüzden 3'ün mertebesi 16'dır. Ayrıca $5^2 \equiv 8$, $5^4 \equiv 13$ ve $5^8 \equiv -1$, bu yüzden 5'in mertebesi 16'dır. 20 modülünde $3^2 = 9$ ve $3^4 = 81 \equiv 1$, bu yüzden 3'ün mertebesi 4'tür. Ayrıca $7^2 = 49 \equiv 9$, dolayısıyla $7^4 \equiv 1$ ve 7'nin mertebesi 4'tür.
:::

::: solution exr:ord-find-roots
13 modülünde: 2, 6, 7 ve 11. Bu, $\varphi(12) = 4$ köktür. 17 modülünde: 3, 5, 6, 7, 10, 11, 12 ve 14. Bu, $\varphi(16) = 8$ köktür. 25 modülünde: 2, 5 modülünde bir ilkel köktür ve $2^4 = 16 \not\equiv 1 \pmod{25}$, bu yüzden @prop:ord-lift-prime-power gereğince 2, 25 modülünde de bir ilkel köktür. 25 modülündeki bütün ilkel kökler $\gcd(k, 20) = 1$ olan $2^k$ sayılarıdır: 2, 3, 8, 12, 13, 17, 22 ve 23. Bu, $\varphi(20) = 8$ köktür.
:::

::: solution exr:ord-small-periods
Periyotlar 6, 6 ve 16'dır, çünkü $\operatorname{ord}_7(10) = 6$, $\operatorname{ord}_{13}(10) = 6$ ve $\operatorname{ord}_{17}(10) = 16$. $k/7$ kesirlerinin ondalık açılımları $0.142857\ldots$, $0.285714\ldots$, $0.428571\ldots$, $0.571428\ldots$, $0.714285\ldots$ ve $0.857142\ldots$'dir. $1/7$'yi $10^j$ ile çarpmak basamaklarını $j$ basamak sola kaydırır ve $10^j/7$'nin kesir kısmı $r = 10^j \bmod 7$ olmak üzere $r/7$'dir. 10, 7 modülünde bir ilkel kök olduğu için $r$, $1, \dots, 6$ değerlerini alır, bu yüzden her $k/7$, $1/7$'nin bloğunun bir kaymasıdır.
:::

::: solution exr:ord-index-solve
$x^2 \equiv 10$ için: $2y \equiv \operatorname{ind}_2(10) = 10 \pmod{12}$, bu yüzden $y \equiv 5 \pmod 6$, $y = 5$ ya da 11 ve $x \equiv 6$ ya da 7. Gerçekten $36 \equiv 49 \equiv 10$. $5^x \equiv 8$ için: $9x \equiv 3 \pmod{12}$, bu yüzden $3x \equiv 1 \pmod 4$ ve $x \equiv 3 \pmod 4$. 5'in mertebesi 4 olduğu için 12 modülünde $x = 3, 7, 11$.
:::

::: solution exr:ord-product-roots
$g$ bir ilkel kök olsun. İlkel kökler $1 \leq k < p - 1$ ve $\gcd(k, p - 1) = 1$ olan $g^k$ sayılarıdır, bu yüzden çarpımları, bu $k$ sayılarının toplamı $S$ olmak üzere $g^S$'dir. $k \mapsto p - 1 - k$ dönüşümü bunları eşleştirir, bu yüzden $S = \varphi(p - 1)(p - 1)/2$. $p > 3$ için $\varphi(p - 1)$ çifttir, bu yüzden $p - 1$, $S$'yi böler ve $g^S \equiv 1$. $p = 3$ için tek ilkel kök $2 \equiv -1$'dir.
:::

::: solution exr:ord-inverse-order
$(n - 1)^2 \equiv (-1)^2 = 1$ ve $n \geq 3$ için $-1 \not\equiv 1$, bu yüzden mertebe 2'dir. Ayrıca ancak ve ancak $a^k \equiv 1$ ise $(a^{-1})^k \equiv 1$ olur, bu yüzden $a$ ve $a^{-1}$ aynı mertebeye sahiptir. $a$'nın mertebesi olan $d$ tek sayı olsun. $m$ tek sayı olmak üzere $(-a)^m \equiv 1$ ise $a^m \equiv -1$, bu yüzden $a^{2m} \equiv 1$ ve $d \mid 2m$, dolayısıyla $d \mid m$ ve $a^m \equiv 1 \not\equiv -1$ olur, bu bir çelişkidir. Demek ki $m$ çifttir, $a^m \equiv 1$ ve $d \mid m$, bu yüzden $2d \mid m$. Ayrıca $(-a)^{2d} = a^{2d} \equiv 1$. Yani $-a$'nın mertebesi $2d$'dir.
:::

::: solution exr:ord-fifth-powers
Burada $\varphi(11) = 10$. $k = 5$ için $d = 5$ ve $3^{10/5} = 9 \not\equiv 1$, bu yüzden çözüm yoktur. $k = 3$ için $d = 1$, bu yüzden tek bir çözüm vardır. $3 \cdot 7 = 21 \equiv 1 \pmod{10}$ olduğu için $x = 3^7$ bir çözümdür: $(3^7)^3 = 3^{21} = (3^{10})^2 \cdot 3 \equiv 3$. $3^5 = 243 \equiv 1$ olduğu için $x \equiv 3^7 \equiv 9$ ve $9^3 = 729 \equiv 3$. Tersinir elemanların beşinci kuvvetleri $10/5 = 2$ sınıf oluşturur: 1 ve 10.
:::

::: solution exr:ord-fermat-primes
$p - 1 = 2^{2^m}$ sayısının tek bir asal çarpanı vardır: 2. @prop:ord-test gereğince $g$, ancak ve ancak $g^{(p-1)/2} \not\equiv 1$ ise ilkel köktür. $k = 2$ ile @thm:ord-power-residue gereğince $g$, ancak ve ancak $g^{(p-1)/2} \equiv 1$ ise bir karedir. Yani ilkel kökler kare olmayanlardır ve bunlardan $\varphi(p - 1) = (p - 1)/2$ tane vardır. 17 modülünde $3^8 \equiv -1$, bu yüzden 3 bir ilkel köktür.
:::

::: solution exr:ord-order-crt
$\gcd(m, n) = 1$ olduğu için ancak ve ancak $a^e \equiv 1$ denkliği hem $m$ hem $n$ modülünde sağlanıyorsa, yani @prop:ord-divides gereğince iki mertebe de $e$'yi bölüyorsa $a^e \equiv 1 \pmod{mn}$ olur. Bu koşulu sağlayan en küçük $e$, ikisinin en küçük ortak katıdır. Yani $\operatorname{ord}_{91}(2) = \operatorname{lcm}(3, 12) = 12$ ve $\operatorname{ord}_{143}(3) = \operatorname{lcm}(5, 3) = 15$.
:::

::: solution exr:ord-safe-prime
$\varphi(q) = 2p$, bu yüzden her mertebe 1, 2, $p$ ya da $2p$'dir. Mertebe 1 ise $a = 1$. Mertebe 2 ise $a^2 \equiv 1$. @thm:zn-lagrange gereğince $x^2 - 1$ polinomunun yalnızca $\pm 1$ kökleri vardır, bu yüzden $a \equiv -1$. $a$'nın mertebesi $p$ ise $(-a)^p = -a^p \equiv -1$ ve $(-a)^2 = a^2 \not\equiv 1$, bu yüzden $-a$'nın mertebesi $2p$'dir. $a$'nın mertebesi $2p$ ise karesi 1 olduğu ve kendisi 1 olmadığı için $a^p \equiv -1$, bu yüzden $(-a)^p \equiv 1$ ve $-a$'nın mertebesi $p$'dir. $q = 23$ için 5'in mertebesi 22'dir ve $-5 \equiv 18$'in mertebesi 11'dir.
:::

::: solution exr:ord-power-sums
$g$ bir ilkel kök olsun. $1, \dots, p - 1$ tersinir elemanları $g^0, \dots, g^{p-2}$ sayılarıdır, bu yüzden toplam $r = g^k$ olmak üzere $\sum_{i=0}^{p-2} r^i$'dir. $(p - 1) \mid k$ ise $r \equiv 1$ ve toplam $p - 1 \equiv -1$'dir. Aksi hâlde $r \not\equiv 1$ ve $(r - 1) \sum_{i=0}^{p-2} r^i = r^{p-1} - 1 \equiv 0$. $r - 1$ bir tersinir eleman olduğu için toplam $\equiv 0$'dır.
:::

::: solution exr:ord-universal-exponent
1. Her mertebe $\varphi(n)$'yi böler, bu yüzden en küçük ortak katları da böler. $n \geq 3$ için $-1$ tersinir elemanının mertebesi 2'dir, bu yüzden $2 \mid \lambda_C(n)$.
2. @prop:ord-carmichael-formula gereğince $\lambda_C(n)$, $n$'nin $q$ asal kuvvet çarpanları üzerinden $\lambda_C(q)$ değerlerinin en küçük ortak katıdır. Yani ancak ve ancak her $\lambda_C(q) \leq 2$ ise $\lambda_C(n) \leq 2$ olur. Tek sayı olan asal kuvvetleri arasında yalnızca $q = 3$ için $\lambda_C(q) = p^{k-1}(p - 1) \leq 2$ olur, 2'nin kuvvetleri arasında da yalnızca 2, 4 ve 8 için olur. Yani ancak ve ancak $n \mid 24$ ise $\lambda_C(n) \leq 2$ olur ve 24'ün $n \geq 3$ olan bölenleri için $\lambda_C(n) = 2$.
:::

::: solution exr:ord-midy
1. $0 < a < n$ için $a/n$'nin basamakları ancak ve ancak $(10^j - 1)a/n$ bir tam sayıysa ilk basamaktan itibaren $j$ periyoduyla tekrar eder. $\gcd(a, n) = 1$ olduğu için bu, @prop:ord-decimal-period önermesindeki gibi $n \mid 10^j - 1$ demektir. $a/n$'ye bir tam sayı eklemek noktadan sonraki basamaklarını değiştirmez. Yani periyot $\operatorname{ord}_n(10)$'dur. $1/49$ için 42, $1/77$ için $\operatorname{lcm}(6, 2) = 6$'dır.
2. $(10^k)^2 \equiv 1$ ve $10^k \not\equiv 1$, bu yüzden @thm:zn-lagrange gereğince $10^k \equiv -1$. $10^k = pt - 1$ yazın. O zaman $10^k/p$'nin kesir kısmı $1 - 1/p$'dir. Blok, yarıları $H$ ve $L$ olmak üzere $H \cdot 10^k + L$ olsun. $10^k/p$'nin noktadan sonraki basamakları, $1/p$'nin basamaklarının $k$ basamak kaydırılmışıdır, bu yüzden kesir kısmı $(L \cdot 10^k + H)/(10^{2k} - 1)$'dir. Şimdi $1/p = (H \cdot 10^k + L)/(10^{2k} - 1)$ ve $1/p$ ile $10^k/p$'nin kesir kısmının toplamı 1'dir. Yani $(H + L)(10^k + 1) = 10^{2k} - 1$ ve $H + L = 10^k - 1$.
:::

::: hint exr:ord-hooley
1000'in altındaki asallar üzerindeki çarpım yaklaşık $0.37400$'dür ve tam çarpım $0.3739558\ldots$'dir, bu da sayıma yakındır. Bir $p$ asalı için 2, ancak ve ancak $p - 1$'i bölen bir $q$ asalı için $2^{(p-1)/q} \equiv 1$ ise, yani @thm:ord-power-residue gereğince 2 bir $q$. kuvvet kalanıysa ilkel kök değildir. Sezgisel olarak asalların $1/(q - 1)$ oranı için $q \mid p - 1$ olur ve bunların $1/q$ oranı için 2 bir $q$. kuvvettir. Bu olaylar farklı $q$ değerleri için bağımsız olsaydı, 2'nin ilkel kök olduğu asalların oranı $A$ olurdu. Hooley'in çalışması, hipotez altında bu tahminin hatasının küçük olduğunu gösterir.
:::

::: hint exr:ord-heath-brown
1. 2, 3 ve 5 asaldır ve hiçbiri $-1$ ya da bir kare değildir. Sanı en çok iki asal için geçersizdir, bu yüzden üçünden en az biri için geçerlidir.
2. $k = 2$ ile @thm:ord-power-residue gereğince bir tersinir eleman ancak ve ancak indeksi çiftse bir karedir. $\operatorname{ind}(a)$ ve $\operatorname{ind}(b)$ tek sayıysa, $\operatorname{ind}(ab) \equiv \operatorname{ind}(a) + \operatorname{ind}(b)$ çift olan $p - 1$ modülünde çifttir. Bir kare ilkel kök değildir, bu yüzden $a$ ve $b$ ilkel kökse $ab$ değildir.
:::

::: hint exr:ord-diffie-hellman-paper
Dinleyici $A$'dan $a = \operatorname{ind}_g(A)$ değerini ve sonra $B^a$ anahtarını hesaplar. $p = 101$ ve $g = 2$ ile: $A = 2^{37} \bmod 101 = 55$, $B = 2^{58} \bmod 101 = 47$ olur ve hem $47^{37}$ hem $55^{58}$, $\equiv 82$'dir.
:::

::: solution exr:ord-least-roots-compute
$10^5$'in altındaki asalları bir kalburla bulun ve her biri için `PrimitiveRoot` fonksiyonunu çağırın. En küçük ilkel köklerin en büyüğü 44'tür; $p = 71\,761$ için ortaya çıkar. $10^5$'in altındaki tek sayı olan 9591 asaldan 3603'ünün en küçük ilkel kökü 2'dir. Bu, $0.3757$ oranıdır ve Artin sabiti $0.3739558$'e yakındır. 10 sayısı, 2 ve 5 dışındaki asalların $0.3772$ oranı için bir ilkel köktür.
:::
