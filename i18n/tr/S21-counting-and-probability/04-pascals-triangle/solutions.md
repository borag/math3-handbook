---
title: Çözümler
source: content/S21-counting-and-probability/04-pascals-triangle/solutions.md
source_hash: "69cadbd2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pas-rows
1. $\binom{6}{0} = 1$, $\binom{6}{1} = 6$, $\binom{6}{2} = \frac{6 \cdot 5}{2} = 15$, $\binom{6}{3} = \frac{6 \cdot 5 \cdot 4}{6} = 20$ ve simetri gereği 6. satır $1, 6, 15, 20, 15, 6, 1$ sayılarından oluşur.
2. $n$. satırın ikinci sayısı $\binom{n}{1} = n$'dir, bu yüzden bu satır 12. satırdır. İlk üç sayısı $1, 12, \binom{12}{2} = 66$'dır.
3. $2^9 = 512$.
4. 2\. ve 5. yerlerde, çünkü $\binom{7}{2} = \binom{7}{5} = 21$.
:::

::: answer chk:pas-rule
1. $\binom{12}{5} = 330 + 462 = 792$.
2. 11\. satır $1, 11, 55, 165, 330, 462, 462, 330, 165, 55, 11, 1$'dir.
3. Bo ile: $\binom{14}{5} = 2002$ takım. Bo olmadan: $\binom{14}{6} = 3003$ takım. Toplam $2002 + 3003 = 5005$'tir.
:::

::: answer chk:pas-paths
1. $\binom{6}{3} = 20$.
2. 4 tane R adımı ve 3 tane U adımı vardır, bu yüzden $(4, 3)$ noktasında biter.
3. $\binom{7}{5} = \binom{7}{2} = 21$. Izgarada $y = 1$ satırı $1, 2, 3, 4, 5, 6$, $y = 2$ satırı $1, 3, 6, 10, 15, 21$'dir.
4. $(0, 0)$'dan $(1, 3)$'e $\binom{4}{1} = 4$ yol vardır. $(1, 3)$'ten $(4, 4)$'e 3 tane R adımı ve 1 tane U adımı vardır, bu yüzden $\binom{4}{1} = 4$ yol vardır. Toplam $4 \cdot 4 = 16$ yol eder.
:::

::: answer chk:pas-patterns
1. Bu sayılar $\binom{3}{3}, \binom{4}{3}, \dots, \binom{7}{3}$ sayılarıdır, bu yüzden toplam $\binom{8}{4} = 70$ olur.
2. $\binom{1}{1} + \dots + \binom{30}{1} = \binom{31}{2} = \frac{31 \cdot 30}{2} = 465$.
3. $\binom{2}{2}$ teriminden $\binom{9}{2}$ terimine kadar toplam $\binom{10}{3} = 120$'dir. Eksik kısım $\binom{2}{2} + \binom{3}{2} + \binom{4}{2} = \binom{5}{3} = 10$'dur. Cevap $120 - 10 = 110$'dur.
4. $\binom{2}{0} + \binom{3}{1} + \binom{4}{2} + \binom{5}{3} = 1 + 3 + 6 + 10 = 20 = \binom{6}{3}$.
:::

## Alıştırmalar

::: solution exr:pas-rows-eight
Üçgenin 8. satırı $1, 8, 28, 56, 70, 56, 28, 8, 1$ sayılarından, 9. satırı $1, 9, 36, 84, 126, 126, 84, 36, 9, 1$ sayılarından oluşur.
:::

::: solution exr:pas-read
$\binom{7}{3} = 35$, $\binom{8}{2} = 28$, $\binom{9}{8} = 9$ ve $\binom{6}{6} = 1$.
:::

::: solution exr:pas-rule-use
Pascal kuralıyla $\binom{16}{7} = \binom{15}{6} + \binom{15}{7} = 5005 + 6435 = 11\,440$. Simetriyle $\binom{16}{9} = \binom{16}{7} = 11\,440$.
:::

::: solution exr:pas-small-grids
$(6, 1)$ noktasına $\binom{7}{6} = 7$ yol vardır: tek U adımı 7 yerden herhangi birinde olabilir. $(3, 4)$ noktasına $\binom{7}{3} = 35$ yol vardır.
:::

::: solution exr:pas-sum-rows
$2^{10} = 1024$ ve $2^{12} = 4096$.
:::

::: solution exr:pas-hockey-check
$1 + 5 + 15 + 35 = 56$ ve 56, 8. satırın 5. yerindedir. Dört sayı $\binom{4}{4}, \binom{5}{4}, \binom{6}{4}, \binom{7}{4}$ sayılarıdır. Bu, $k = 4$ ve $n = 7$ için @thm:pas-hockey teoremidir.
:::

