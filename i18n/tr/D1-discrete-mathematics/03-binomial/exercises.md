---
title: Alıştırmalar
source: content/D1-discrete-mathematics/03-binomial/exercises.md
source_hash: "18f8a860"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:bin-evaluate-sums {level=1}
Her toplamı terimleri tek tek toplamadan hesaplayın.

1. $\binom{9}{0} + \binom{9}{1} + \dots + \binom{9}{9}$.
2. $\binom{2}{2} + \binom{3}{2} + \dots + \binom{10}{2}$.
3. $\sum_{k=0}^{6} k \binom{6}{k}$.
4. $\sum_{k=0}^{5} 3^k \binom{5}{k}$.
5. $\binom{10}{0} - \binom{10}{1} + \binom{10}{2} - \binom{10}{3} + \binom{10}{4}$.
:::

::: exercise exr:bin-row-small {level=1}
1. Pascal üçgeninin 0 ile 8 arasındaki satırlarını yazın.
2. 8\. satırda simetriyi, $2^8$ olan satır toplamını, 0 olan alterne toplamı ve @eq:bin-sum-squares denklemini kontrol edin.
3. 7\. satırın en büyük iki elemanını ve 8. satırın en büyük elemanını bulun ve @prop:bin-unimodal ile karşılaştırın.
:::

::: exercise exr:bin-lucas-small {level=1}
1. 12\. satırın hangi elemanları tek sayıdır? (İkili yazılışta $12 = 1100$.)
2. $\binom{20}{7}$ sayısını 3 modülünde Lucas teoremiyle bulun.
3. $\binom{30}{12}$ sayısını 5 modülünde Lucas teoremiyle bulun ve $\binom{30}{12} = 86\,493\,225$ ile kontrol edin.
:::

::: exercise exr:bin-vandermonde-two-ways {level=2}
1. @eq:bin-vandermonde Vandermonde özdeşliğini cebirle ispatlayın: $(1 + x)^m (1 + x)^n = (1 + x)^{m+n}$ eşitliğinin iki tarafını @prop:bin-expansion ile açın ve $x^k$'nin katsayılarını karşılaştırın.
2. Onu üçüncü kez, @ex:bin-paths-midline içindeki gibi kafes yollarıyla ispatlayın: iki taraf da hangi kümeyi sayar?
3. Özdeşliği kullanarak $\sum_{j} \binom{m}{j}\binom{n}{j} = \binom{m+n}{m}$ olduğunu gösterin.
:::

::: exercise exr:bin-sum-squares {level=2}
1. @eq:bin-sum-squares eşitliğini, yani $\sum_{j=0}^{n} \binom{n}{j}^2 = \binom{2n}{n}$ eşitliğini kafes yollarıyla ispatlayın: $(0, 0)$ noktasından $(n, n)$ noktasına giden yolları, $x + y = n$ doğrusunu kestikleri noktaya göre sınıflayın.
2. $\sum_{j} j \binom{n}{j}^2 = \frac{n}{2}\binom{2n}{n}$ olduğunu gösterin. (İpucu: $j \mapsto n - j$ simetrisini kullanın.)
:::

::: exercise exr:bin-absorption {level=2}
1. $0 \le k \le n$ için $\frac{1}{k+1}\binom{n}{k} = \frac{1}{n+1}\binom{n+1}{k+1}$ eşitliğini ispatlayın.
2. Buradan $\sum_{k=0}^{n} \frac{1}{k+1}\binom{n}{k} = \frac{2^{n+1} - 1}{n+1}$ sonucunu çıkarın.
3. Madde 2'nin sonucunu @eq:bin-expansion eşitliğini 0'dan 1'e integre ederek yeniden ispatlayın.
:::

