---
title: Negatif olmayan terimli seriler
source: content/N1-calculus/04-series/03-series-nonnegative.md
source_hash: "e4959ba3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sum 1/n^2 = 1 + \tfrac14 + \tfrac19 + \cdots$ serisi yakınsar mı? Terimleri 0'a yakınsar, ama harmonik serinin terimleri de öyle. Kısmi toplamlar $s_{10} = 1.5498$, $s_{100} = 1.6350$, $s_{1000} = 1.6439$ olur. Büyüyorlar ama her seferinde daha az büyüyorlar ve 2'nin altında kalacak gibi görünüyorlar. Öyle olduklarını ispatlamak için her terimi, @ex:ser-telescoping içindeki teleskopik serinin bir terimiyle karşılaştırın. $k \ge 2$ için şu geçerlidir:
$$ \frac{1}{k^2} < \frac{1}{k(k - 1)} = \frac{1}{k - 1} - \frac1k , $$
bu yüzden şu sağlanır:
$$ s_n < 1 + \Bigl(1 - \frac12\Bigr) + \Bigl(\frac12 - \frac13\Bigr) + \dots + \Bigl(\frac1{n-1} - \frac1n\Bigr) = 2 - \frac1n < 2 . $$
Kısmi toplamlar artar ve 2'nin altında kalır. @thm:monotone-convergence gereğince yakınsarlar. Euler 1734'te toplamın $\pi^2/6 \approx 1.6449$ olduğunu buldu. Toplamın var olduğunu bilmek için değeri bilmemiz gerekmez.

Bu akıl yürütme, terimleri $a_n \ge 0$ olan her seri için işler. Bu kısım onu testlere dönüştürür.

::: proposition prop:ser-nonneg-bounded (Negatif olmayan seriler)
Her $n$ için $a_n \ge 0$ olsun. O zaman $\sum a_n$ ancak ve ancak kısmi toplamları üstten sınırlı ise yakınsar. Sınırlı değillerse $\sum a_n = \infty$ olur.
:::

::: proof
$s_{n+1} = s_n + a_{n+1} \ge s_n$ olduğundan kısmi toplamlar artar. Üstten sınırlı artan bir dizi, @thm:monotone-convergence gereğince yakınsar. Yakınsak bir dizi sınırlıdır (@prop:convergent-bounded), bu da karşıtını verir. Kısmi toplamlar sınırlı değilse her $M$ için bir $s_N$, $M$'den büyüktür ve $n \ge N$ olan bütün $s_n$ de öyledir. Dolayısıyla $s_n \to \infty$ olur.
:::

::: lean prop:ser-nonneg-bounded
:::

Demek ki negatif olmayan terimli bir seri için yalnızca iki durum vardır: ya sonlu bir toplam ya da $\infty$ toplamı. Kısmi toplamlar, $1 - 1 + 1 - \cdots$ serisininkiler gibi salınamaz.

## Karşılaştırma

::: theorem thm:comparison-test (Karşılaştırma testi)
Her $n \ge N$ için $0 \le a_n \le b_n$ olsun.

1. $\sum b_n$ yakınsarsa $\sum a_n$ yakınsar ve $\sum_{n=N}^\infty a_n \le \sum_{n=N}^\infty b_n$ olur.
2. $\sum a_n$ ıraksarsa $\sum b_n$ ıraksar.
:::

::: proof
@prop:ser-tail gereğince $N$'den önceki terimleri atıp $N = 1$ varsayabiliriz. $B = \sum b_n$ olmak üzere kısmi toplamlar $a_1 + \dots + a_n \le b_1 + \dots + b_n \le B$ eşitsizliğini sağlar, çünkü $\sum b_n$ serisinin artan kısmi toplamlar dizisinin her terimi en çok o dizinin limiti kadardır. Böylece $\sum a_n$ serisinin kısmi toplamları $B$ ile sınırlıdır ve @prop:ser-nonneg-bounded gereğince $\sum a_n$ yakınsar. @prop:limit-preserves-le gereğince toplamı en çok $B$'dir. Madde 2, madde 1'in tersten okunuşudur: $\sum b_n$ yakınsasaydı $\sum a_n$ de yakınsardı.
:::

::: lean thm:comparison-test
:::

Testi kullanmak için büyük $n$ değerlerinde $a_n$'nin büyüklüğünü tahmin edin ve bildiğiniz bir seriyle karşılaştırın. Geometrik seri, harmonik seri ve $\sum 1/n^2$ denenecek ilk serilerdir.