::: solution exr:pas-through-point
Toplam $\binom{10}{6} = 210$ yol vardır. $(0, 0)$'dan $(3, 2)$'ye $\binom{5}{3} = 10$ yol vardır. $(3, 2)$'den $(6, 4)$'e 3 tane R adımı ve 2 tane U adımı vardır, bu yüzden $\binom{5}{3} = 10$ yol vardır. Böylece $(3, 2)$ noktasından geçen $10 \cdot 10 = 100$ yol vardır.
:::

::: solution exr:pas-avoid
Toplam $\binom{8}{4} = 70$ yol vardır. $(2, 2)$ noktasından geçen $\binom{4}{2} \cdot \binom{4}{2} = 36$ yol vardır. Böylece $(2, 2)$ noktasından geçmeyen $70 - 36 = 34$ yol vardır.
:::

::: solution exr:pas-find-n
$\frac{n (n - 1)}{2} = 45$ denkleminden $n (n - 1) = 90 = 10 \cdot 9$ olur, yani $n = 10$. Ayrıca $n (n - 1) = 156 = 13 \cdot 12$ olur, yani $n = 13$. Üçgende 45 ve 78, 10. ve 13. satırların 2. yerindedir.
:::

::: solution exr:pas-twice
Pascal kuralıyla $\binom{n}{k} = \binom{n - 1}{k - 1} + \binom{n - 1}{k}$. Kuralı her terime yeniden uygulayın. Buna izin vardır, çünkü $1 \le k - 1 \le n - 2$ ve $1 \le k \le n - 2$:
$$ \binom{n}{k} = \binom{n - 2}{k - 2} + \binom{n - 2}{k - 1} + \binom{n - 2}{k - 1} + \binom{n - 2}{k}. $$
$n = 6$ ve $k = 3$ için: $\binom{4}{1} + 2 \binom{4}{2} + \binom{4}{3} = 4 + 12 + 4 = 20 = \binom{6}{3}$.
:::

::: solution exr:pas-fifty
$1 + \dots + 50 = \binom{51}{2} = \frac{51 \cdot 50}{2} = 1275$. $k = 3$ ve $n = 10$ ile ikinci toplam $\binom{11}{4} = 330$'dur.
:::

::: solution exr:pas-space
Bir yol, üç yöndeki adımlar için iki X, iki Y ve iki Z harfinden oluşan 6 harfli bir dizgidir. @thm:pmn-repeats ile $\frac{6!}{2! \, 2! \, 2!} = \frac{720}{8} = 90$ yol vardır. Ayrıca X harflerinin yerlerini $\binom{6}{2} = 15$ yolla, sonra Y harflerinin yerlerini $\binom{4}{2} = 6$ yolla seçin: $15 \cdot 6 = 90$.
:::

::: hint exr:pas-oranges
Her katmandaki portakal sayısını bir binom katsayısı olarak yazın.
:::

::: solution exr:pas-oranges
$m = 1, \dots, 10$ için $m$. katmanda $\binom{m + 1}{2}$ portakal vardır. $k = 2$ ve $n = 11$ ile hokey sopası özdeşliğinden şu eşitlik elde edilir:
$$ \binom{2}{2} + \binom{3}{2} + \dots + \binom{11}{2} = \binom{12}{3} = \frac{12 \cdot 11 \cdot 10}{6} = 220. $$
:::

::: hint exr:pas-increase
@thm:cmb-formula teoremindeki iki kesri birbirine bölün. Sonra $n - k + 1$ ile $k$'yi karşılaştırın.
:::

::: solution exr:pas-increase
@thm:cmb-formula gereğince şu eşitlik geçerlidir:
$$ \frac{\binom{n}{k}}{\binom{n}{k - 1}} = \frac{n!}{k! \, (n - k)!} \cdot \frac{(k - 1)! \, (n - k + 1)!}{n!} = \frac{(n - k + 1)!}{(n - k)!} \cdot \frac{(k - 1)!}{k!} = \frac{n - k + 1}{k}. $$
Bölüm, $n - k + 1 > k$ olduğunda, yani $k < \frac{n + 1}{2}$ olduğunda 1'den büyüktür. O zaman $\binom{n}{k} > \binom{n}{k - 1}$ olur ve satır artar. $k > \frac{n + 1}{2}$ olduğunda bölüm 1'den küçüktür ve satır azalır. $n$ tek sayı ve $k = \frac{n + 1}{2}$ olduğunda ortadaki iki sayı eşittir.
:::

::: hint exr:pas-squares
\(b) maddesinde, (a) maddesindeki denklemleri $m = 2, \dots, n$ için toplayın ve $1^2 = 1$'i ayrıca ele alın.
:::

::: solution exr:pas-squares
(a) $2 \binom{m}{2} + \binom{m}{1} = m (m - 1) + m = m^2$.

