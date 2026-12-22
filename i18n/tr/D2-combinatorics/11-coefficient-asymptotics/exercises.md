---
title: Alıştırmalar
source: content/D2-combinatorics/11-coefficient-asymptotics/exercises.md
source_hash: "0651c2bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:acf-growth-small {level=1}
Her dizinin üstel büyüme hızını @def:acf-growth-rate ile ya da @lem:acf-ratio ile bulun.

1. $a_n = n^5 2^n + 3^n / n$.
2. $a_n = \binom{4n}{n}$.
3. $a_n = 2^n \cos(n\pi/3)$.
4. $a_n = n!/(2n)!$ ve $a_n = (n!)^2/(2n)!$.
:::

::: exercise exr:acf-dominant-pole {level=1}
Her fonksiyonun baskın tekilliklerini ve katsayılarının asimptotik biçimini @thm:acf-rational-asymptotics ile bulun.

1. $\dfrac{1}{1 - 3x + 2x^2}$.
2. $\dfrac{1 + x}{(1 - 2x)^3 (1 + 3x)}$.
3. $\dfrac{1}{(1 - x)(1 - x^2)}$, yani her parçası 1 ya da 2 olan bölüntüler. Kesin sayı olan $\lfloor n/2 \rfloor + 1$ ile karşılaştırın.
:::

::: exercise exr:acf-factorial-bound {level=1}
1. @thm:acf-saddle-bound eşitsizliğini $A(r) = e^{r}$ ile ve $r = n/2$, $r = n$, $r = 2n$ için kullanarak $1/n!$ değerini sınırlayın ve üç sınırı $n = 10$ için karşılaştırın.
2. $2^n/n!$ değerini sınırlamak için $A(r) = e^{2r}$ kullanın ve en iyi $r$ değerini bulun.
3. $A(r) = (1 + r)^m \le e^{mr}$ ile $\binom{m}{n} \le (em/n)^n$ olduğunu gösterin.
:::

::: exercise exr:acf-fibonacci-error {level=2 compute=true}
1. $1/(1 - x - x^2)$ fonksiyonunun katsayılarının kesin biçimini basit kesirlere ayırarak bulun ve $F_{n+1} - \varphi^{n+1}/\sqrt5$ farkının $\pm \varphi^{-n-1}/\sqrt5$ olduğunu gösterin.
2. Tribonacci sayılarının serisi $x/(1 - x - x^2 - x^3)$ ifadesidir. $1 - x - x^2 - x^3$ polinomunun baskın kökünü Newton yöntemiyle altı basamak doğrulukla bulun ve @eq:acf-rational içindeki sabiti hesaplayın.
3. Formülünüzü $n \le 30$ için $0, 1, 1, 2, 4, 7, 13, 24, \dots$ kesin tribonacci sayılarıyla karşılaştırın. En yakın tam sayı her zaman doğru mu?
:::

::: exercise exr:acf-surjections {level=2 compute=true}
1. Sabit bir $k$ için $[n] \to [k]$ örten fonksiyonlarının sayısı $k! \, S(n, k)$ olur. İçerme ve dışlama ilkesinden, $n \to \infty$ iken $k! \, S(n, k) \sim k^n$ olduğunu gösterin.
2. $[n]$ kümesinin, her bloğu en az 2 elemanlı sıralı küme bölüntülerinin üstel üreteç fonksiyonu $1/(2 + z - e^z)$ ifadesidir. Baskın tekilliğinin $e^\rho = 2 + \rho$ denkleminin pozitif kökü olan $\rho \approx 1.14619$ olduğunu ve sayının $n!/\bigl((1 + \rho)\rho^{n+1}\bigr)$ ifadesine asimptotik olduğunu gösterin.
3. Sayılar $1, 0, 1, 1, 7, 21, 141, 743, 5699, \dots$ biçimindedir. Bunları $n = 5$, $10$ ve $20$ için formülle karşılaştırın.
:::

::: exercise exr:acf-no-short-cycles {level=2}
1. $[n]$ kümesinin, uzunluğu 1 ya da 2 olan hiçbir devri bulunmayan permütasyonlarının üstel üreteç fonksiyonunun $e^{-z - z^2/2}/(1 - z)$ olduğunu gösterin.
2. Bu permütasyonların sayısı $a_n$ olsun. Her $r > 1$ için $a_n / n! = e^{-3/2} + O(r^{-n})$ olduğunu, dolayısıyla $a_n \sim n! \, e^{-3/2}$ olduğunu gösterin. $a_n$, @prop:acf-derangements önermesindeki düzensiz permütasyonlarda olduğu gibi, $n! \, e^{-3/2}$ değerine en yakın tam sayı mıdır? $n = 5$ ve $n = 10$ için deneyin.
3. Sonucu, uzunluğu en çok $m$ olan hiçbir devri bulunmayan permütasyonlara genelleyin.
:::

