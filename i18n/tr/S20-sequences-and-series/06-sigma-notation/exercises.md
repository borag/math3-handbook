---
title: Alıştırmalar
source: content/S20-sequences-and-series/06-sigma-notation/exercises.md
source_hash: "07d1eeab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sig-expand {level=1}
Terimleri tek tek yazın ve toplamı hesaplayın: (a) $\sum_{k=1}^{5} k^3$, (b) $\sum_{k=2}^{6} (3k - 1)$, (c) $\sum_{j=0}^{4} 2^j$, (d) $\sum_{k=1}^{4} (-1)^k k$.
:::

::: exercise exr:sig-write {level=1}
Her toplamı $\sum$ işaretiyle yazın: (a) $3 + 6 + 9 + \dots + 90$, (b) $1 + \frac12 + \frac13 + \dots + \frac{1}{50}$, (c) $1 \cdot 2 + 2 \cdot 3 + 3 \cdot 4 + \dots + 19 \cdot 20$, (d) $1 - \frac12 + \frac13 - \frac14 + \dots - \frac{1}{100}$.
:::

::: exercise exr:sig-count {level=1}
Her toplamın kaç terimi var? (a) $\sum_{k=1}^{40} a_k$, (b) $\sum_{k=0}^{40} a_k$, (c) $\sum_{k=7}^{25} a_k$, (d) $m \ge 1$ bir doğal sayı olmak üzere $\sum_{k=m}^{2m} a_k$.
:::

::: exercise exr:sig-const {level=1}
Hesaplayın: (a) $\sum_{k=1}^{12} 5$, (b) $\sum_{k=3}^{10} 4$, (c) $\sum_{k=1}^{n} n$, (d) $\sum_{k=1}^{n} (n - k)$.
:::

::: exercise exr:sig-linear {level=1}
@sec:sig-rules kısmındaki kuralları ve @sec:sig-known kısmındaki tabloyu kullanın. Hesaplayın: (a) $\sum_{k=1}^{20} (4k - 3)$, (b) $\sum_{k=1}^{30} (7 - 2k)$, (c) $\sum_{k=11}^{30} k$.
:::

::: exercise exr:sig-shift {level=1}
Her toplamı indis 0'dan başlayacak biçimde yazın, sonra hesaplayın: (a) $\sum_{k=1}^{10} (k - 1)^2$, (b) $\sum_{k=3}^{12} 2^{k-3}$.
:::

::: exercise exr:sig-tele-basic {level=1}
Hesaplayın: (a) $\sum_{k=1}^{50} \left((k + 1)^2 - k^2\right)$, (b) $\sum_{k=1}^{30} \left(2^{k+1} - 2^k\right)$, (c) $\sum_{k=1}^{9} \left(\frac1k - \frac{1}{k + 1}\right)$.
:::

::: exercise exr:sig-true-false {level=2}
Doğru mu, yanlış mı? Bir gerekçe ya da $n = 2$ ile bir karşı örnek verin.

(a) $\sum_{k=1}^{n} 3a_k = 3\sum_{k=1}^{n} a_k$. (b) $\sum_{k=1}^{n} (a_k + 1) = \sum_{k=1}^{n} a_k + 1$. (c) $\sum_{k=1}^{n} a_k^2 = \left(\sum_{k=1}^{n} a_k\right)^2$. (d) $\sum_{k=1}^{n} a_k = \sum_{k=0}^{n-1} a_{k+1}$. (e) $\sum_{k=1}^{n} a_{k+1} = \sum_{k=1}^{n} a_k + a_{n+1}$.
:::

::: exercise exr:sig-from-data {level=2}
$\sum_{k=1}^{20} a_k = 50$, $\sum_{k=1}^{20} b_k = 30$ ve $\sum_{k=1}^{20} a_k^2 = 400$ olduğunu biliyorsunuz. Bulun: (a) $\sum_{k=1}^{20} (2a_k - 3b_k + 1)$, (b) $\sum_{k=1}^{20} (a_k + 2)^2$.
:::