::: example ex:ser-comparison (Üç karşılaştırma)
1. $\sum \frac{1}{2^n + n}$ yakınsar, çünkü $\frac{1}{2^n + n} \le \frac{1}{2^n}$ olur.
2. $\sum \frac{1}{\sqrt n}$ ıraksar, çünkü $\sqrt n \le n$ eşitsizliği $\frac{1}{\sqrt n} \ge \frac1n$ sonucunu verir.
3. $\sum \frac{1}{n!}$ yakınsar, çünkü $n! = 1 \cdot 2 \cdots n \ge 2^{n-1}$ eşitsizliği $\frac{1}{n!} \le \frac{1}{2^{n-1}}$ sonucunu verir. Başına $\frac{1}{0!} = 1$ terimi eklendiğinde serinin toplamı @def:euler-number içindeki $e$ sayısıdır. Bu, Bölüm 16'da gösterilir.
:::

::: example ex:ser-comparison-wrong (Hiçbir şeye karar vermeyen bir karşılaştırma)
$\frac{1}{n^2} \le \frac1n$ eşitsizliğinden ve $\sum \frac1n$ serisinin ıraksaklığından $\sum \frac{1}{n^2}$ hakkında hiçbir şey öğrenmeyiz. Iraksak bir serinin altındaki bir seri yakınsayabilir de ıraksayabilir de. Aynı biçimde, yakınsak bir serinin üstündeki bir seri de yakınsayabilir de ıraksayabilir de. Eşitsizlik doğru yönü göstermelidir.
:::

Çoğu zaman terimler karmaşıktır, ama büyük $n$ için daha basit bir dizi gibi davranır. O zaman tam eşitsizliği bulmak zahmetlidir ve işi bir limit görür.

::: proposition prop:ser-limit-comparison (Limit karşılaştırma testi)
$a_n > 0$ ve $b_n > 0$ olsun ve $0 < c < \infty$ olmak üzere $a_n / b_n \to c$ olsun. O zaman $\sum a_n$ ve $\sum b_n$ serilerinin ikisi de yakınsar ya da ikisi de ıraksar.
:::

::: proof
Limit tanımında $\varepsilon = c/2$ alın. Öyle bir $N$ vardır ki $n \ge N$ için $|a_n/b_n - c| < c/2$, yani $\tfrac{c}{2} b_n < a_n < \tfrac{3c}{2} b_n$ olur. $\sum b_n$ yakınsarsa $\sum \tfrac{3c}{2} b_n$ de yakınsar (@prop:ser-linear) ve sağdaki eşitsizlik @thm:comparison-test ile birlikte $\sum a_n$ serisinin yakınsadığını gösterir. $\sum a_n$ yakınsarsa soldaki eşitsizlik aynı biçimde $\sum b_n$ serisinin yakınsadığını gösterir.
:::

::: lean prop:ser-limit-comparison
:::

::: example ex:ser-limit-comparison (En yüksek dereceli terimler karar verir)
$a_n = \frac{2n + 1}{n^3 + n}$ için $b_n = \frac{1}{n^2}$ alın. O zaman $\frac{a_n}{b_n} = \frac{2n^3 + n^2}{n^3 + n} \to 2$ olur ve $\sum \frac{1}{n^2}$ yakınsadığı için $\sum a_n$ de yakınsar. $a_n = \frac{1}{2n - 1}$ için $b_n = \frac1n$ alın. Oran $\tfrac12$'ye yakınsar, dolayısıyla $1 + \tfrac13 + \tfrac15 + \cdots$ serisi harmonik seriyle birlikte ıraksar.
:::

## Yoğunlaştırma ve p-serileri

@prop:harmonic-diverges ispatındaki gruplama, her azalan dizi için işler. @fig:ser-condensation içindeki resim bunu $a_k = k^{-3/2}$ için çiziyor.

::: figure fig:ser-condensation {fig=n1-condensation width=1}
$[k, k + 1]$ üzerindeki $a_k = 1/k^{3/2}$ çubukları, uzunlukları $1, 2, 4, 8$ olan $2^j \le k < 2^{j+1}$ bloklarında. Her bloğun ilk çubuğu en yüksektir, bu yüzden blok, genişliği $2^j$ ve yüksekliği $a_{2^j}$ olan kesikli dikdörtgenin altında kalır. Bu dikdörtgenin alanı $2^j a_{2^j}$'dir.
:::

::: proposition prop:ser-condensation (Cauchy yoğunlaştırma testi)
$(a_n)$ azalan olsun ve $a_n \ge 0$ olsun. O zaman $\sum_{n=1}^\infty a_n$ ancak ve ancak $\sum_{j=0}^\infty 2^j a_{2^j}$ yakınsıyorsa yakınsar.
:::