::: exercise exr:acf-bell-bound {level=2}
1. @prop:acf-bell-bound sonucunu eyer noktası yerine $r = \log n$ ile kullanarak $n \ge 2$ için $B_n \le n! \, e^{n - 1}/(\log n)^n$ olduğunu gösterin.
2. @prop:acf-partition-lower ispatındaki $\log n! \le \log n + n \log n - n + 1$ eşitsizliğiyle $B_n \le n \, (n/\log n)^n$ sonucunu çıkarın.
3. Bu sınırı $B_{10} = 115\,975$ ile ve eyer noktasındaki sınırla karşılaştırın.
:::

::: exercise exr:acf-motzkin-growth {level=2}
1. Bir Motzkin yolu üç harfli bir alfabe üzerinde bir kelime olduğundan $M_n \le 3^n$ olduğunu gösterin.
2. @eq:smb-motzkin içindeki $M_n = \sum_k \binom{n}{2k} C_k$ eşitliğini, @ex:acf-catalan-growth içindeki alt sınırı ve $\sum_k \binom{n}{2k} 4^k = \bigl(3^n + (-1)^n\bigr)/2$ eşitliğini kullanarak $M_n \ge (3^n - 1)/\bigl(2(n + 1)^2\bigr)$ olduğunu gösterin.
3. Büyüme hızının 3 olduğu sonucuna varın ve @ex:acf-motzkin ile karşılaştırın.
:::

::: exercise exr:acf-saddle-variance {level=3}
$a_n \ge 0$ olsun ve $A$'nın en az iki katsayısı sıfırdan farklı olsun. $A(r)$ serisi $0 < r < R$ için yakınsasın.

1. @eq:acf-saddle-variance eşitliğini ispatlayın ve $a(r)$ fonksiyonunun artan olduğunu çıkarın.
2. $R = \infty$ olsun ve $A$ bir polinom olmasın. $r \to \infty$ iken $a(r) \to \infty$ olduğunu gösterin; böylece her $n$ için eyer noktası vardır.
3. Karmaşık katsayılar için @eq:acf-cauchy ifadesinden $\lvert a_n \rvert \le \max_{\lvert z \rvert = r} \lvert A(z) \rvert / r^n$ olduğunu gösterin.
:::

::: exercise exr:acf-central-binomial {level=3}
Eyer noktası yöntemini, fonksiyonun $n$'ye bağlı olduğu $\binom{2n}{n} = [z^n] (1 + z)^{2n}$ ifadesine uygulayın.

1. Eyer noktasının $r = 1$ olduğunu, $b(1) = n/2$ olduğunu ve @eq:acf-saddle-estimate tahmininin $4^n/\sqrt{\pi n}$ verdiğini gösterin.
2. $\lvert (1 + e^{i\theta})/2 \rvert^{2n} = \cos^{2n}(\theta/2)$ yazın ve tahmini @cor:acf-stirling ispatındaki gibi ispatlayın.
3. Aynısını $\binom{3n}{n} = [z^n](1 + z)^{3n}$ için yapın.
:::

::: exercise exr:acf-involutions {level=3 compute=true}
$t_n$, $[n]$ kümesinin involüsyonlarının sayısı olsun ve $r$, $r + r^2 = n$ denkleminin pozitif kökü olsun.

1. $r = \sqrt n - \tfrac12 + \tfrac{1}{8\sqrt n} + O(1/n)$ olduğunu gösterin.
2. Bu $r$ değerini @eq:acf-saddle-estimate içine koyun ve Stirling formülünü kullanarak $t_n \sim (n/e)^{n/2} e^{\sqrt n}/(\sqrt2 \, e^{1/4})$ olduğunu gösterin.
3. Bu biçimin $t_n$'ye oranını $n = 10, 100, 1000$ için hesaplayın ve @eq:acf-saddle-estimate için bulunan oranla karşılaştırın.
:::

::: exercise exr:acf-schroeder {level=3}
1. $\rho = 3 - 2\sqrt2$ için $1 - 6x + x^2 = (1 - x/\rho)(1 - \rho x)$ yazın.
2. @thm:acf-transfer teoremini @eq:smb-schroeder üzerinde kullanarak $1, 2, 6, 22, 90, \dots$ Schröder sayılarının, $c = \sqrt{1 - \rho^2}/(4\rho\sqrt\pi) \approx 0.8099$ olmak üzere $c \, (3 + 2\sqrt2)^n n^{-3/2}$ ifadesine asimptotik olduğunu gösterin.
3. Küçük Schröder sayıları, $n \ge 1$ için bunların yarısıdır. Asimptotik biçimleri nedir?
:::

::: exercise exr:acf-fubini-poles {level=3 compute=true}
@prop:acf-surjections içindeki sıralı küme bölüntülerinin asimptotik açılımında başka terimler de vardır.

