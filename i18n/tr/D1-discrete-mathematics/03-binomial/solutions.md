---
title: Çözümler
source: content/D1-discrete-mathematics/03-binomial/solutions.md
source_hash: "8c86ce58"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bin-meanings
1. $\{1, \dots, 5\}$ kümesinin 5 içermeyen 2 elemanlı alt kümeleri, $\{1, \dots, 4\}$ kümesinin 2 elemanlı alt kümeleridir ve bunlardan $\binom{4}{2} = 6$ tane vardır. 5 içerenler $x \in \{1, \dots, 4\}$ için $\{x, 5\}$ biçimindedir ve bunlardan $\binom{4}{1} = 4$ tane vardır. Böylece $\binom{5}{2} = 4 + 6 = 10$.
2. $\binom{10}{0} + \binom{10}{1} + \binom{10}{2} = 1 + 10 + 45 = 56$.
3. $\binom{6}{2} = 15$ sayısı, $[6]$ kümesinin 2 elemanlı alt kümelerinin sayısıdır, $(0, 0)$ noktasından $(2, 4)$ noktasına giden kafes yollarının sayısıdır ve $(1 + x)^6$ ifadesinde $x^2$'nin katsayısıdır.
:::

::: answer chk:bin-counting
1. @thm:hockey-stick ile $k = 3$ ve $n = 6$ için toplam $\binom{7}{4} = 35$ olur. Toplayarak da $1 + 4 + 10 + 20 = 35$ bulunur.
2. $\binom{9}{3} = 84$. Çay sayısı $j$ üzerinden: $\binom{4}{3} + \binom{5}{1}\binom{4}{2} + \binom{5}{2}\binom{4}{1} + \binom{5}{3} = 4 + 30 + 40 + 10 = 84$.
3. $\binom{12}{3} = 220$.
:::

::: answer chk:bin-algebra
1. $2^7 = 128$, sonra $0$, sonra $7 \cdot 2^6 = 448$.
2. Doğrudan, $1 - 8 + 28 - 56 = -35$. @prop:bin-partial-alternating ile $n = 8$ ve $m = 3$ için toplam $(-1)^3 \binom{7}{3} = -35$ olur.
3. Bu, $11^n = \sum_k \binom{n}{k} 10^k$ olduğunu söyler. $n = 4$ için $1, 4, 6, 4, 1$ elemanları birer basamaktır ve $11^4 = 14641$. 5. satırda basamak olmayan 10 vardır, bu yüzden eldeler basamakları karıştırır: $11^5 = 161051$.
:::

::: answer chk:bin-central
1. $n = 4$ için: $256/9 \approx 28.4 \le 70 \le 256$.
2. $\binom{9}{k+1}/\binom{9}{k} = (9 - k)/(k + 1)$ oranı $k < 4$ için 1'den büyük, $k = 4$ için 1'e eşittir. Yani en büyük elemanlar $\binom{9}{4} = \binom{9}{5} = 126$'dır.
3. $\binom{8}{4} = 4^4 \cdot \frac12 \cdot \frac34 \cdot \frac56 \cdot \frac78 = 256 \cdot \frac{105}{384} = 70$.
:::

::: answer chk:bin-paths
1. @eq:bin-paths-count ile $\binom{3 + 3}{3} = 20$.
2. Burada $t = 2$, yani $\sigma(3, 0) = (0 - 2, 3 + 2) = (-2, 5)$.
3. $\frac{5 - 3}{5 + 3}\binom{8}{5} = \frac{2}{8} \cdot 56 = 14$.
:::

::: answer chk:bin-mod-p
1. İkili yazılışta 37'nin son basamağı 1, 100'ün son basamağı 0'dır. Bu yüzden $p = 2$ için Lucas teoremine göre $\binom{100}{37}$ çifttir.
2. İkili yazılışta $31 = 11111$'dir, bu yüzden 31. satırda tek sayı olan $2^5 = 32$ eleman vardır: hepsi. $32 = 100000$, bu yüzden 32. satırda tek sayı olan $2^1 = 2$ eleman vardır, uçlarda.
3. $14 = 112_3$ ve $5 = 012_3$, bu yüzden $\binom{14}{5} \equiv \binom{1}{0}\binom{1}{1}\binom{2}{2} = 1 \pmod{3}$. Gerçekten de $\binom{14}{5} = 2002 = 3 \cdot 667 + 1$.
:::

