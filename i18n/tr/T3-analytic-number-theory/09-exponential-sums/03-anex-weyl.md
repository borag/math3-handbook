---
title: "Weyl yöntemi"
source: content/T3-analytic-number-theory/09-exponential-sums/03-anex-weyl.md
source_hash: "41a3928f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n^2\alpha$ fazı $n$'den $n + 1$'e $(2n + 1)\alpha$ kadar değişir ve irrasyonel $\alpha$ için bu değişim, 1 modülünde her değerin yakınına gelir. Weyl'in düşüncesi $S$ yerine $|S|^2$'ye bakmaktır. Karede iki terimin çarpımlarını buluruz ve bunların fazı bir farktır.

## Bir toplamın karesi

$S = \sum_{n \le N} e(n^2\alpha)$ olsun. $|S|^2 = S \bar S$'de $S$'nin değişkeni için $n + h$, $\bar S$'ninki için $n$ yazın. Bir çarpımın fazı $(n + h)^2 \alpha - n^2 \alpha = 2hn\alpha + h^2\alpha$'dır. Sabit tutulan bir $h$ için bu, $n$'ye göre doğrusaldır ve $n$ üzerinden toplam geometriktir. @fig:anex-differencing ikilileri gösterir.

::: figure fig:anex-differencing {fig=t3-anex-differencing width=0.6}
$N = 9$ olan bir karede $(n, n + h)$ ikilileri. Her köşegende $h$'nin tek bir değeri vardır ve köşegen üzerinde faz $n$'ye göre doğrusaldır. $h = 3$ köşegeninin noktaları siyahtır.
:::

Bu adıma **Weyl fark alma yöntemi** (Weyl differencing) denir: toplamın karesi, fazları $f(n + h) - f(n)$ olan toplamların $h$ üzerinden bir toplamıdır. $f$, derecesi $k$ olan bir polinomsa farkın derecesi $k - 1$'dir. $k - 1$ adımdan sonra faz doğrusaldır.