(b) (a) maddesindeki denklemleri $m = 2, \dots, n$ için toplayın ve $1^2 = 1$'i ekleyin:
$$ 1^2 + 2^2 + \dots + n^2 = 1 + 2 \Bigl(\binom{2}{2} + \dots + \binom{n}{2}\Bigr) + \Bigl(\binom{2}{1} + \dots + \binom{n}{1}\Bigr). $$
Hokey sopası özdeşliğiyle ilk toplam $\binom{n + 1}{3}$ olur. Ayrıca $1 + \binom{2}{1} + \dots + \binom{n}{1} = \binom{n + 1}{2}$ olur. Böylece toplam $2 \binom{n + 1}{3} + \binom{n + 1}{2}$ olur. Formülle şu eşitlik elde edilir:
$$ 2 \cdot \frac{(n + 1) n (n - 1)}{6} + \frac{(n + 1) n}{2} = \frac{n (n + 1)}{6} \bigl(2 (n - 1) + 3\bigr) = \frac{n (n + 1) (2n + 1)}{6}. $$

(c) $2 \binom{11}{3} + \binom{11}{2} = 2 \cdot 165 + 55 = 385$.
:::

::: hint exr:pas-fibonacci
\(b) maddesinde, $i < 0$ ya da $i > m$ olduğunda $\binom{m}{i} = 0$ olsun. O zaman Pascal kuralının bütün $i$ tam sayıları ve bütün $m \ge 1$ için doğru olduğunu kontrol edin. Kuralı $f(n)$'nin her terimine uygulayın.
:::

::: solution exr:pas-fibonacci
(a) $f(0) = 1$, $f(1) = 1$, $f(2) = 1 + 1 = 2$, $f(3) = 1 + 2 = 3$, $f(4) = 5$, $f(5) = 1 + 4 + 3 = 8$, $f(6) = 1 + 5 + 6 + 1 = 13$.

(b) $i < 0$ ya da $i > m$ olduğunda $\binom{m}{i} = 0$ olsun. O zaman $\binom{m}{i} = \binom{m - 1}{i - 1} + \binom{m - 1}{i}$ Pascal kuralı bütün $i$ tam sayıları ve $m \ge 1$ için doğrudur: $i = 0$ için $1 = 0 + 1$, $i = m$ için $1 = 1 + 0$, $i < 0$ ya da $i > m$ için $0 = 0 + 0$ der. Bununla $f(n)$, $j = 0, 1, \dots, n - 1$ için $\binom{n - j}{j}$ terimlerinin toplamıdır, çünkü eklenen her terimde $j > n - j$ olur ve terim 0'dır. Kuralı her terime uygulayın:
$$ f(n) = \sum_{j = 0}^{n - 1} \binom{n - 1 - j}{j} + \sum_{j = 0}^{n - 1} \binom{n - 1 - j}{j - 1}. $$
İlk toplam $f(n - 1)$'dir. İkinci toplamda $j = 0$ terimi 0'dır. $i = j - 1$ koyun: ikinci toplam, $i = 0, \dots, n - 2$ için $\binom{n - 2 - i}{i}$ terimlerinin toplamıdır ve bu $f(n - 2)$'dir. Böylece $f(n) = f(n - 1) + f(n - 2)$.
:::

::: hint exr:pas-squares-sum
$n$ adımdan sonra bir yol $(k, n - k)$ noktasındadır. Bu noktadan geçen yolları çarpma yoluyla sayma ilkesiyle sayın.
:::

::: solution exr:pas-squares-sum
@thm:pas-paths gereğince $(0, 0)$ noktasından $(n, n)$ noktasına $\binom{2n}{n}$ kafes yolu vardır. Her yolun $2n$ adımı vardır. İlk $n$ adımından sonra yol $x + y = n$ doğrusu üzerinde, $0 \le k \le n$ için tek bir $(k, n - k)$ noktasındadır. Bu yüzden yolları $k$'ye göre ayırırız.

$(0, 0)$ noktasından $(k, n - k)$ noktasına $\binom{n}{k}$ yol vardır. $(k, n - k)$ noktasından $(n, n)$ noktasına giden bir yolun $n - k$ tane R adımı ve $k$ tane U adımı vardır, bu yüzden $\binom{n}{n - k} = \binom{n}{k}$ yol vardır. Çarpma yoluyla sayma ilkesiyle $(k, n - k)$ noktasından geçen $\binom{n}{k}^2$ yol vardır. Toplama yoluyla sayma ilkesiyle bu sayıların $k = 0, \dots, n$ için toplamı $\binom{2n}{n}$ olur. Örneğin $n = 3$ için: $1 + 9 + 9 + 1 = 20 = \binom{6}{3}$.
:::