## Alıştırmalar

::: solution exr:bin-evaluate-sums
1. @cor:bin-row-sum ile $2^9 = 512$.
2. @thm:hockey-stick ile $\binom{11}{3} = 165$.
3. @eq:bin-first-moment ile $6 \cdot 2^5 = 192$.
4. @prop:bin-expansion ile $x = 3$ için $(1 + 3)^5 = 1024$.
5. @prop:bin-partial-alternating ile $(-1)^4\binom{9}{4} = 126$. Kontrol: $1 - 10 + 45 - 120 + 210 = 126$.
:::

::: solution exr:bin-row-small
1. Satırlar şöyledir: $1$; $1, 1$; $1, 2, 1$; $1, 3, 3, 1$; $1, 4, 6, 4, 1$; $1, 5, 10, 10, 5, 1$; $1, 6, 15, 20, 15, 6, 1$; $1, 7, 21, 35, 35, 21, 7, 1$; $1, 8, 28, 56, 70, 56, 28, 8, 1$.
2. 8\. satır her iki uçtan aynı okunur. Toplamı $2 (1 + 8 + 28 + 56) + 70 = 256$'dır. Alterne toplamı $2 (1 - 8 + 28 - 56) + 70 = 0$'dır. 4. satırın karelerinin toplamı $1 + 16 + 36 + 16 + 1 = 70 = \binom{8}{4}$'tür.
3. 7\. satırın en büyük iki elemanı $\binom{7}{3} = \binom{7}{4} = 35$'tir ve $k = 3 = (7 - 1)/2$ ile $k = 4$ yerlerindedir. 8. satırın en büyük elemanı tektir: ortadaki $\binom{8}{4} = 70$.
:::

::: solution exr:bin-lucas-small
1. $\binom{12}{k}$, ancak ve ancak $k$'nin ikili yazılışındaki 1 basamakları $1100$'ün 1 basamaklarının bulunduğu yerlerdeyse tek sayıdır, yani $k \in \{0, 4, 8, 12\}$. Bu elemanlar $1, 495, 495, 1$'dir.
2. $20 = 202_3$ ve $7 = 021_3$. 7'nin ortadaki basamağı 2, 20'ninki 0'dır, bu yüzden $\binom{20}{7} \equiv 0 \pmod{3}$.
3. $30 = 110_5$ ve $12 = 022_5$. 12'nin ortadaki basamağı 2'dir ve 30'un aynı yerdeki basamağı olan 1'den büyüktür, bu yüzden $\binom{30}{12} \equiv 0 \pmod{5}$. Gerçekten de $86\,493\,225$ sayısı 5 ile biter.
:::

::: solution exr:bin-vandermonde-two-ways
1. @prop:bin-expansion ile $(1+x)^m (1+x)^n = \bigl(\sum_i \binom{m}{i} x^i\bigr)\bigl(\sum_l \binom{n}{l} x^l\bigr)$. Bu çarpımda $x^k$'nin katsayısı, $i + l = k$ olan $(i, l)$ ikililerini toplar, yani $\sum_j \binom{m}{j}\binom{n}{k-j}$ olur. $(1 + x)^{m+n}$ ifadesinde $x^k$'nin katsayısı $\binom{m+n}{k}$'dir. Eşit iki polinomun katsayıları eşittir.
2. İki taraf da $(0, 0)$ noktasından $(k, m + n - k)$ noktasına giden kafes yollarını sayar. Böyle her yol, $m$ adım sonra $x + y = m$ doğrusunu tek bir $(j, m - j)$ noktasında keser. Oraya $\binom{m}{j}$ yolla varır, sonra $k - j$ tanesi E olan $n$ adım daha atar, bunu $\binom{n}{k-j}$ yolla yapar. Yolların toplam sayısı $\binom{m+n}{k}$'dir.
3. Simetriden $\binom{n}{j} = \binom{n}{n-j}$, bu yüzden toplam $\sum_j \binom{m}{j}\binom{n}{n-j} = \binom{m+n}{n} = \binom{m+n}{m}$ olur; bu da @thm:vandermonde ile $k = n$ için elde edilir.
:::