1. $1/(2 - e^z)$ fonksiyonunun her $z_k = \log 2 + 2\pi i k$ kutbunun basit olduğunu ve $(1 - z/z_k) A(z) \to 1/(2 z_k)$ olduğunu gösterin.
2. $z_{\pm 1}$ kutuplarının $a_n/n!$ değerine $\mathrm{Re}\bigl(z_1^{-n-1}\bigr)$ kadar katkı yaptığını çıkarın ve bunu $n \le 10$ için @prop:acf-surjections içindeki hatayla karşılaştırın.
3. Hatanın işaretlerini $\arg z_1 \approx 1.461$ değeriyle açıklayın.
:::

::: exercise exr:acf-distinct-parts {level=3 compute=true}
$q(n)$, $n$ sayısının parçaları birbirinden farklı olan bölüntülerinin sayısı olsun ve serisi $Q(r) = \prod_m (1 + r^m)$ olsun.

1. $\log(1 + e^{-xt})$ ifadesi $x$'e göre azaldığından, $\sum_{k \ge 1} (-1)^{k+1}/k^2 = \pi^2/12$ eşitliğini kullanarak $\log Q(e^{-t}) \le \int_0^\infty \log(1 + e^{-xt}) \, dx = \pi^2/(12t)$ olduğunu gösterin.
2. $q(n) \le e^{\pi\sqrt{n/3}}$ sonucunu çıkarın.
3. Asimptotik biçim $q(n) \sim e^{\pi\sqrt{n/3}}/(4 \cdot 3^{1/4} n^{3/4})$ ifadesidir. Bunu $q(100) = 444\,793$ ile karşılaştırın.
:::

::: exercise exr:acf-flajolet-odlyzko {level=4 source=flajoletodlyzko1990}
Flajolet ve Odlyzko, transfer teoremini tüm $(1 - z)^{-\alpha}$ kuvvetleri için ve $\log$ çarpanları için ispatladılar.

1. Bir Delta bölgesinde $A(z) = O\bigl((1 - z)^{-\alpha}\bigr)$ için onların teorem ifadesini okuyun ve $a_n = O(n^{\alpha - 1})$ sonucu için bir diskin neden yetmeyeceğini açıklayın.
2. Teoremi, katsayılarının açılımıyla birlikte $-\log(1 - z)/\sqrt{1 - z}$ fonksiyonuna uygulayın.
3. Onların makalesinde tekilliğin cebirsel olmadığı bir örnek bulun ve sonucunu yazın.
:::

::: exercise exr:acf-hayman {level=4 source=hayman1956}
Hayman'ın makalesi Stirling formülünü bir fonksiyon sınıfına genişletir.

1. @thm:acf-saddle-point içindeki üç koşulu $e^{z + z^2/2}$ için $\delta(r) = r^{-4/5}$ ile yazın ve sağlandıklarını kontrol edin.
2. $1/(1 - z)$ fonksiyonunun kabul edilebilir olmadığını gösterin ve bu bozulmayı @eq:acf-saddle-variance ile açıklayın.
3. Hayman ayrıca, kabul edilebilir bir fonksiyonun uygun biçimde normalleştirilmiş katsayılarının normal dağılıma uyduğunu ispatladı. Bu sonucu yazın ve P1 içindeki merkezî limit teoremiyle ilişkilendirin.
:::

::: exercise exr:acf-erdos {level=4 source=erdos1942}
Erdős, @thm:acf-partition-log için temel bir ispat verdi.

1. $P(x)$ çarpımının logaritmik türevini alarak $n \, p(n) = \sum_{k=1}^n \sigma(k) \, p(n - k)$ olduğunu ispatlayın.
2. Onun tümevarımını izleyerek, $c = \pi \sqrt{2/3}$ için yeterince büyük $n$'de $p(n) \ge e^{(c - \varepsilon)\sqrt n}$ olduğunu ispatlayın.
3. Erdős ayrıca bilinmeyen bir $a$ sabitiyle $p(n) \sim a \, e^{c\sqrt n}/n$ olduğunu ispatladı. Hardy ve Ramanujan hangi sabiti buldular?
:::

::: exercise exr:acf-hardy-ramanujan {level=4 source=hardyramanujan1918}
Hardy ve Ramanujan, $p(n)$ için bir asimptotik seri verdiler ve onu P. A. MacMahon'un değerleriyle kontrol ettiler.

1. Serilerinin ilk terimini $\lambda_n = \sqrt{n - 1/24}$ için $\frac{d}{dn} e^{C\lambda_n}/\lambda_n$ ile yazın ve bunun @eq:acf-hardy-ramanujan sonucunu gerektirdiğini gösterin.
2. İlk terimi $n = 100$ ve $n = 200$ için hesaplayın ve $p(100)$ ile $p(200)$ değerleriyle karşılaştırın.
3. Onların raporuna göre serilerinin kaç terimi $p(200)$ değerini tam olarak verir?
:::