::: exercise exr:sig-up-to-2n {level=2}
Kuralları kullanarak $\sum_{k=1}^{n} 2k = n(n + 1)$ olduğunu gösterin. Sonra 1'den $2n$'ye kadar olan sayıların ikinci yarısının toplamı olan $\sum_{k=n+1}^{2n} k$ değerini hesaplayın. Formülünüzü $n = 3$ ile kontrol edin.
:::

::: exercise exr:sig-alternating {level=2}
(a) $\sum_{k=1}^{2n} (-1)^k k = n$ olduğunu gösterin. Terimleri ikişerli gruplayın. (b) $\sum_{k=1}^{100} (-1)^{k+1} k^2 = 1 - 4 + 9 - 16 + \dots - 10\,000$ değerini hesaplayın. $(2j - 1)^2 - (2j)^2 = 1 - 4j$ eşitliğini kullanın.
:::

::: exercise exr:sig-tele-odd {level=2}
$\frac{1}{(2k - 1)(2k + 1)} = \frac12\left(\frac{1}{2k - 1} - \frac{1}{2k + 1}\right)$ olduğunu gösterin. Bunu kullanarak $\sum_{k=1}^{n} \frac{1}{(2k - 1)(2k + 1)} = \frac{n}{2n + 1}$ olduğunu ispatlayın.
:::

::: exercise exr:sig-roots {level=2}
$\frac{1}{\sqrt{k} + \sqrt{k + 1}} = \sqrt{k + 1} - \sqrt{k}$ olduğunu gösterin. Sonra $\sum_{k=1}^{99} \frac{1}{\sqrt{k} + \sqrt{k + 1}}$ değerini hesaplayın.
:::

::: exercise exr:sig-factorial {level=2}
$k! = 1 \cdot 2 \cdot \ldots \cdot k$ olduğunu hatırlayın. $(k + 1)! - k! = k \cdot k!$ olduğunu gösterin ve $\sum_{k=1}^{n} k \cdot k! = (n + 1)! - 1$ olduğunu ispatlayın. $n = 3$ ile kontrol edin.
:::

::: exercise exr:sig-terms-from-sums {level=2}
Bir dizinin toplamları her $n \ge 1$ için $\sum_{k=1}^{n} a_k = n^2(n + 1)$ biçimindedir. $a_1$, $a_2$ ve $a_k$ için bir formül bulun. Formülünüzü kontrol etmek için @prop:sig-guess önermesini kullanın.
:::

::: exercise exr:sig-tele-three {level=3}
$\frac{1}{k(k + 1)(k + 2)} = \frac12\left(\frac{1}{k(k + 1)} - \frac{1}{(k + 1)(k + 2)}\right)$ olduğunu gösterin ve $\sum_{k=1}^{n} \frac{1}{k(k + 1)(k + 2)}$ değerini bulun.
:::

::: exercise exr:sig-factorial-fraction {level=3}
$\sum_{k=1}^{n} \frac{k}{(k + 1)!}$ değerini bulun. Önce toplamı $n = 1, 2, 3$ için hesaplayın, bir formül tahmin edin ve onu ispatlayın.
:::

::: exercise exr:sig-k-two-k {level=3}
$S = \sum_{k=1}^{n} k \cdot 2^k$ olsun. $2S$'yi bir toplam olarak yazın, indisini kaydırın ve $2S - S$ değerini hesaplayın. $S = (n - 1)2^{n+1} + 2$ olduğunu gösterin.
:::

## Konuşalım

1. $\sum_{k=1}^{10} k^2$, $1 + 4 + 9 + \dots + 100$ yazımından daha kolay okunuyor mu? Üç noktayı ne zaman, $\sum$ işaretini ne zaman kullanırsınız?
2. Euler fark için $\Delta$, toplam için $\Sigma$ yazdı (notlara bakın). S ve D harflerinin Yunanca biçimleri neden iyi seçimlerdir (Latincede “summa” toplam, “differentia” fark demektir)? Matematikte bir sözcüğün ilk harfinden gelen başka işaretler bulun.
3. Teleskopik bir toplam, bir teleskop gibi katlanır. Bunun için başka bir resim bulabilir misiniz? Örneğin bir el merdiveninden, bir merdivenden ya da bir yürüyüşten.