::: solution exr:bin-sum-squares
1. $(0, 0)$ noktasından $(n, n)$ noktasına giden her yol, $n$ adım sonra $x + y = n$ doğrusunu tek bir $(j, n - j)$ noktasında keser. $(0, 0)$ noktasından $(j, n - j)$ noktasına $\binom{n}{j}$ yol, oradan $(n, n)$ noktasına $\binom{n}{n - j} = \binom{n}{j}$ yol vardır. Yani $\binom{2n}{n} = \sum_j \binom{n}{j}^2$.
2. $S = \sum_j j \binom{n}{j}^2$ olsun. $j$ yerine $n - j$ yazın: simetriden $S = \sum_j (n - j)\binom{n}{j}^2$. İki biçimi toplayın: $2S = n \sum_j \binom{n}{j}^2 = n \binom{2n}{n}$.
:::

::: solution exr:bin-absorption
1. $\frac{1}{k+1}\binom{n}{k} = \frac{n!}{(k+1)!\,(n-k)!} = \frac{1}{n+1} \cdot \frac{(n+1)!}{(k+1)!\,(n-k)!} = \frac{1}{n+1}\binom{n+1}{k+1}$.
2. Madde 1'i $k$ üzerinden toplayın: $\frac{1}{n+1}\sum_{k=0}^{n}\binom{n+1}{k+1} = \frac{1}{n+1}\bigl(2^{n+1} - \binom{n+1}{0}\bigr) = \frac{2^{n+1} - 1}{n+1}$.
3. $\int_0^1 (1+x)^n \, dx = \frac{2^{n+1} - 1}{n + 1}$ ve $\int_0^1 \sum_k \binom{n}{k} x^k \, dx = \sum_k \binom{n}{k}\frac{1}{k+1}$.
:::

::: solution exr:bin-hockey-algebra
1. $n = k$ için iki taraf da 1'dir. Özdeşlik $n$ için doğruysa, Pascal kuralıyla $\sum_{j=k}^{n+1}\binom{j}{k} = \binom{n+1}{k+1} + \binom{n+1}{k} = \binom{n+2}{k+1}$ olur.
2. Simetriden $\binom{n+j}{j} = \binom{n+j}{n}$, bu yüzden toplam $\sum_{i=n}^{n+k}\binom{i}{n} = \binom{n+k+1}{n+1} = \binom{n+k+1}{k}$ olur; bu, birinci hokey sopası ve simetriyle elde edilir. Üçgende bu toplam öbür köşegen boyunca, sol kenardaki $\binom{n}{0}$ elemanından başlayıp $\binom{n+k+1}{k}$ elemanının sağ üstünde biter; birinci sopanın ayna görüntüsüdür.
3. $j(j+1)(j+2) = 6\binom{j+2}{3}$, bu yüzden toplam $6\sum_{i=3}^{n+2}\binom{i}{3} = 6\binom{n+3}{4} = \frac{n(n+1)(n+2)(n+3)}{4}$ olur.
:::

::: solution exr:bin-even-subsets
1. $[n]$ kümesinin eleman sayısı çift olan bir $S$ alt kümesini, $[n-1]$ kümesinin bir alt kümesi olan $S \setminus \{n\}$ kümesine gönderin. Ters fonksiyon, $T \subseteq [n-1]$ kümesini, $\lvert T \rvert$ çiftse $T$'ye, tekse $T \cup \{n\}$'ye götürür. Yani eleman sayısı çift olan $2^{n-1}$ alt küme vardır ve sayıları $\sum_j \binom{n}{2j}$ toplamıdır.
2. $i^{2j} = (-1)^j$ ve $i^{2j+1} = (-1)^j i$ olduğundan, $(1 + i)^n = \sum_k \binom{n}{k} i^k$ ifadesinin gerçek kısmı $\binom{n}{0} - \binom{n}{2} + \binom{n}{4} - \dots$ olur. Şimdi $(1+i)^2 = 2i$, yani $(1+i)^4 = -4$ ve $(1+i)^8 = 16$. Kontrol: $1 - 6 + 1 = -4$ ve $1 - 28 + 70 - 28 + 1 = 16$.
:::