::: exercise exr:bin-hockey-algebra {level=2}
1. @thm:hockey-stick teoremini $n$ üzerinden tümevarımla, Pascal kuralını kullanarak ispatlayın.
2. İkinci hokey sopasını, $\sum_{j=0}^{k} \binom{n + j}{j} = \binom{n + k + 1}{k}$, birincisinden ve simetriden ispatlayın. Pascal üçgeninde nerede durur?
3. Hokey sopasını kullanarak $\sum_{j=1}^{n} j(j+1)(j+2)$ toplamını bulun.
:::

::: exercise exr:bin-even-subsets {level=2}
1. $n \ge 1$ için $\binom{n}{0} + \binom{n}{2} + \binom{n}{4} + \dots = 2^{n-1}$ olduğunu, $[n]$ kümesinin eleman sayısı çift olan alt kümeleri ile $[n - 1]$ kümesinin bütün alt kümeleri arasında birebir örten bir fonksiyonla gösterin.
2. $n \ge 1$ olsun. @eq:bin-expansion eşitliğinde $x = i$ koyun; burada $i$, $i^2 = -1$ olan bir sayıdır. $n = 4$ ve $n = 8$ için $\binom{n}{0} - \binom{n}{2} + \binom{n}{4} - \dots$ değerini bulun.
:::

::: exercise exr:bin-chains {level=2}
$[n]$ kümesinin alt kümelerinden oluşan bir maksimal zincir, $\lvert S_i \rvert = i$ olan $\varnothing = S_0 \subset S_1 \subset \dots \subset S_n = [n]$ dizisidir. @fig:subset-layers içindeki resimde bu, alt köşeden üst köşeye ayrıtlar boyunca giden bir yoldur.

1. $[n]$ kümesinin $n!$ tane maksimal zinciri olduğunu gösterin.
2. $S$, $[n]$ kümesinin $k$ elemanlı bir alt kümesi olsun. $S$'den tam olarak $k!\,(n-k)!$ tane maksimal zincirin geçtiğini gösterin.
3. (maksimal zincir, üzerindeki $k$ elemanlı alt küme) ikililerini iki yoldan sayarak @eq:bin-factorial-formula eşitliğini bir kez daha çıkarın.
:::

::: exercise exr:bin-catalan-paths {level=2}
1. $(0, 0)$ noktasından $(3, 3)$ noktasına giden ve köşegenin üstüne hiç çıkmayan beş kafes yolunu çizin ve $m = n = 3$ için @cor:bin-paths-below sonucunu kontrol edin.
2. $(0, 0)$ noktasından $(5, 3)$ noktasına giden ve köşegenin üstüne hiç çıkmayan yolları sayın.
3. $\frac{1}{n+1}\binom{2n}{n} = \binom{2n}{n} - \binom{2n}{n+1}$ olduğunu, böylece Catalan sayılarının tam sayı olduğunu gösterin.
:::

::: exercise exr:bin-odd-entries {level=2}
1. $p = 2$ için Lucas teoremini kullanarak $\binom{13}{k}$ değerini tek sayı yapan $k$ değerlerini listeleyin.
2. $n$. satırın bütün elemanlarının ancak ve ancak bir $j \ge 0$ için $n = 2^j - 1$ ise tek sayı olduğunu gösterin.
3. 0 ile $2^j - 1$ arasındaki satırların birlikte tek sayı olan $3^j$ eleman içerdiğini gösterin. Bu satırların bütün elemanlarının hangi oranı tek sayıdır ve $j$ büyüdükçe bu orana ne olur?
:::

::: exercise exr:bin-pascal-image {level=2 compute=true}
Pascal üçgeninin 0 ile $N - 1$ arasındaki satırlarını $p$ modülünde yazdıran bir program yazın. $p$ ile bölünmeyen bir eleman için koyu, bölünen bir eleman için açık bir işaret kullanın. `examples/D1/binomial` içindeki `PascalMod` gibi yalnızca $p$ modülünde toplamalar kullanın.

