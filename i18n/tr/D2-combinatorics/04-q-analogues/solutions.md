---
title: Çözümler
source: content/D2-combinatorics/04-q-analogues/solutions.md
source_hash: "4661bffb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:qan-integers
1. $[5]_q! = 1 + 4q + 9q^2 + 15q^3 + 20q^4 + 22q^5 + 20q^6 + 15q^7 + 9q^8 + 4q^9 + q^{10}$ ve $1 + 4 + 9 + 15 + 20 + 22 + 20 + 15 + 9 + 4 + 1 = 120$.
2. $[2]_q + q^2 [3]_q = (1 + q) + (q^2 + q^3 + q^4) = [5]_q$.
3. $[3]_2 = 7$, $[3]_3 = 13$ ve $[3]_5 = 31$.
:::

::: answer chk:qan-gaussian-binomial
1. $\binom{5}{2}_q = \frac{(1 - q^5)(1 - q^4)}{(1 - q)(1 - q^2)} = (1 + q^2)(1 + q + q^2 + q^3 + q^4)$. İkinci kurala göre $\binom{4}{2}_q + q^3 \binom{4}{1}_q = (1 + q + 2q^2 + q^3 + q^4) + (q^3 + q^4 + q^5 + q^6)$. İkisi de $1 + q + 2q^2 + 2q^3 + 2q^4 + q^5 + q^6$ verir.
2. Kelimeler $10001$ ve $01010$'dır. $q^3$'ün katsayısı 2'dir.
3. Katsayı 1'dir. Yalnızca bir inversiyonu olan tek kelime $0^{n-k-1} 1 0 1^{k-1}$'dir.
:::

::: answer chk:qan-partitions-in-box
1. Yol, 3 satırlı ve 4 sütunlu kutuda E, E, N, N, E, N, E'dir. Yolun üstündeki satırlarda yukarıdan başlayarak $3, 2, 2$ hücre vardır, yani $\lambda = (3, 2, 2)$. Birlerin ardından gelen sıfırların sayısı $3, 3, 1, 0$'dır ve $3 + 3 + 1 = 7 = |\lambda|$.
2. En çok 2 parçalı ve her parçası en çok 3 olan bölüntüler $\emptyset$, $(1)$, $(2)$, $(1, 1)$, $(3)$, $(2, 1)$, $(3, 1)$, $(2, 2)$, $(3, 2)$, $(3, 3)$'tür. Büyüklükleri $1 + q + 2q^2 + 2q^3 + 2q^4 + q^5 + q^6 = \binom{5}{2}_q$ verir.
3. $j = 0, 1, 2$ için terimler $1$, $q (1 + q)^2$ ve $q^4$'tür. Toplam $1 + q + 2q^2 + q^3 + q^4 = \binom{4}{2}_q$'dur.
:::

::: answer chk:qan-subspaces
1. $(8 - 1)(8 - 2)(8 - 4) = 168$.
2. İkinci vektörü birinciye ekleyin: satırlar $(1, 0, 1)$ ve $(0, 1, 1)$ olur. Pivotlar 1. ve 2. sütundadır ve @eq:qan-free-row eşitliği $\lambda = (1, 1)$ verir.
3. Serbest elemanlar $(1, 2)$, $(1, 4)$ ve $(2, 4)$ yerlerindedir. Bu yüzden $3^3 = 27$ alt uzay vardır ve $\lambda = (2, 1)$'dir.
:::

::: answer chk:qan-binomial-theorem
1. Çarpım $1 + (1 + q + q^2 + q^3) x + (q + q^2 + 2q^3 + q^4 + q^5) x^2 + (q^3 + q^4 + q^5 + q^6) x^3 + q^6 x^4$'tür. Bu, $\sum_k q^{\binom{k}{2}} \binom{4}{k}_q x^k$ toplamıdır.
2. Yalnızca $S = \{1, 3\}$.
3. Solda, $i_1 \le i_2$ ve $i_1 + i_2 = 3$ olan $q^i x$ çarpan çiftleri $(0, 3)$ ve $(1, 2)$'dir. Sağda $1/((1 - q)(1 - q^2))$, 3'ün, her parçası 1 ya da 2 olan bölüntülerini sayar. Bunlar $1 + 1 + 1$ ve $1 + 2$'dir. İki taraf da 2 verir.
:::