::: solution exr:bin-chains
1. Bir maksimal zincir her adımda bir eleman ekler. İlk adımda $n$, sonrakinde $n - 1$ seçenek vardır ve böyle sürer; çarpma ilkesine göre $n!$ zincir vardır. Zincir, elemanları eklenme sırasıyla sıralayan permütasyona karşılık gelir.
2. $S$ üzerinden geçen bir zincir önce $S$'nin $k$ elemanını $k!$ sıradan birinde, sonra öbür $n - k$ elemanı $(n-k)!$ sıradan birinde ekler.
3. $n!$ zincirin her birinin üzerinde $k$ elemanlı tek bir alt küme vardır. $\binom{n}{k}$ tane $k$ elemanlı alt kümenin her biri $k!\,(n-k)!$ zincir üzerindedir. Yani $n! = \binom{n}{k}\,k!\,(n-k)!$.
:::

::: solution exr:bin-catalan-paths
1. Kelimeler EEENNN, EENENN, EENNEN, ENEENN ve ENENEN'dir. @cor:bin-paths-below ile $\frac{1}{4}\binom{6}{3} = 5$ bulunur.
2. $\frac{5 - 3 + 1}{6}\binom{8}{3} = \frac{3}{6} \cdot 56 = 28$.
3. @prop:bin-unimodal ile $k = n$ için $\binom{2n}{n+1} = \frac{n}{n+1}\binom{2n}{n}$, bu yüzden $\binom{2n}{n} - \binom{2n}{n+1} = \frac{1}{n+1}\binom{2n}{n}$. İki tam sayının farkı tam sayıdır.
:::

::: solution exr:bin-odd-entries
1. İkili yazılışta $13 = 1101$'dir, bu yüzden $k$ yalnızca 8, 4 ve 1 değerli yerleri kullanabilir: $k \in \{0, 1, 4, 5, 8, 9, 12, 13\}$, yani sekiz değer, $2^3$.
2. @cor:bin-odd-entries gereğince $n + 1$ elemanın hepsi ancak ve ancak $2^{s(n)} = n + 1$ ise tek sayıdır. $n \ge 1$ sayısının ikili yazılışında $b$ basamak olsun, yani $2^{b-1} \le n < 2^b$ ve $s(n) \le b$. $2^{s(n)} = n + 1 > 2^{b-1}$ ise $s(n) = b$ olur: bütün basamaklar 1'dir ve $n = 2^b - 1$. Tersine, $n = 2^b - 1$ için $s(n) = b$ ve $2^b = n + 1$. $n = 0 = 2^0 - 1$ durumu da sağlanır.
3. @prop:pascal-mod-2 içindeki madde 3 ile $j$ üzerinden tümevarım: $2^j$ ile $2^{j+1} - 1$ arasındaki satırlar, 0 ile $2^j - 1$ arasındaki satırların iki kopyasını içerir, bu yüzden sayı $3^j$'den $3^{j+1}$'e üç katına çıkar. Bu satırlarda toplam $2^j(2^j + 1)/2$ eleman vardır, bu yüzden tek sayı olan elemanların oranı $2 \cdot 3^j / (2^j (2^j + 1))$ olur; bu oran $2 (3/4)^j$'den küçüktür ve 0'a yakınsar.
:::

::: solution exr:bin-pascal-image
`examples/D1/binomial` içindeki `Art` fonksiyonu üçgeni `#` ve `.` ile yazdırır ve testi, 0 ile 7 arasındaki satırları 2 modülünde yazdırır.

1. $p = 2$ için resim, @fig:sierpinski-pascal içindeki resimdir.
2. $p = 3$ için 0 ile 8 arasındaki satırlar, 0 ile 2 arasındaki satırların altı kopyasını üç düzeyde içerir: üstte bir kopya, altında iki, en altta üç kopya, aralarında boş üçgenler. 0 ile 26 arasındaki satırlar, 0 ile 8 arasındaki satırların altı kopyasını aynı düzende içerir ve böyle sürer. Lucas teoremine göre ancak ve ancak $k$'nin 3 tabanındaki her basamağı $n$'nin aynı yerdeki basamağından büyük değilse $\binom{n}{k} \not\equiv 0$ olur. $a \in \{0, 1, 2\}$ ve $r < 3^j$ için $3^j a + r$ satırları, baştaki basamak için $\binom{a}{b}$ çarpanını alır, yani üstteki $3^j$ satırı $a + 1$ kez tekrarlar.
3. Sayılar 6, 36, 216, 1296'dır, yani formül $6^j$'dir. İspat: Lucas teoremine göre, $n < 3^j$ ve $\binom{n}{k} \not\equiv 0$ olan $(n, k)$ ikilileri, basamakları $j$ yerin her birinde $k_i \le n_i$ koşulunu sağlayanlardır. Her yerde $k_i \le n_i \le 2$ olan $1 + 2 + 3 = 6$ tane $(n_i, k_i)$ ikilisi vardır ve yerler birbirinden bağımsızdır, yani böyle $6^j$ ikili vardır.
:::

