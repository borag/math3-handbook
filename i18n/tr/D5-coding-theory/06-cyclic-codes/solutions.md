---
title: "Çözümler"
source: content/D5-coding-theory/06-cyclic-codes/solutions.md
source_hash: "f0692baf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cycc-opening
1. Birincisi devirlidir, çünkü kaydırma $1010$ ile $0101$'in yerlerini değiştirir. İkincisi devirli değildir, çünkü $1100$'ın kaydırılmışı $0110$'dır.
2. $x^3 + 2x^4 = 2 + x^3$, yani $(2, 0, 0, 1)$ kelimesi.
3. $\mathbb{F}_q^n$'dir, çünkü kelimenin kaydırılmışları ve onların katları bu uzayı gerer.
:::

::: answer chk:cycc-ideals
1. $g = 1 + x + \dots + x^{n-1}$ ve $h = x - 1$.
2. $2^{15 - 11} = 16$.
3. $R_7$'de kelime $x^5 (1 + x + x^3)$'tür ve $x$ tersinirdir. Demek ki $1 + x + x^3 \in C$'dir.
:::

::: answer chk:cycc-encoding
1. $m = x^3$ ve $x^6 \bmod g = 1 + x^2$'dir. Demek ki kod kelimesi $1010001$'dir.
2. $1 + x + x^2 + x^3 + x^5 + x^6$'nın kalanı $x + x^2 = x^4 \bmod g$'dir. Demek ki hata 4 konumundadır ve $1111111$ gönderilmiştir.
3. $0, 1, 2, 3$ konumlarında 4'tür. Çemberin öteki yanından gitmek 5 konum gerektirir.
:::

::: answer chk:cycc-zeros
1. $T = \{0, 1, 2, 4, 8\}$'dir ve boyut 10'dur. Kod, Hamming kodunun çift ağırlıklı kelimelerini içerir.
2. $c_0 + \dots + c_{n-1} = c(1)$ toplamı bütün kod kelimeleri için 0'dır.
3. $2^3 = 8$ tane; boyutları $23, 22, 12, 12, 11, 11, 1, 0$'dır.
:::

::: answer chk:cycc-idempotent
1. Tekrar kodu için $1 + x + \dots + x^{n-1}$, çünkü dönüşümü 0'da 1, başka yerlerde 0'dır. Çift ağırlık kodu için $x + x^2 + \dots + x^{n-1}$.
2. Üreteç polinomu, $C$'nin $h$ denetim polinomu olan devirli kod. Tanımlayıcı kümesi $T$'nin tümleyenidir.
3. Hayır, çünkü $(1 + x)^2 = 1 + x^2$'dir. İdempotenti $x + x^2$ olan çift ağırlık kodunu üretir.
:::

::: answer chk:cycc-qr
1. $71$, $73$, $79$, $89$ ve $97$ için.
2. $10^2 - 10 + 1 = 91 < 103$'tür, dolayısıyla tek sayı olan en küçük ağırlık en az 11'dir.
3. $W_0 = d^2 = 1$ eşitliğinde. $d$ çift sayı ise $c c'$ çarpımı 0'dır.
:::

::: answer chk:cycc-limits
1. $15 \cdot 4 = 60$.
2. Tanımlayıcı kümesi $3^{-1} T = 5 T = \{5, 3, 6\}$'dır. Demek ki bu, $g = 1 + x^2 + x^3$ olan koddur.
3. @cor:cycc-odd-distance. İspatı, en küçük uzaklığı $12 - 1$ olarak verir.
:::

## Alıştırmalar

::: solution exr:cycc-length-nine
$\{0\}$, $\{3, 6\}$ ve $\{1, 2, 4, 8, 7, 5\}$ yan kümeleri $1 + x$, $1 + x + x^2$ ve $1 + x^3 + x^6$ çarpanlarını verir. Alt kümelerin çarpımları şunlardır:

| $g$ | $\dim$ | $g$ | $\dim$ |
| --- | --- | --- | --- |
| $1$ | 9 | $1 + x^3 + x^6$ | 3 |
| $1 + x$ | 8 | $(1 + x)(1 + x^3 + x^6)$ | 2 |
| $1 + x + x^2$ | 7 | $1 + x + \dots + x^8$ | 1 |
| $1 + x^3$ | 6 | $x^9 - 1$ | 0 |
:::

::: solution exr:cycc-sum-zero
Toplam $c(1)$'dir ve ancak ve ancak $x - 1$, $c(x)$'i bölüyorsa 0'dır. $x - 1$, $x^n - 1$'i böldüğü için kod, $g = x - 1$ olan devirli bir koddur. Demek ki $h = 1 + x + \dots + x^{n-1}$'dir; bunun katsayılarını ters sırada yazmak yine kendisini verir ve dual, tekrar kodudur. $11 \dots 1$ kelimesinin toplamı $n$'dir, dolayısıyla bu kelime ancak ve ancak $\mathbb{F}_q$'nun karakteristiği $n$'yi bölüyorsa koddadır.
:::

::: solution exr:cycc-other-seven
$h = (1 + x)(1 + x + x^3) = 1 + x^2 + x^3 + x^4$ ve $h^* = 1 + x + x^2 + x^4$'tür. Satırlar $1110100$, $0111010$ ve $0011101$'dir. $m = 1 + x$ iletisi için $g$ modülünde $x^3 + x^4$ gerekir. Burada $x^3 = 1 + x^2$ ve $x^4 = x + x^3 = 1 + x + x^2$'dir, dolayısıyla kalan $x$'tir. Kod kelimesi $0101100$'dır.
:::

::: solution exr:cycc-smallest
$c$'yi içeren devirli bir kod, $R_n$'nin $(c)$ idealini içerir ve $(c)$ devirli bir koddur. $\mathbb{F}_q[x]$'te ona, $c(x)$ ile $x^n - 1$'in ürettiği ideal karşılık gelir; bu idealin monik üreteci en büyük ortak bölendir (@prop:ufd-pid-bezout). Bu bölen $x^n - 1$'i böler, dolayısıyla üreteç polinomudur. $c = 0$ için $x^n - 1$'dir.

$1111000$ için $c = 1 + x + x^2 + x^3 = (1 + x)^3$'tür ve $x^7 - 1$ ile en büyük ortak böleni $1 + x$'tir. Kod, çift ağırlık kodudur.
:::

::: solution exr:cycc-lattice
İdeallerin kesişimleri ve toplamları idealdir. Bir kelime ancak ve ancak $g_1$ ve $g_2$ onu bölüyorsa iki kodda da bulunur; dolayısıyla $C_1 \cap C_2$'nin üreteç polinomu, $x^n - 1$'i bölen $\operatorname{lcm}(g_1, g_2)$'dir. Toplama, $\mathbb{F}_q[x]$'in $(g_1, g_2)$ ideali karşılık gelir, dolayısıyla onun üreteç polinomu $\gcd(g_1, g_2)$'dir.

$C_1 \cap C_2$'nin idempotenti $e_1 e_2$'dir. Bu eleman iki kodda da bulunur ve iki kodda da olan bir $c$ için $e_1 e_2 c = e_1 c = c$'dir.
:::

::: solution exr:cycc-dual-zeros
@thm:cycc-dual gereğince $C^{\perp}$'in üreteç polinomu, $x^k h(1/x)$'in bir sabitle çarpımıdır. Kökleri $h$'nin köklerinin tersleridir ve $h$'nin kökleri $j \notin T$ olan $\alpha^j$'lerdir. Demek ki tanımlayıcı küme $T' = \{-j : j \notin T\}$'dir.