::: answer chk:qan-chains
1. $[3]_3! = 1 \cdot 4 \cdot 13 = 52$.
2. $\binom{3}{2}_q \binom{4}{1}_q = (1 + q + q^2)(1 + q + q^2 + q^3) = 1 + 2q + 3q^2 + 3q^3 + 2q^4 + q^5$. $q = 1$ için bu $12 = 4!/(1! \, 2! \, 1!)$ eder.
3. Bir zincir, bir $V_1$ düzleminin seçimidir, yani 7 zincir vardır. 2. madde $\binom{3}{2, 1}_2 = \binom{3}{2}_2 = 7$ verir.
:::

## Alıştırmalar

::: solution exr:qan-small-factorials
1. Faktöriyeller $1$, $1 + q$, $1 + 2q + 2q^2 + q^3$, $1 + 3q + 5q^2 + 6q^3 + 5q^4 + 3q^5 + q^6$ ve @chk:qan-integers içindeki $[5]_q!$'dir. $0, 1, 3, 6, 10$ dereceleri $\binom{n}{2}$'dir ve katsayıların toplamları $n!$'dir.
2. $0 \le i < mn$ olan her $i$'yi, $0 \le a < m$ ve $0 \le b < n$ için $i = a + m b$ biçiminde yazın. Bu bir eşlemedir, dolayısıyla $[mn]_q = \sum_a q^a \sum_b (q^m)^b = [m]_q \, [n]_{q^m}$.
:::

::: solution exr:qan-recurrence-rows
1. $\binom{7}{1}_q = [7]_q$, $\binom{7}{2}_q = 1 + q + 2q^2 + 2q^3 + 3q^4 + 3q^5 + 3q^6 + 2q^7 + 2q^8 + q^9 + q^{10}$ ve $\binom{7}{3}_q$'nun katsayıları $1, 1, 2, 3, 4, 4, 5, 4, 4, 3, 2, 1, 1$'dir.
2. $\binom{6}{3}_q$'nun katsayıları $1, 1, 2, 3, 3, 3, 3, 2, 1, 1$'dir ve $q^4 \binom{6}{2}_q$, $q^4, \dots, q^{12}$ katsayılarına $1, 1, 2, 2, 3, 2, 2, 1, 1$ ekler. Toplam, 1. maddedeki satırdır.
:::

::: solution exr:qan-box-count
4'ün, en çok 3 parçalı ve her parçası en çok 3 olan bölüntüleri $(3, 1)$, $(2, 2)$ ve $(2, 1, 1)$'dir. $\binom{6}{3}_q$ içinde $q^4$'ün katsayısı 3'tür. 3'ün bölüntüleri $(3)$, $(2, 1)$ ve $(1, 1, 1)$'dir ve üçü de sığar, bu yüzden $q^3$'ün katsayısı da 3'tür.
:::

::: solution exr:qan-small-subspaces
1. $\mathbb{F}_3^2$ içindeki doğrular $(1, 0)$, $(0, 1)$, $(1, 1)$ ve $(1, 2)$ ile gerilir. Bu $\binom{2}{1}_3 = 4$ eder. Tek düzlem $\mathbb{F}_3^2$'dir.
2. Sıfırdan farklı her $\mathbf{a}$, $\mathbf{a} \cdot \mathbf{x} = 0$ düzlemini verir. Örneğin $x_1 = 0$, $\{000, 010, 001, 011\}$ verir ve $x_1 + x_2 + x_3 = 0$, $\{000, 110, 101, 011\}$ verir.
3. Sayılar $1, 31, 155, 155, 31, 1$'dir.
:::