::: solution exr:bin-lean
```lean
import Mathlib

open Finset

theorem vandermonde (m n k : ℕ) :
    (m + n).choose k = ∑ ij ∈ antidiagonal k, m.choose ij.1 * n.choose ij.2 :=
  Nat.add_choose_eq m n k

theorem four_pow_le (n : ℕ) (hn : 0 < n) : 4 ^ n ≤ 2 * n * (2 * n).choose n := by
  rw [← Nat.centralBinom_eq_two_mul_choose]
  exact Nat.four_pow_le_two_mul_self_mul_centralBinom n hn
```
3. Madde 2'deki sınır $\binom{2n}{n} \ge 4^n/(2n)$ olduğunu söyler. $2n < 2n + 1$ olduğundan bu, $4^n/(2n + 1)$ sınırından daha güçlüdür. @exr:bin-central-sharp içindeki sınır daha da güçlüdür.
:::

::: solution exr:bin-ballot
1. $i$ oydan sonra yol $(x, y)$ noktasındadır; $x$ oy $A$ için, $y$ oy $B$ içindir. $A$ hiçbir zaman geride değilse her noktada $y \le x$ olur, yani $y < x + 1$; koordinatlar tam sayı olduğundan bu, hiçbir noktanın $y = x + 1$ doğrusu üzerinde ya da üstünde olmaması demektir. Doğrunun üstüne çıkan bir yol ona değmek zorundadır, çünkü $y - x$ her adımda 1 değişir.
2. $b \le a$ olduğundan $(0, 0)$ ve $(a, b)$ noktaları $y = x + 1$ doğrusunun altındadır. $(0, 0)$ noktasının ayna görüntüsü $(-1, 1)$'dir. @thm:reflection-principle ve @eq:bin-paths-count ile doğruya değen yolların sayısı $\binom{a+b}{a+1}$ olur, yani iyi yolların sayısı $\binom{a+b}{a} - \binom{a+b}{a+1} = \bigl(1 - \frac{b}{a+1}\bigr)\binom{a+b}{a} = \frac{a - b + 1}{a+1}\binom{a+b}{a}$'dır.
3. $A$'nın kesin olarak önde olduğu bir sıra $A$ için bir oyla başlar. Bu oyu çıkarın. Yeni sayımdaki $x$ ve $y$ oyları için, $i$ oydan sonra $A$'nın eski sayımdaki oyu $x + 1 > y$'dir; yani $x \ge y$. Geri kalan, $A$'nın hiçbir zaman geride olmadığı, $a - 1$ ve $b$ oylu bir sıradır ve bu fonksiyon birebir örtendir. $a - 1 \ge b$ ile madde 2'den sayı $\frac{a - b}{a}\binom{a+b-1}{a-1} = \frac{a - b}{a} \cdot \frac{a}{a+b}\binom{a+b}{a} = \frac{a-b}{a+b}\binom{a+b}{a}$ olur.
4. $\frac{6 - 4 + 1}{7} = \frac{3}{7}$, yani 210 sıranın 90'ı.
:::

::: solution exr:bin-central-sharp
1. $P_n^2 = \prod_k \frac{(2k-1)^2}{(2k)^2} < \prod_k \frac{(2k-1)^2}{(2k-1)(2k+1)} = \prod_k \frac{2k-1}{2k+1} = \frac{1}{3} \cdot \frac{3}{5} \cdots \frac{2n-1}{2n+1} = \frac{1}{2n+1}$.
2. $P_n^2 = \frac14 \prod_{k=2}^{n} \frac{(2k-1)^2}{(2k)^2} \ge \frac14 \prod_{k=2}^{n} \frac{(2k-2)\,2k}{(2k)^2} = \frac14 \prod_{k=2}^{n} \frac{2k-2}{2k} = \frac14 \cdot \frac{2}{2n} = \frac{1}{4n}$; burada çarpım sadeleşir. $n = 1$ için eşitlik vardır.
3. Karekök alın ve $4^n$ ile çarpın. $n = 10$ için: $165\,794 \le 184\,756 \le 228\,818$.
4. Olasılık $P_n \le 1/\sqrt{2n+1}$'dir ve 0'a yakınsar. Ayrıca $P_n \ge 1/(2\sqrt{n})$ ve $\frac{1/(2\sqrt{n})}{1/n^{0.6}} = n^{0.1}/2$ sınırsız büyür, bu yüzden $P_n$ sonunda $1/n^{0.6}$'dan büyük olur.
:::