$C \subseteq C^{\perp}$, ancak ve ancak $T' \subseteq T$ ise geçerlidir. Bu, $j \notin T$ olduğunda $-j \in T$ olduğunu söyler. Öz-dual olmak $T' = T$ demektir. Ama ancak ve ancak $0 \notin T$ ise $0 \in T'$'dür, dolayısıyla bu hiçbir zaman olmaz.
:::

::: solution exr:cycc-four-codes
Ancak ve ancak iki siklotomik yan küme varsa dört kod vardır (@prop:cycc-count). Bunlardan biri $\{0\}$'dır, dolayısıyla $K_1$ sıfırdan farklı bütün kalanları içermelidir. $K_1$'in bütün elemanları $q$'nun kuvvetleridir, dolayısıyla tersinirdir. Demek ki sıfırdan farklı her kalan tersinirdir, $n$ bir asaldır ve $q$ grubu üretir. Tersine, $n$ bir asalsa ve $q$ grubu üretiyorsa $K_1$'de sıfırdan farklı $n - 1$ kalanın hepsi vardır.

$q = 2$ için asallar $3, 5, 11, 13$ ve $19$'dur.
:::

::: solution exr:cycc-crc16
1. $\mathbb{F}_2$'de $g(1) = 4 = 0$'dır. Saptanmayan bir $e$ hata kelimesi $g$'nin bir katıdır, dolayısıyla $e(1) = 0$'dır ve ağırlığı çift sayıdır.
2. $32767$ bitlik bir blokta iki hata, $1 \le j \le 32766$ olmak üzere $x^i (1 + x^j)$'yi oluşturur. $g(0) \ne 0$ olduğu için $g$ bu kelimeyi yalnızca $g$ modülünde $x^j = 1$ ise, dolayısıyla yalnızca $32767$, $j$'yi bölüyorsa böler. $32768$ bitlik bir blokta 0 ve $32767$ konumlarındaki hatalar saptanmaz.
3. İki ucunda da 1 olan $2^{15}$ örüntü vardır ve yalnızca $g$'nin kendisi gözden kaçar. Kesir $2^{-15}$'tir.
:::

::: solution exr:cycc-hamming-q
$q \equiv 1 \pmod{q - 1}$ olduğu için $n = 1 + q + \dots + q^{r-1} \equiv r$'dir. Demek ki $\gcd(n, q - 1) = \gcd(r, q - 1) = 1$'dir.

$\alpha$'nın mertebesi $n$'dir. $a \in \mathbb{F}_q^\times$ olmak üzere $\alpha^i = a \alpha^j$ olsun. O zaman $a = \alpha^{i-j}$, $a^n = 1$ ve $a^{q-1} = 1$ eşitliklerini sağlar, dolayısıyla $a = 1$ ve $i \equiv j \pmod n$'dir.

Demek ki $\alpha$'nın $n$ kuvveti, $\mathbb{F}_q$ üzerinde sütunlar olarak, orantılı vektörlerin $n$ sınıfının her birinden bir vektör alır. @thm:cycc-zeros gereğince tanımlayıcı kümesi $K_1$ olan kod $\sum_i c_i \alpha^i = 0$ ile verilir. Bu, @def:hgol-hamming tanımındaki gibi bir koddur.
:::

::: solution exr:cycc-repeated
1. Karakteristik 2'de $x^n - 1 = (1 + x)^n$'dir. Demek ki kodların üreteç polinomları $0 \le i \le n$ için $g = (1 + x)^i$'dir ve daha büyük bir $i$ daha küçük bir kod verir.
2. Burada $g = 1 + x^{n/2}$'dir. Kod kelimeleri $\deg u < n/2$ olan $u(x) + x^{n/2} u(x)$'lerdir ve bunlar $(u, u)$ kelimeleridir.
3. $f = \sum_i f_i x^i$ için $f^2 = \sum_i f_i x^{2i}$ ve $a$ adım sonra $R_n$'de $f^n = \sum_i f_i x^{ni} = f(1)$ elde ederiz. $f$ idempotentse $f = f^n = f(1)$'dir, dolayısıyla $f$, 0 ya da 1'dir. Her $c \in C$ için $ec = c$ olan bir $e \in C$ elemanı $e^2 = e$ eşitliğini sağlar ve $C$'yi üretir. Demek ki yalnızca $\{0\}$'da ve bütün uzayda böyle bir eleman vardır.
:::