1. $p = 2$ ve $N = 64$ için üçgeni çizin ve @fig:sierpinski-pascal ile karşılaştırın.
2. $p = 3$ ve $N = 81$ için çizin. Örüntüyü anlatın ve Lucas teoremiyle açıklayın.
3. 0 ile $3^j - 1$ arasındaki satırlarda 3 ile bölünmeyen elemanları $j = 1, 2, 3, 4$ için sayın. Bir formül tahmin edin ve ispatlayın.
:::

::: exercise exr:bin-lean {level=2 lean=true}
Mathlib ile Lean'de `Nat.choose n k`, $\binom{n}{k}$ sayısıdır ve `Nat.centralBinom n`, $\binom{2n}{n}$ sayısıdır. `Nat.add_choose_eq` teoremi, `(m + n).choose k = ∑ ij ∈ Finset.antidiagonal k, m.choose ij.1 * n.choose ij.2` olduğunu söyler. Burada toplam, `i + j = k` olan `(i, j)` ikilileri üzerinden alınır. `Nat.four_pow_le_two_mul_self_mul_centralBinom` teoremi, `0 < n` için `4 ^ n ≤ 2 * n * n.centralBinom` olduğunu söyler.

1. @thm:vandermonde teoremini Lean'de karşıköşegen toplamıyla ifade edin ve ispatlayın.
2. $n > 0$ için $4^n \le 2n \binom{2n}{n}$ sınırını `(2 * n).choose n` ile ifade edin ve ispatlayın. (`Nat.centralBinom_eq_two_mul_choose` lemması, `n.centralBinom = (2 * n).choose n` olduğunu söyler.)
3. Madde 2'deki sınır, @prop:central-binomial-bounds önermesindeki alt sınırdan daha mı güçlü, daha mı zayıf?
:::

::: lean exr:bin-lean
:::

::: exercise exr:bin-ballot {level=3 source=feller1968}
$a \ge b \ge 0$ olsun. Bu alıştırmada $A$ hiçbir zaman geride olmamalı, ama $B$ ile berabere olabilir.

1. $A$'nın hiçbir zaman geride olmadığı sayım sıralarının, $(0, 0)$ noktasından $(a, b)$ noktasına giden ve $y = x + 1$ doğrusuna hiç değmeyen kafes yolları olduğunu gösterin.
2. Yansıma ilkesini kullanarak böyle $\frac{a - b + 1}{a + 1}\binom{a + b}{a}$ sıra olduğunu gösterin.
3. Her oydan sonra $A$'nın kesin olarak önde olduğu sıraların, $a - 1$ ve $b$ oy için $A$'nın hiçbir zaman geride olmadığı sıralarla eşleştiğini gösterin. Bunu kullanarak @thm:ballot teoremini madde 2'den yeniden ispatlayın.
4. Baştaki seçimde, 6 oya karşı 4 oyda, $A$'nın hiçbir zaman geride olmama olasılığını bulun.
:::

::: exercise exr:bin-central-sharp {level=3}
$P_n = \prod_{k=1}^{n} \frac{2k - 1}{2k}$ olsun; böylece @eq:bin-central-product gereğince $\binom{2n}{n} = 4^n P_n$ olur.

1. $(2k - 1)(2k + 1) < (2k)^2$ eşitsizliğini kullanarak $P_n^2 < \prod_{k=1}^{n} \frac{2k-1}{2k+1} = \frac{1}{2n+1}$ olduğunu gösterin.
2. $k \ge 2$ için $(2k - 2)\,2k < (2k - 1)^2$ eşitsizliğini kullanarak $n \ge 1$ için $P_n^2 \ge \frac{1}{4n}$ olduğunu gösterin.
3. $n \ge 1$ için $\frac{4^n}{2\sqrt{n}} \le \binom{2n}{n} \le \frac{4^n}{\sqrt{2n + 1}}$ sonucunu çıkarın ve $n = 10$ için kontrol edin.
4. Hilesiz bir paranın $2n$ atışında tam olarak $n$ tura gelme olasılığının $n$ büyüdükçe 0'a yakınsadığını, ama bunu $1/n^{0.6}$'dan daha yavaş yaptığını gösterin.
:::

