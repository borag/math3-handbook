---
title: Sıfıra yakınsayan terimler
source: content/N1-calculus/04-series/02-series-terms-to-zero.md
source_hash: "a8030383"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir seri yakınsıyorsa kısmi toplamları durulur, bu yüzden her yeni terim onları gitgide daha az değiştirmelidir. Önceki kısımdaki $\sum 1/2^n$ serisini alın: toplamı 1'dir ve $a_{10} = 1/1024$ terimi $s_9$'u $s_{10}$'a $0.001$'den az kaydırır. Seriler için ilk test, terimler hakkında yalnızca bu soruyu sorar.

::: proposition prop:ser-terms-to-zero (Yakınsak bir serinin terimleri sıfıra yakınsar)
$\sum_{n=1}^\infty a_n$ yakınsıyorsa $a_n \to 0$ olur. Denk olarak, $a_n$ 0'a yakınsamıyorsa seri ıraksar.
:::

::: proof
Toplam $L$ olsun. O zaman $s_n \to L$ ve ayrıca $s_{n-1} \to L$ olur, çünkü $(s_{n-1})$ aynı dizinin bir basamak kaydırılmış hâlidir. @thm:limit-algebra gereğince $a_n = s_n - s_{n-1} \to L - L = 0$ olur.
:::

::: lean prop:ser-terms-to-zero
:::

Yararlı olan ikinci biçimdir. $\sum \frac{n}{n + 1}$ serisi ıraksar, çünkü terimleri 1'e yakınsar. $\sum (-1)^n$ serisi ıraksar, çünkü terimleri hiçbir değere yakınsamaz. $|r| \ge 1$ olan geometrik seri ıraksar, çünkü $|r^n| \ge 1$ olur. Bu, @prop:ser-geometric ispatını tamamlar.

Karşıtı yanlıştır ve bunu bu bölümün ana örneği gösterir. Terimlerin 0'a yakınsaması serinin yakınsaklığını sağlamaz.

## Harmonik seri

Şu seriye **harmonik seri** (harmonic series) denir:
$$ \sum_{n=1}^{\infty} \frac{1}{n} = 1 + \frac12 + \frac13 + \frac14 + \cdots . $$
Terimleri 0'a yakınsar. Kısmi toplamları yavaş büyür: $s_4 = 2.083$, $s_{11} = 3.020$ olur ve kısmi toplamlar 10'u ancak $n = 12\,367$ olduğunda geçer. Bir milyon terim toplayan bir bilgisayar $s_{10^6} \approx 14.39$ bulur. Bu tür sayılar, toplamların bir sınırın altında kalıp kalmadığını göstermez. @fig:ser-harmonic-blocks içindeki resimde görülen gruplama, kalmadıklarını gösterir. Bu gruplama on dördüncü yüzyılda Oresme'ye kadar uzanır.

::: figure fig:ser-harmonic-blocks {fig=n1-harmonic-blocks width=1}
$1/k$ terimleri $[k - 1, k]$ üzerinde çubuklar olarak çizilmiş ve $k = 3, 4$, sonra $k = 5, \dots, 8$, sonra $k = 9, \dots, 16$ bloklarında gruplanmıştır. Her blokta $2^{j}$ terim vardır ve her biri en az $1/2^{j+1}$ olduğundan, her bloğun boyalı alanı en az $\tfrac12$'dir.
:::

::: proposition prop:harmonic-diverges (Harmonik seri ıraksar)
Harmonik serinin kısmi toplamları her $k \ge 0$ için $s_{2^k} \ge 1 + k/2$ eşitsizliğini sağlar. Böylece $s_n \to \infty$ olur ve $\sum_{n=1}^\infty \frac1n = \infty$ bulunur.
:::

::: proof
İlk terimden sonraki terimleri, 2'nin bir kuvvetinde biten bloklar hâlinde gruplayın:
$$ s_{2^k} = 1 + \frac12 + \Bigl(\frac13 + \frac14\Bigr) + \Bigl(\frac15 + \dots + \frac18\Bigr) + \dots + \Bigl(\frac{1}{2^{k-1} + 1} + \dots + \frac{1}{2^k}\Bigr) . $$
$2^j$'de biten blokta $2^{j-1}$ terim vardır ve bunların en küçüğü $1/2^j$'dir. Bu yüzden blok en az $2^{j-1} \cdot 2^{-j} = \tfrac12$ eder. İlk terimden sonra $k$ blok vardır ($\tfrac12$ terimi, $j = 1$ için olan bloktur), dolayısıyla $s_{2^k} \ge 1 + k/2$ olur.

Bütün terimler pozitif olduğu için kısmi toplamlar artar. Herhangi bir $M$ sınırı verildiğinde $1 + k/2 > M$ olacak şekilde bir $k$ seçin. O zaman bütün $n \ge 2^k$ için $s_n \ge s_{2^k} > M$ olur. Böylece $s_n \to \infty$ bulunur.
:::

::: lean prop:harmonic-diverges
:::