::: solution exr:cycc-idempotent-power
@prop:ffc-coset-degree gereğince $\mathbb{F}_q[x]/(f_i)$ cisminin, $d$, $m$'yi bölmek üzere, $q^{d}$ elemanı vardır. Demek ki $q^d - 1$, $q^m - 1$'i böler ve cismin sıfırdan farklı her elemanının $q^m - 1$ kuvveti 1'e eşittir. $g$'nin $i$. bileşeni ancak ve ancak $f_i$, $g$'yi bölüyorsa 0'dır. Demek ki $e = g^{q^m - 1}$'in bileşeni bu $i$'lerde 0, ötekilerde 1'dir.

@prop:cycc-crt gereğince $C$, birinci türden $i$'lerde 0 olan çokluların kümesidir. Demek ki $e \in C$ ve $e^2 = e$'dir ve $ec = c$ eşitliği $C$'nin bütün kelimeleri için ve yalnızca onlar için geçerlidir. Özellikle $C$'yi $e$ üretir. $C$ üzerinde $ec = c$ olan bir elemanın bileşeni ikinci türden her $i$'de 1'dir, dolayısıyla $C$'de böyle yalnızca bir eleman vardır. Bir idempotentin bileşenleri 0 ve 1'dir. $C$'yi üretiyorsa, bileşeni ancak ve ancak ikinci türden $i$'lerde 1'dir.

$n = 7$ için $m = 3$ ve $e = g^7 = g \cdot g^2 \cdot g^4$'tür. $R_7$'de $g^2 = 1 + x^2 + x^6$ ve $g^4 = 1 + x^4 + x^5$'tir. $g$ ile $g^2$'nin çarpımı $x + x^5 + x^6$'dır. Bunun $g^4$ ile çarpımı $x + x^2 + x^4$'tür.
:::

::: solution exr:cycc-perfect-differences
$u = -1$ ile yapılan ispatta $d^2$ fark, $d$ tane 0 ile başka $d^2 - d$ farktır. Sıfırdan farklı $p - 1 = d^2 - d$ kalanın hepsi geçer, dolayısıyla her biri tam olarak bir kez geçer.

Örneğin $p = 7$ ve $B = \{0, 1, 3\}$ için farklar $1, 3, 2$ ve bunların ters işaretlileri $6, 4, 5$'tir.
:::

::: solution exr:cycc-burst-correct
$W$, ilk $\min(2b, n)$ konumun dışında 0 olan kelimelerin uzayı olsun. $c \in W$ bir kod kelimesi olsun. $u$, $c$'nin ilk $b$ konumdaki parçası olsun ve $v = u - c$ olsun. O zaman $u$ ve $v$, 0'dır ya da uzunluğu en çok $b$ olan patlamalardır ve sendromları aynıdır. Varsayım gereğince $u = v$'dir, dolayısıyla $c = 0$'dır. Demek ki $W \cap C = \{0\}$ ve $\min(2b, n) + k \le n$'dir. $k \ge 1$ olduğu için bu $2b \le n - k$ verir.

Program için: $g = (1 + x + x^2)(1 + x + x^4)$, $x^{15} - 1$'i böler. Uzunluğu en çok 3 olan $15 \cdot (1 + 1 + 2) = 60$ patlama vardır. `examples/D5/cyclic` içindeki `TestBurstCorrection`, sıfırdan farklı 60 farklı sendrom bulur. Burada $n - k = 6 = 2 \cdot 3$'tür, dolayısıyla $n - k$ değeri aynı olan hiçbir kod daha uzun patlamaları düzeltmez.
:::