::: proof
$s_n$, $\sum a_n$ serisinin kısmi toplamları olsun ve $t_k = \sum_{j=0}^{k} 2^j a_{2^j}$ olsun. Resimdeki gibi, $2^j \le n < 2^{j+1}$ indis bloğunda $2^j$ terim vardır ve her biri en çok $a_{2^j}$'dir. $j = 0, \dots, k$ için blokları toplamak şunu verir:
$$ s_{2^{k+1} - 1} \le t_k . $$
$2^{j-1} < n \le 2^j$ bloğunda $2^{j-1}$ terim vardır ve her biri en az $a_{2^j}$'dir. $j = 1, \dots, k$ için bu blokları toplamak şunu verir:
$$ s_{2^k} \ge a_1 + \sum_{j=1}^{k} 2^{j-1} a_{2^j} \ge \frac12 t_k . $$
$(t_k)$ sınırlıysa birinci eşitsizlik $n \le 2^{k+1} - 1$ için $s_n$'yi, dolayısıyla bütün $n$ için $s_n$'yi sınırlar. $(s_n)$ sınırlıysa ikinci eşitsizlik $(t_k)$'yı sınırlar. @prop:ser-nonneg-bounded gereğince iki seri ya birlikte yakınsar ya da birlikte ıraksar.
:::

::: lean prop:ser-condensation
:::

Yoğunlaştırılmış $\sum 2^j a_{2^j}$ serisi yalnızca 2'nin kuvvetlerindeki terimleri örnekler, ama her örnek $2^j$ kez sayılır. $a_n = 1/n$ için bu seri $\sum 1$ olur ve ıraksar: bu yine harmonik seridir. $a_n = 1/n^p$ için bu seri geometrik bir seridir.

::: proposition prop:p-series (p-serisi)
$p$ bir rasyonel sayı olsun. $\sum_{n=1}^\infty \frac{1}{n^p}$ serisi $p > 1$ ise yakınsar, $p \le 1$ ise ıraksar.
:::

::: proof
$p \le 0$ ise $1/n^p = n^{-p} \ge 1$ olur, yani terimler 0'a yakınsamaz ve seri @prop:ser-terms-to-zero gereğince ıraksar. $p > 0$ olsun. O zaman $n^p$, $n$ ile birlikte artar, dolayısıyla $a_n = 1/n^p$ azalır ve yoğunlaştırma uygulanır. Yoğunlaştırılmış seri şudur:
$$ \sum_{j=0}^\infty 2^j \frac{1}{(2^j)^p} = \sum_{j=0}^\infty \bigl(2^{1-p}\bigr)^j , $$
Bu, oranı $r = 2^{1-p}$ olan bir geometrik seridir. Bu seri ancak ve ancak $r < 1$, yani $1 - p < 0$ ise yakınsar. @prop:ser-condensation gereğince $p$-serisi ancak ve ancak $p > 1$ ise yakınsar.
:::

::: lean prop:p-series
:::

Önerme yalnızca rasyonel $p$ için söyleniyor, çünkü gerçek üslü $x^p$ kuvvetleri Bölüm 16'da gelir. Gerçek $p$ için ispat değişmez. @fig:ser-p-series-map içindeki resim en önemli üç durumu gösteriyor.

::: figure fig:ser-p-series-map {fig=n1-p-series-map width=1}
(a) $p = \tfrac12, 1, 2$ için $\sum 1/k^p$ serisinin $n = 40$'a kadar kısmi toplamları; $s_{40} \approx 11.27$, $4.279$ ve $1.620$. $p = 2$ için 2'nin altında düzleşirler. $p = 1$ ve $p = \tfrac12$ için sınırsız büyürler. (b) Üs doğrusu: $p \le 1$ için ıraksaklık, $p > 1$ için yakınsaklık.
:::

$p = 1$ sınır durumu ıraksaklığa aittir. Böylece $p$-serileri bir ölçek verir: terimleri $1/n^{1.01}$ büyüklüğünde olan bir seri yakınsar, terimleri $1/n$ büyüklüğünde olan bir seri ıraksar. Uygulamadaki karşılaştırmaların çoğu bir $p$-serisiyle ya da bir geometrik seriyle yapılır.

::: pitfall pit:ser-comparison-signs
Karşılaştırma testleri $a_n \ge 0$ olan terimler ister, ya da en azından bir indisten itibaren bunu ister. Hem pozitif hem negatif terimler için bu testler yanlış sonuç verebilir. $(-1)^n$ terimleri $(-1)^n \le \frac{1}{n^2}$ eşitsizliğini sağlar ve $\sum \frac{1}{n^2}$ yakınsar, ama $\sum (-1)^n$ ıraksar. Hem pozitif hem negatif terimli seriler için bunun yerine $|a_n|$ terimlerini karşılaştırın (@sec:series-absolute).
:::

::: check chk:ser-nonnegative
1. Karşılaştırmayla karar verin: $\sum \frac{1}{n^2 + 5}$, $\sum \frac{n}{n^2 + 1}$, $\sum \frac{1}{3^n - 2}$.
2. $\sum \frac{1}{n^{3/2}}$ serisinin yoğunlaştırılmış serisini ve onun toplamını bulun.
3. $\sum \frac{n}{n^{p} + 1}$ serisi hangi rasyonel $p$ değerleri için yakınsar?
:::