İspat, $n$'ye ulaşmak için gereken ikiye katlama sayısı gibi büyüyen bir alt sınır verir. Aynı gruplama yukarıdan bir üst sınır da verir: $2^{j-1}$'de başlayan blokta $2^{j-1}$ terim vardır ve her biri en çok $1/2^{j-1}$ olduğundan, böyle her blok en çok 1 eder. İkisi birlikte şunu verir: $s_n$, $\tfrac12$ ile 1 arasında bir çarpan farkıyla $\log_2 n$ gibi büyür.

@fig:ser-harmonic-integral içindeki resim daha keskin bir karşılaştırma verir. Bu karşılaştırma, kitabın Bölüm 16'da tanımladığı doğal logaritmayı kullanır. Logaritma burada yalnızca bir örnek için kullanılıyor.

::: figure fig:ser-harmonic-integral {fig=n1-harmonic-integral width=1}
$k = 1, \dots, 8$ için $[k, k + 1]$ üzerindeki $1/k$ yüksekliğindeki dikdörtgenler $y = 1/x$ eğrisinin üstünde kalır. Bu yüzden $s_8 \approx 2.718$ değeri, eğrinin altında 1'den 9'a kadar kalan alandan, yani $\ln 9 \approx 2.197$ değerinden (Bölüm 16) büyüktür.
:::

::: example ex:ser-harmonic-log (Harmonik seri ve logaritma)
$y = 1/x$ eğrisinin altında 1'den $n + 1$'e kadar kalan alan $\ln(n + 1)$'dir. Bu olgu Bölüm 16'da ispatlanır. @fig:ser-harmonic-integral içindeki dikdörtgenler bu alanı örter, bu yüzden $s_n \ge \ln(n + 1)$ olur. $k \ge 2$ için $[k - 1, k]$ üzerindeki $1/k$ yüksekliğindeki dikdörtgenler eğrinin altında kalır, bu yüzden $s_n - 1 \le \ln n$ olur. İkisi birlikte şunu verir:
$$ \ln(n + 1) \le s_n \le 1 + \ln n . $$
Kısmi toplamların 100'ü geçmesi için $\ln n \ge 99$ gerekir, yani $e^{99} \approx 10^{43}$ terimden fazlası gerekir. Daha ince bir çözümleme yaklaşık $1.5 \times 10^{43}$ terim verir. Her saniye $10^{9}$ terim toplayan bir bilgisayar yaklaşık $5 \times 10^{26}$ yıla ihtiyaç duyardı.
:::

## Seriler için Cauchy ölçütü

Bir serinin yakınsadığını göstermek için çoğu zaman toplamı önceden bilmeyiz. Diziler için Cauchy ölçütü (@thm:cauchy-criterion), bir dizinin ancak ve ancak terimleri birbirine yaklaşıyorsa yakınsadığını söyler. Kısmi toplamlar için $s_m - s_n$, ardışık terimlerden oluşan bir bloktur.

::: proposition prop:ser-cauchy (Seriler için Cauchy ölçütü)
$\sum a_n$ serisi ancak ve ancak şu koşul sağlanıyorsa yakınsar: her $\varepsilon > 0$ için öyle bir $N$ vardır ki
$$ |a_{n+1} + a_{n+2} + \dots + a_m| < \varepsilon \quad\text{şu değerlerin her biri için: } m > n \ge N . $$
:::

::: proof
Mutlak değerin içindeki toplam $s_m - s_n$'dir. Böylece koşul, $(s_n)$'nin bir Cauchy dizisi (@def:cauchy-sequence) olduğunu söyler ve @thm:cauchy-criterion gereğince bu ancak ve ancak $(s_n)$ yakınsıyorsa doğrudur.
:::

::: lean prop:ser-cauchy
:::

Ölçüt, yakınsak bir serinin yeterince ilerideki her uzunluktan bloklarının küçük olduğunu söyler. Harmonik seri bu ölçütü sağlamaz: $n + 1$'den $2n$'ye kadar olan blokta $n$ terim vardır ve her biri en az $1/(2n)$ olduğundan, blok her $n$ için en az $\tfrac12$ eder. Bu, @prop:harmonic-diverges için tek satırlık bir ispattır. $m = n + 1$ alındığında ölçüt, $n \ge N$ için $|a_{n+1}| < \varepsilon$ verir. Bu yine @prop:ser-terms-to-zero sonucudur.

::: pitfall pit:ser-terms-zero-converse
“Terimler 0'a yakınsıyor, o hâlde seri yakınsar” sözü, serilerde en sık yapılan hatadır. Harmonik serinin terimleri 0'a yakınsar, kısmi toplamları ise sonsuza ıraksar. @prop:ser-terms-to-zero içindeki test yalnızca ıraksaklığı ispatlayabilir. $a_n \to 0$ olduğunda hiçbir şey söylemez ve kararı başka bir test vermelidir.
:::

::: check chk:ser-terms-to-zero
1. Şu serilerden hangilerinin ıraksadığı @prop:ser-terms-to-zero ile gösterilir: $\sum \frac{n^2}{2n^2 + 1}$, $\sum \frac{1}{\sqrt n}$, $\sum (-1)^n \frac{n}{n + 3}$?
2. @prop:harmonic-diverges ispatındaki gruplamayı kullanarak $s_n \ge 6$ olan bir $n$ bulun.
3. $\frac{1}{n+1} + \dots + \frac{1}{2n}$ bloğunun her $n$ için en çok 1 olduğunu gösterin.
:::