::: solution exr:qan-pascal-rules
1. Birinci kuralın terimlerini $[k]_q! \, [n - k]_q!$ paydasına alın. Toplam, bu paydanın üzerinde $[n - 1]_q! \, ([k]_q + q^k [n - k]_q)$ olur. @eq:qan-q-add gereğince parantez $[n]_q$'dur, yani toplam $\binom{n}{k}_q$'dur. İkinci kural da aynı biçimde $[n - k]_q + q^{n-k} [k]_q = [n]_q$ verir.
2. Kuralların farkı $(1 - q^{n-k}) \binom{n-1}{k-1}_q - (1 - q^k) \binom{n-1}{k}_q = 0$'dır. $1 - q$'ya bölün.
:::

::: solution exr:qan-vandermonde-proof
1. İlk $n$ harf $k - j$ tane bir, son $m$ harf $j$ tane bir içersin. İki parçanın içindeki inversiyonlar $\binom{n}{k-j}_q \binom{m}{j}_q$ verir. İlk parçadaki $k - j$ birin her biri, ikinci parçadaki $m - j$ sıfırın her birinden önce durur. Bu, $q^{(m-j)(k-j)}$ çarpanını verir.
2. $m = n = k$ alın, $\binom{n}{n-j}_q = \binom{n}{j}_q$ eşitliğini kullanın ve $j$ yerine $n - j$ yazın. $q = 1$ için bu, $\sum_j \binom{n}{j}^2 = \binom{2n}{n}$ eşitliğidir.
:::

::: solution exr:qan-gl2
1. $(p^2 - 1)(p^2 - p)$ ifadesi $6$, $48$ ve $480$ verir.
2. $D$ köşegen matris olsun. O zaman $\det (DA) = d \det A$ olur ve $D^{-1}$ ile çarpma ters dönüşümdür. Dolayısıyla determinantın sıfırdan farklı $p - 1$ değerinin hepsi eşit sıklıkta görülür ve $|\mathrm{SL}_2(\mathbb{F}_p)| = (p^2 - 1)(p^2 - p)/(p - 1) = p (p^2 - 1)$.
:::

::: solution exr:qan-containing-line
1. $W$'nin sıralı bir tabanını sabitleyin. Bunu bağımsız $\mathbf{v}_1, \dots, \mathbf{v}_k$ vektörlerine genişletmenin $(p^n - p^i) \cdots (p^n - p^{k-1})$ yolu vardır. $W$'yi kapsayan $k$ boyutlu her $U$, $(p^k - p^i) \cdots (p^k - p^{k-1})$ kez ortaya çıkar. Oran $\prod_{j=i}^{k-1} (p^{n-j} - 1)/(p^{k-j} - 1) = \binom{n-i}{k-i}_p$'dir.
2. Her $\mathbf{w}_j$'nin $U$ ile $\mathbf{w}_1, \dots, \mathbf{w}_{j-1}$'in germesi dışında olduğu $\mathbf{w}_1, \dots, \mathbf{w}_{n-k}$ dizilerinin sayısı $(p^n - p^k) \cdots (p^n - p^{n-1})$'dir. Böyle her $W$'nin $(p^{n-k} - 1) \cdots (p^{n-k} - p^{n-k-1})$ sıralı tabanı vardır. Oran $\prod_{j=0}^{n-k-1} p^{k+j}/p^j = p^{k(n-k)}$'dir.
:::

::: solution exr:qan-minus-one
$q = -1$ için kural $\binom{n}{k}_{-1} = \binom{n-1}{k-1}_{-1} + (-1)^k \binom{n-1}{k}_{-1}$ biçiminde okunur. $n = 2m$ olsun. $k = 2c + 1$ için iki terim $\binom{m-1}{c}$ ve $-\binom{m-1}{c}$'dir ve toplam 0'dır. $k = 2c$ için toplam $\binom{m-1}{c-1} + \binom{m-1}{c} = \binom{m}{c}$'dir. $n = 2m + 1$ olsun. O zaman $n - 1$ çift sayıdır ve alt indisi tek sayı olan terim 0'dır. Geriye $k = 2c$ ve $k = 2c + 1$ için $\binom{m}{c}$ kalır.
:::