::: lemma lem:anex-differencing (Yinelenen fark alma)
$k \ge 1$, $K = 2^{k - 1}$ ve $N \ge 1$ olsun. $f$, derecesi en çok $k$ olan gerçek bir polinom, $\alpha$ bunun $x^k$'deki katsayısı ve $I$ en çok $N$ tam sayı içeren bir aralık olsun. $|h_i| < N$ olan bütün $h_1, \dots, h_{k - 1}$ tam sayıları için, her biri $I$'nın bir parçası olan ve boş da olabilen öyle $I(h)$ aralıkları vardır ki
$$ \Big|\sum_{n \in I} e(f(n)) \Big|^K \le (2N)^{K - k} \sum_{|h_1| < N} \dots \sum_{|h_{k - 1}| < N} \Big|\sum_{n \in I(h)} e(k! \, h_1 \cdots h_{k - 1} \, n\alpha) \Big| . $$ {#eq:anex-differencing}
:::

::: proof
$k$ üzerinden tümevarım kullanırız. $k = 1$ için polinom $\alpha x + \beta$'dır ve $e(\beta)$'nın mutlak değeri 1'dir. İki taraf da $|\sum_{n \in I} e(n\alpha) |$'dır.

$k \ge 2$ olsun. $|h| < N$ için $I_h$, $n + h \in I$ olan $n \in I$ sayılarının aralığı ve $S_h = \sum_{n \in I_h} e(f(n + h) - f(n))$ olsun. O zaman $|S|^2 = \sum_{|h| < N} S_h$ olur. $h$'nin en çok $2N$ değeri vardır. Ortalama ile kuvvetlerin ortalaması arasındaki eşitsizlik, $\frac K2 \ge 1$ üssüyle, şunu verir:
$$ |S|^K \le \Big( \sum_{|h| < N} |S_h| \Big)^{K/2} \le (2N)^{K/2 - 1} \sum_{|h| < N} |S_h|^{K/2} . $$
$f(x + h) - f(x)$ polinomunun derecesi en çok $k - 1$'dir ve $x^{k - 1}$'deki katsayısı $kh\alpha$'dır. Bu, polinomun 0 olduğu $h = 0$ için de doğrudur. $k - 1$ için lemmayı her $S_h$'ye uygulayın. Faz, bir sabit farkıyla, $(k - 1)! \, h_2 \cdots h_{k - 1} \cdot kh \, n\alpha$ olur. $2N$'nin kuvveti $\frac K2 - 1 + \frac K2 - (k - 1) = K - k$'dir.
:::

## Weyl eşitsizliği

::: theorem thm:anex-weyl (Weyl)
$k \ge 2$ ve $N \ge 1$ tam sayılar olsun. Katsayıları gerçek olmak üzere $f(x) = \alpha x^k + \alpha_1 x^{k - 1} + \dots + \alpha_k$ olsun; $a$ ve $q \ge 1$ tam sayılar, $\gcd(a, q) = 1$ olmak üzere $|\alpha - \frac aq| \le \frac{1}{q^2}$ olsun. O zaman her $\varepsilon > 0$ için
$$ \sum_{n \le N} e(f(n)) = O_{k, \varepsilon}\Big( N^{1 + \varepsilon} \Big( \frac1q + \frac1N + \frac{q}{N^k} \Big)^{2^{1 - k}} \Big) . $$ {#eq:anex-weyl}
Sabit, katsayılara ve $q$'ya bağlı değildir.
:::

::: proof
$K = 2^{k - 1}$ olsun. $q > N^k$ ise parantezin içi 1'den büyüktür ve aşikâr sınır yeter. Bu yüzden $q \le N^k$ olsun.

*Adım 1: doğrusal toplamlar.* @lem:anex-differencing ve @lem:anex-geometric gereğince $|S|^K$ en çok, $\min(N, \frac12 \lVert k! \, h_1 \cdots h_{k - 1} \alpha \rVert^{-1})$'in $h_i$'ler üzerinden toplamının $(2N)^{K - k}$ katıdır.

*Adım 2: bir değişken.* $h_i$'lerin çarpımı 0 ise bunlardan en az biri 0'dır. Böyle en çok $(k - 1) (2N)^{k - 2}$ seçim vardır ve her biri $N$ verir. Öbür terimlerde $m = k! \, |h_1 \cdots h_{k - 1}|$ koyun; demek ki $1 \le m \le k! \, N^{k - 1}$'dir. Her $|h_i|$, $m$'yi böldüğünden, verilen bir $m$ en çok $2^{k - 1} \tau(m)^{k - 1}$ seçimden gelir. Bu, her $\varepsilon > 0$ için $\tau(m) = O_\varepsilon(m^\varepsilon)$ olan *bölen sınırı* gereğince $O_{k, \varepsilon}(N^\varepsilon)$'dur. (İspat: $\tau(m) m^{-\varepsilon}$, $m$'deki $p^j$ asal kuvvetleri üzerinden $\frac{j + 1}{p^{j\varepsilon}}$ sayılarının çarpımıdır. $p^\varepsilon \ge 2$ ise böyle bir sayı en çok $\frac{j + 1}{2^j} \le 1$'dir. Sonlu çokluktaki öbür asalların her biri için bu sayı sınırlıdır.) Buradan, toplam $m \le k! \, N^{k - 1}$ üzerinden olmak üzere, $|S|^K = O_{k, \varepsilon}(N^{K - k + \varepsilon} (N^{k - 1} + \sum_m \min(N, \frac{1}{2 \lVert m\alpha \rVert})))$ elde edilir.

*Adım 3: minimumların toplamı.* @lem:anex-sum-minima (a) gereğince $m$ üzerinden toplam en çok $(k! \, N^{k - 1} q^{-1} + 1) (3N + q \log 8q)$'dur. Bu, $O_{k, \varepsilon}(N^\varepsilon (N^k q^{-1} + N^{k - 1} + N + q))$'dur, çünkü $q \le N^k$ ve $N \ge 2$ için $\log 8q = O_{k, \varepsilon}(N^\varepsilon)$ olur. ($N = 1$ için teorem hiçbir şey söylemez.) $k \ge 2$ olduğundan $N$ terimi en çok $N^{k - 1}$'dir. Hepsi birlikte:
$$ |S|^K = O_{k, \varepsilon}\Big( N^{K + 2\varepsilon} \Big( \frac1q + \frac1N + \frac{q}{N^k} \Big) \Big) . $$
$K$. mertebeden kökü alın. $N$'nin üssü $1 + \frac{2\varepsilon}{K} \le 1 + \varepsilon$ olur.
:::

Bu, **üstel toplamlar için Weyl eşitsizliği**dir (Weyl's inequality for exponential sums). Yalnız ilk katsayı üzerinde bir koşul vardır, çünkü fark alma öbürlerini yok eder.

$q$, $N$ ile $N^{k - 1}$ arasındaysa parantezin içi en çok $\frac3N$'dir ve toplam $O(N^{1 - 2^{1 - k} + \varepsilon})$'dur. $k = 2$ için bu $N^{1/2 + \varepsilon}$'dur, yani olağan büyüklüktür.

::: example ex:anex-golden-squares (İkinci yürüyüş)
$F_j$ Fibonacci sayıları olmak üzere, $\alpha = \frac{\sqrt 5 - 1}{2}$'nin yakınsayanları $\frac{F_{j - 1}}{F_j}$'dir. Her $N \ge 1$ için $N \le q < 2N$ olan bir $q$ Fibonacci sayısı vardır. Bu $q$ ve $k = 2$ ile, @eq:anex-weyl içindeki parantez $\frac4N$'den küçüktür. Demek ki her $N$ için $\sum_{n \le N} e(n^2\alpha) = O_\varepsilon(N^{1/2 + \varepsilon})$ olur.
:::

::: pitfall pit:anex-weyl-small
Küçük $q$ için sınır zayıftır ve toplam gerçekten büyüktür. $\alpha = \frac13$ için $|S| \approx 0.577 N$ bulduk. Paydaları küçük kesirlere son derece yakın olan irrasyonel bir $\alpha$'nın toplamları, bazı $N$'ler için hemen hemen bu kadar büyüktür.
:::

@fig:anex-weyl, $k = 2$ ve $N = 60$ için $|S|$'yi $\alpha$'nın bir fonksiyonu olarak gösterir. Tepeler, paydaları küçük kesirlerdedir. $\frac aq$'da toplamın, uzunluğu $q$ olan yaklaşık $\frac Nq$ eşit bloğu vardır. Tek sayı olan bir $q$ asalı için bir blok, büyüklüğü $\sqrt q$ olan bir karesel Gauss toplamıdır; dolayısıyla yükseklik yaklaşık $\frac{N}{\sqrt q}$'dur.

::: figure fig:anex-weyl {fig=t3-anex-weyl width=0.9}
$0 \le \alpha \le 1$ için $\sum_{n \le 60} e(n^2\alpha)$'nın büyüklüğü. Kesikli çizgi $\sqrt{60} = 7.75$'tir. En yüksek tepeler $0$, $\frac14$, $\frac13$, $\frac23$, $\frac34$ ve $1$'dedir. $\frac12$'de terimler $(-1)^n$'dir ve toplam 0'dır.
:::

## Kuvvetlerin daha uzun toplamları

Büyük $k$ için Vinogradov'un yöntemi daha iyidir. Bu yöntem, $1 \le i \le k$ olan $k$ tane $x_1^i + \dots + x_s^i = x_{s + 1}^i + \dots + x_{2s}^i$ denkleminin, bütün $x_j \le N$ olan çözümlerinin $J_{s, k}(N)$ sayısını kullanır. @prop:anex-mean-square önermesindeki gibi bu sayı, $|\sum_{n \le N} e(\alpha_1 n + \dots + \alpha_k n^k)|^{2s}$'nin bütün katsayılar üzerinden ortalamasıdır. Bourgain, Demeter ve Guth [@bourgaindemeterguth2016], $s \ge 1$ ve $k \ge 2$ için $J_{s, k}(N) = O_{s, k, \varepsilon}(N^{s + \varepsilon} + N^{2s - k(k + 1)/2 + \varepsilon})$ olduğunu ispatladı. Bunu ispatsız ifade ediyoruz. @thm:anex-weyl gibi sonuçlarda bu, $2^{1 - k}$'nin yerine yaklaşık $\frac{1}{k(k - 1)}$ koyar ve bu, $k \ge 6$ için daha iyidir.

::: check chk:anex-weyl
1. $q = 985$ alır, $\varepsilon$'u ve sabiti göz ardı edersek, $k = 2$, $\alpha = \sqrt 2$ ve $N = 985$ için @thm:anex-weyl ne verir?
2. @thm:anex-weyl içindeki sınır hangi $q$'lar için aşikârdır?
:::