::: exercise exr:bin-primes-product {level=3}
$x \ge 1$ için $\Pi(x)$, $p \le x$ olan bütün asalların çarpımı olsun; $\Pi(1) = 1$ alın.

1. $m + 1 < p \le 2m + 1$ olan $p$ asallarının çarpımının $\binom{2m+1}{m}$ sayısını böldüğünü gösterin.
2. $\binom{2m+1}{m} \le 4^m$ olduğunu gösterin. (İpucu: bu sayı $2m + 1$. satırda iki kez görünür.)
3. Her $x \ge 1$ tam sayısı için $\Pi(x) < 4^x$ olduğunu $x$ üzerinden güçlü tümevarımla ispatlayın. (İpucu: tek $x = 2m + 1$ için asalları $m + 1$'de ayırın; çift $x \ge 4$ için $x$'in asal olmadığına dikkat edin.)
4. $x \ge 4$ için $x/2 < p \le x$ olan $p$ asallarının sayısının $2x/\log_2 (x/2)$ sayısından az olduğu sonucunu çıkarın.
:::

::: exercise exr:bin-lucas {level=4 source=lucas1878}
Bu alıştırma Lucas'ın @thm:lucas teoremini ispatlar. $p$ bir asal olsun ve $n$ ile $k$ sayılarının $p$ tabanındaki basamakları $n_0, \dots, n_r$ ve $k_0, \dots, k_r$ olsun.

1. @prop:bin-prime-row önermesini kullanarak şunu gösterin:
$$ (1 + x)^n \equiv \prod_{i=0}^{r} \bigl(1 + x^{p^i}\bigr)^{n_i} \pmod{p} . $$
2. Çarpımın her çarpanını @prop:bin-expansion ile açın. Açılmış çarpımın her teriminin, her $i$ için $0 \le c_i \le n_i$ olmak üzere $\prod_i \binom{n_i}{c_i} x^{c_i p^i}$ biçiminde olduğunu gösterin.
3. $(c_0, \dots, c_r)$ için iki farklı seçimin $x$'in farklı kuvvetlerini verdiğini gösterin. (İpucu: her $c_i \le n_i \le p - 1$ olduğundan $\sum_i c_i p^i$, $p$ tabanında yazılmış bir sayıdır ve bir sayının $p$ tabanındaki basamakları tek biçimde belirlidir.)
4. İki taraftaki $x^k$ katsayılarını karşılaştırın ve teoremi ispatlayın. Bir $k_i > n_i$ olduğunda ne olur?
5. Teoremi kullanarak her $n, k \ge 0$ için $\binom{pn}{pk} \equiv \binom{n}{k} \pmod{p}$ olduğunu gösterin.
:::

## Konuşalım

- Bu bölümdeki, hem sayarak hem cebirle ispatladığınız bir özdeşlik seçin. Özdeşlikten şüphe eden bir arkadaşınıza hangi ispatı gösterirsiniz ve neden?
- $\binom{2n}{n} \le 4^n$ sınırı, $2n$. satırın bir eleman dışında hepsini atar ve yine de doğru olan 4 tabanını verir. Bu kadar kaba bir sınırın neden bu kadar yararlı olabildiğini tartışın.
- Bir gazete, bir seçimin kazananının bütün sayım boyunca önde olduğunu bildiriyor. Oy sayımı teoremiyle bunun ne zaman şaşırtıcı, ne zaman şaşırtıcı olmadığını tartışın.
- @fig:sierpinski-pascal içindeki resme ve @exr:bin-pascal-image alıştırmasındaki 3 modülündeki üçgene bakın. $p = 5$ için ne beklersiniz? Tahmininizi Lucas teoremiyle açıklayın, sonra kontrol edin.
- Pascal üçgeni Pascal'dan eskidir. Çin, Hindistan, İran ve Avrupa'daki tarihçesi hakkında bulabildiğinizi öğrenin ve notlarla karşılaştırın.