::: hint exr:qan-rref-proof
1. $n$. sütunda bir pivot varsa bu son pivottur, son satır $(0, \dots, 0, 1)$ olur ve diğer satırlar $(k - 1) \times (n - 1)$ boyutlu bir matris oluşturur. Değilse $n$. sütun $k$ satırın hepsinde serbesttir.
2. $U^{\perp}$, $k$ bağımsız denklemin çözüm kümesidir, dolayısıyla boyutu $n - k$'dir. $U^{\perp}$'in dik tümleyeni $U$'yu içerir ve boyutlar uyuşur.
:::

::: hint exr:qan-cauchy-induction
$i = 0$ için çarpan $1 + x$'tir, diğerleri $P_{n-1}(qx)$'tir. $x^k$'nin katsayılarını karşılaştırın ve $k - 1 + \binom{k-1}{2} = \binom{k}{2}$ eşitliğini kullanın.
:::

::: hint exr:qan-alternating-sum
1. @eq:qan-q-binomial içinde $x = -1$ koyun. $i = 0$ çarpanı 0'dır.
2. @eq:qan-symmetry gereğince $k$ ve $n - k$ terimleri birbirini götürür. $n = 2$ için toplam $1 - q$, $n = 4$ için $(1 - q)(1 - q^3)$'tür.
:::

::: hint exr:qan-euler-products
1. $i = 0$ çarpanını dışarı alın. O zaman $a_0 = 1$ ile $a_k = q^k a_k + q^{k-1} a_{k-1}$ olur ve $q^{0 + 1 + \dots + (k-1)} = q^{\binom{k}{2}}$'dir.
2. Burada $(1 - x) G(x) = G(qx)$ olur, dolayısıyla $(1 - q^k) b_k = b_{k-1}$.
3. İki serinin çarpımı $\prod_i (1 - q^i x) / (1 - q^i x) = 1$'dir.
:::

::: hint exr:qan-galois-numbers
1. İki taraf da $(q - 1) [n]_q! / ([k - 1]_q! \, [n - k]_q!)$ değerine eşittir.
2. @eq:qan-pascal-1 gereğince $G_{n+1} = G_n + \sum_k q^k \binom{n}{k}_q$. $q^k = 1 + (q^k - 1)$ yazın ve 1. maddeyi kullanın.
3. Değerler $1, 2, 5, 16, 67, 374, 2825$'tir.
:::

::: hint exr:qan-unimodal
1. $q^i (1 + \dots + q^{d-2i})$ teriminin katsayısı $a_i - a_{i-1}$'dir.
2. $a \le b$ için $[a]_q [b]_q = \sum_{t=0}^{a-1} q^t [a + b - 1 - 2t]_q$. Bir çarpımın bütün parçaları aynı merkezlidir, bu yüzden toplamları simetrik ve tek tepelidir.
3. @eq:qan-multinomial-product eşitliğini ve 2. maddeyi kullanın.
:::

::: hint exr:qan-symmetric-matrices
1. $B$ tersinirse, her $\mathbf{b}$ için $A$'yı tersinir yapan tek bir $c$ vardır. $B$'nin rankı $n - 2$ ise ve çekirdeği $\mathbf{v}$ ile gerilirse, $A$ ancak ve ancak $\mathbf{b} \cdot \mathbf{v} = 1$ ise tersinirdir. Aksi hâlde $A$ tekildir.
2. Değerler $1, 4, 28, 448, 13888$'dir. Formül, çift $n$ için $N_n = 2^n N_{n-1}$ ve tek $n$ için $N_n = (2^n - 1) N_{n-1}$ der. $M_n$ için aynı ayrımla bir indirgeme bağıntısı bulun ya da [@macwilliams1969] kaynağına bakın.
:::

::: hint exr:qan-q-lucas
@eq:qan-q-binomial içindeki $n$ çarpanı $q = \omega$ için $d$'lik $a$ bloğa ayırın. Böylece çarpım $(1 - (-x)^d)^a \prod_{i<b} (1 + \omega^i x)$ olur. $x^{cd + e}$'nin katsayılarını karşılaştırın ve $\omega$ kuvvetlerinin ve işaretlerin uyuştuğunu kontrol edin. $d = 2$ için teorem @exr:qan-minus-one alıştırmasındaki sonucu verir.
:::