::: hint exr:cycc-qr-self-dual
1. @exr:cycc-dual-zeros gereğince $C^{\perp}$'in tanımlayıcı kümesi $\{-j : j \notin Q\}$'dur. $p \equiv 7 \pmod 8$ için $-N = Q$'dur, dolayısıyla bu küme $Q \cup \{0\}$'dır. O zaman $C$, $C^{\perp}$ ile $11 \dots 1$'in gerdiği uzayın toplamıdır. Genişletilmiş kelimelerin standart iç çarpımlarını hesaplayın ve boyutları karşılaştırın.
2. Üreten idempotentin kaydırılmışları $C$'yi gerer. @alg:cycc-qr gereğince idempotentin ağırlığı $(p - 1)/2$'dir, dolayısıyla genişletilmiş her kaydırılmışının ağırlığı, 4'ün bir katı olan $(p + 1)/2$'dir. @prop:lcod-even-weights önermesini kullanın. $p = 47$ için karekök sınırı $d \ge 8$ verir ve oradan başlayarak 4 modülünde 3 olan ilk sayı $11$'dir.
3. Burada $-1 \in Q$'dur, dolayısıyla $C^{\perp}$'in tanımlayıcı kümesi $N \cup \{0\}$'dır.
:::

::: solution exr:cycc-qr-weights
Sayıları `TestResidueWeights` yazdırır. Ortaya kadar olan sıfırdan farklı değerler şunlardır:

| $p$ | $0 < w \le (p + 1)/2$ için sıfırdan farklı $A_w$ |
| --- | --- |
| 7 | $A_3 = A_4 = 7$ |
| 17 | $A_5 = 34$, $A_6 = A_7 = 68$, $A_8 = A_9 = 85$ |
| 23 | $A_7 = 253$, $A_8 = 506$, $A_{11} = A_{12} = 1288$ |
| 31 | $A_7 = 155$, $A_8 = 465$, $A_{11} = 5208$, $A_{12} = 8680$, $A_{15} = A_{16} = 18259$ |

Bir kod kelimesinin tümleyeni bir kod kelimesidir, dolayısıyla $A_{p-w} = A_w$'dir. Her satırdaki ilk $w$ en küçük uzaklıktır.

Genişletilmiş kodda ağırlığı $2i$ olan $A_{2i-1} + A_{2i}$ kelime vardır ve bunların $A_{2i-1}$ tanesinin $\infty$ konumunda 1 bulunur. Otomorfizmalar $\infty$'u her konuma taşır, dolayısıyla bu kelimelerden belli bir konumda 1 bulunanların sayısı $p + 1$ konumun her biri için aynıdır. 1'leri iki yolla sayın: $(p + 1) A_{2i-1} = 2i (A_{2i-1} + A_{2i})$.
:::

::: solution exr:cycc-lean-factor
```lean
import Mathlib.Algebra.CharP.Two
import Mathlib.Algebra.Polynomial.Basic
import Mathlib.Data.ZMod.Basic
import Mathlib.Tactic.LinearCombination

open Polynomial

/-- The factorization of x ^ 7 - 1 over the field with two elements. -/
example : (X ^ 7 - 1 : (ZMod 2)[X]) = (X + 1) * (X ^ 3 + X + 1) * (X ^ 3 + X ^ 2 + 1) := by
  have h : (2 : (ZMod 2)[X]) = 0 := by
    have h2 : (2 : ZMod 2) = 0 := rfl
    rw [show (2 : (ZMod 2)[X]) = C 2 from rfl, h2, C_0]
  linear_combination (-(X ^ 6 + X ^ 5 + 2 * X ^ 4 + 2 * X ^ 3 + X ^ 2 + X + 1)) * h
```

Tam sayılar üzerinde çarpım $x^7 + 2x^6 + 2x^5 + 4x^4 + 4x^3 + 2x^2 + 2x + 1$'dir. Bunun $x^7 - 1$'den farkı, son satırdaki polinomun iki katıdır.
:::