::: solution exr:bin-primes-product
1. $m + 1 < p \le 2m + 1$ olan her $p$ asalı $(2m+1)!$ sayısını böler ama $m!$ ya da $(m+1)!$ içindeki çarpanların hiçbirini bölmez, bu yüzden Kısım 4'teki gibi $\binom{2m+1}{m} = \frac{(2m+1)!}{m!\,(m+1)!}$ sayısını böler. O zaman bu farklı asalların çarpımı da onu böler (F1 Bölüm 9).
2. $\binom{2m+1}{m} = \binom{2m+1}{m+1}$ ve ikisi de toplamı $2^{2m+1}$ olan $2m + 1$. satırın elemanlarıdır. Yani $2\binom{2m+1}{m} \le 2^{2m+1}$.
3. $x = 1$ ve $x = 2$ için: $1 < 4$ ve $2 < 16$. $x \ge 4$ çift ise $x$ asal değildir, bu yüzden $\Pi(x) = \Pi(x - 1) < 4^{x-1} < 4^x$. $x = 2m + 1 \ge 3$ tek sayı ise, $x$'e kadar olan asallar, $m + 1$'e kadar olanlar ile $(m + 1, 2m + 1]$ aralığındakilerdir. Yani $m + 1 < x$ için tümevarım hipoteziyle $\Pi(x) \le \Pi(m+1)\binom{2m+1}{m} < 4^{m+1} \cdot 4^m = 4^x$.
4. $N$, $(x/2, x]$ aralığındaki asalların sayısı olsun. Her biri $x/2$'den büyüktür ve çarpımları en çok $\Pi(x) < 4^x$'tir. Yani $(x/2)^N < 4^x$, yani $N \log_2(x/2) < 2x$.
:::

::: solution exr:bin-lucas
1. $n = \sum_i n_i p^i$ yazın. O zaman $(1 + x)^n = \prod_i \bigl((1+x)^{p^i}\bigr)^{n_i}$ olur ve @prop:bin-prime-row ile her $(1+x)^{p^i}$, $1 + x^{p^i}$ ile denktir. Çarpımlar denklikleri korur.
2. @prop:bin-expansion ile $(1 + x^{p^i})^{n_i} = \sum_{c_i=0}^{n_i}\binom{n_i}{c_i} x^{c_i p^i}$. $i$ üzerinden çarpımı açmak her çarpandan bir $c_i$ terimi seçer ve $\prod_i \binom{n_i}{c_i} x^{c_i p^i}$ verir.
3. $(c_0, \dots, c_r)$ teriminin $x^e$ çarpanı vardır, $e = \sum_i c_i p^i$. $0 \le c_i \le p - 1$ olduğundan $c_i$ sayıları $e$'nin $p$ tabanındaki basamaklarıdır. $p$ tabanında farklı basamakları olan iki sayı, $p$ tabanındaki yazılışın tekliği gereği farklıdır.
4. Madde 3 gereğince sağ tarafta $x^k$'nin katsayısı en çok bir seçimden gelir: bütün $i$ için $c_i = k_i$ olan seçimden. Bu seçim, bütün $i$ için $k_i \le n_i$ olduğunda vardır ve katsayısı $\prod_i \binom{n_i}{k_i}$'dir. Sol tarafta katsayı $\binom{n}{k}$'dir, yani ikisi $p$ modülünde denktir. Bazı $k_i > n_i$ ise hiçbir terim $x^k$ vermez, bu yüzden $\binom{n}{k} \equiv 0$ olur; $\binom{n_i}{k_i} = 0$ olduğundan bu, formülle uyumludur.
5. $pn$'nin $p$ tabanındaki basamakları, $n$'nin basamaklarının ardına 0 gelmesiyle oluşur; $pk$ için de aynısı geçerlidir. Lucas teoremi $\binom{pn}{pk} \equiv \binom{0}{0}\prod_i\binom{n_i}{k_i} \equiv \binom{n}{k} \pmod{p}$ verir.
:::
