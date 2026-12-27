---
title: "Vaughan özdeşliği"
source: content/T3-analytic-number-theory/09-exponential-sums/06-anex-vaughan.md
source_hash: "9b214f01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $\Lambda(n)$ çarpanı pürüzsüz değildir, dolayısıyla komşu terimleri karşılaştıramayız. Ama $\Lambda(n) = \sum_{d \mid n} \mu(d) \log \frac nd$'dir (@ex:arf-mangoldt-inversion). Küçük bir $d$ böleni için $m = \frac nd$ sayıları uzun bir aralığı doldurur ve $m$ üzerinden toplam geometriktir. $N$'ye yakın $d$ için yalnız birkaç $m$ vardır ve bu yöntem işe yaramaz. Vaughan özdeşliği, $d$'nin büyük olduğu kısmın yerine, yapısı başka olan bir toplam koyar.

## Özdeşlik

Bir $f$ aritmetik fonksiyonu ve bir $U \ge 1$ sayısı için $n \le U$ ise $f_{\le U}(n) = f(n)$, $n > U$ ise 0 olsun; $f_{> U} = f - f_{\le U}$ olsun.

::: theorem thm:anex-vaughan (Vaughan özdeşliği)
$U, V \ge 1$ olsun. Her $n \ge 1$ tam sayısı için
$$ \Lambda(n) = \Lambda_{\le U}(n) + \sum_{\substack{d \mid n \\ d \le V}} \mu(d) \log \frac nd - \sum_{\substack{md \mid n \\ m \le U, \ d \le V}} \Lambda(m) \mu(d) + \sum_{\substack{mk = n \\ m > U, \ k > V}} \Lambda(m) \sum_{\substack{d \mid k \\ d > V}} \mu(d) . $$ {#eq:anex-vaughan}
:::

::: proof
Evrişim değişmeli ve birleşmelidir (@prop:arf-convolution-rules) ve $\mu * \mathbf 1 = \delta$'dır; burada $\delta$, $\delta(1) = 1$ ve $n > 1$ için $\delta(n) = 0$ olan fonksiyondur. $\log = \mathbf 1 * \Lambda_{\le U} + \mathbf 1 * \Lambda_{> U}$ olduğundan, $\mu_{\le V} * \log$ fonksiyonu $\mu_{\le V} * \mathbf 1 * \Lambda_{\le U} + \mu_{\le V} * \mathbf 1 * \Lambda_{> U}$'dur. Burada $\mu_{\le V} * \mathbf 1 = \delta - \mu_{> V} * \mathbf 1$'dir. Demek ki son terim $\Lambda_{> U} - \mu_{> V} * \mathbf 1 * \Lambda_{> U}$'dur. $\Lambda_{> U}$'yu çekin ve $\Lambda_{\le U}$'yu ekleyin:
$$ \Lambda = \Lambda_{\le U} + \mu_{\le V} * \log - \Lambda_{\le U} * \mu_{\le V} * \mathbf 1 + \Lambda_{> U} * (\mu_{> V} * \mathbf 1) . $$
Bu, @eq:anex-vaughan özdeşliğidir. $\mu_{> V} * \mathbf 1$ fonksiyonu her $k \le V$'de 0'dır, dolayısıyla son toplamda yalnız $k > V$ ortaya çıkar.
:::

Bu, **Vaughan özdeşliği**dir (Vaughan's identity). $U$ ve $V$ sayıları serbesttir. $n > U$ için ilk terim 0'dır. $n \le U$ için ilk terim $\Lambda(n)$'dir ve öbür üç terimin toplamı 0'dır. Örneğin $U = 3$, $V = 4$ ve $n = 25$ olsun. İkinci terim $\log 25$'tir, çünkü 5 böleni onun için fazla büyüktür. Üçüncüsü 0, dördüncüsü $\Lambda(5) \mu(5) = -\log 5$'tir. Toplam $\log 5 = \Lambda(25)$'tir.

$\mu$ için özdeşliğin biçimi farklıdır.

::: lemma lem:anex-vaughan-mobius (Möbius fonksiyonu için özdeşlik)
$U, V \ge 1$ olsun. Her $n \ge 1$ tam sayısı için
$$ \mu(n) = \mu_{\le U}(n) + \mu_{\le V}(n) - \sum_{\substack{md \mid n \\ m \le U, \ d \le V}} \mu(m) \mu(d) + \sum_{\substack{mk = n \\ m > U, \ k > V}} \mu(m) \sum_{\substack{d \mid k \\ d > V}} \mu(d) . $$ {#eq:anex-vaughan-mobius}
:::

::: proof
$(\mu - \mu_{\le U}) * (\mu - \mu_{\le V}) * \mathbf 1$'i açın ve $\mu * \mathbf 1 = \delta$'yı kullanın. $\mu - \mu_{\le V} - \mu_{\le U} + \mu_{\le U} * \mu_{\le V} * \mathbf 1$ elde ederiz. Sol taraf $\mu_{> U} * (\mu_{> V} * \mathbf 1)$'dir.
:::

Logaritma yoktur ve $n > \max(U, V)$ için yalnız son iki terim kalır.

## İki tür toplam

@eq:anex-vaughan özdeşliğini $e(n\alpha)$ ile çarpın ve $n \le N$ üzerinden toplayın. Sonuç, dört toplamın toplamıdır. İkinci ile üçüncünün biçimi şudur:
$$ \sum_{d \le D} a_d \sum_{m \le N/d} g(m) \, e(dm\alpha) $$ {#eq:anex-type-one}
Burada ya $g = \log$ ve $D = V$ ya da $g = 1$ ve $D = UV$'dir. Buna **I. tip toplam** (type I sum) denir. Dördüncü toplamın biçimi şudur:
$$ \sum_{\substack{mn \le N \\ m > U, \ n > V}} a_m b_n \, e(mn\alpha) $$ {#eq:anex-type-two}
Burada $a_m$ ve $b_n$ keyfî sayılardır. Buna **II. tip toplam** (type II sum) denir. İki değişken de büyüktür. @fig:anex-type-sums iki bölgeyi gösterir.

::: figure fig:anex-type-sums {fig=t3-anex-type-sums width=0.9}
$mn \le N$ hiperbolünün altındaki noktalar. Sol: bir I. tip toplamda $d$ değişkeni küçüktür ve her satır $m$'de uzun bir aralıktır. Sağ: bir II. tip toplamda $m > U$ ve $n > V$'dir; şeritler $M < m \le 2M$ bloklarıdır.
:::

::: lemma lem:anex-type-one (I. tip)
$a$ ve $q \ge 1$ tam sayılar, $\gcd(a, q) = 1$ olmak üzere $|\alpha - \frac aq| \le \frac{1}{q^2}$ olsun. $N, D \ge 1$ tam sayılar ve $a_1, \dots, a_D$, $|a_d| \le A$ olan karmaşık sayılar olsun. O zaman
$$ \sum_{d \le D} |a_d| \, \Big|\sum_{m \le N/d} e(dm\alpha) \Big| \le 6A \Big( \frac Nq + D + q \Big) \log 8qD . $$ {#eq:anex-type-one-bound}
$e(dm\alpha)$ yerine $\log m \; e(dm\alpha)$ konursa sınıra $2 \log N$ çarpanı gelir.
:::

::: proof
@lem:anex-geometric gereğince iç toplam mutlak değerce en çok $\min(\frac Nd, \frac{1}{2 \lVert d\alpha \rVert})$'dır. @lem:anex-sum-minima (b)'yi $X = N$ ve $M = D$ ile kullanın. $\log m$ çarpanı için kısmi toplama kullanın. Bütün $y \le Y$ için $|\sum_{m \le y} z_m| \le Z$ ise $|\sum_{m \le Y} z_m \log m| \le 2 Z \log Y$ olur, çünkü $\log m$, 0'dan başlayıp en çok $\log Y$'ye kadar artar.
:::

::: lemma lem:anex-type-two (II. tip)
$\alpha$, $a$ ve $q$, @lem:anex-type-one lemmasındaki gibi olsun. $M$ ve $N$, $1 \le M \le N$ olan tam sayılar olsun; $M < m \le 2M$ için $a_m$ ve $1 \le n \le \frac NM$ için $b_n$ karmaşık sayılar olsun. O zaman
$$ \Big|\sum_{M < m \le 2M} \ \sum_{n \le N/m} a_m b_n \, e(mn\alpha) \Big|^2 \le 3 \sum_m |a_m|^2 \sum_n |b_n|^2 \Big( \frac Nq + M + \frac NM + q \Big) \log 8q . $$ {#eq:anex-type-two-bound}
:::

::: proof
$m$'ye göre Cauchy-Schwarz eşitsizliği gereğince sol taraf en çok şudur:
$$ \sum_m |a_m|^2 \sum_{M < m \le 2M} \Big|\sum_{n \le N/m} b_n \, e(mn\alpha) \Big|^2 = \sum_m |a_m|^2 \sum_{n, n'} b_n \overline{b_{n'}} \sum_{m \in I(n, n')} e(m (n - n') \alpha) . $$
Burada $I(n, n')$, $M < m \le \min(2M, \frac Nn, \frac{N}{n'})$ olan tam sayıların kümesidir. Bu bir aralıktır ve $mn \le N$ koşulunun yaptığı tek şey budur. @lem:anex-geometric gereğince iç toplam mutlak değerce en çok $\min(M, \frac{1}{2 \lVert (n - n') \alpha \rVert})$'dır. Şimdi $|b_n b_{n'}| \le \frac12 |b_n|^2 + \frac12 |b_{n'}|^2$'dir ve sınır $n$ ile $n'$'ye göre simetriktir. Demek ki üç katlı toplam en çok şudur:
$$ \sum_n |b_n|^2 \cdot \max_n \sum_{n' \le N/M} \min\Big( M, \frac{1}{2 \lVert (n - n') \alpha \rVert} \Big) \le \sum_n |b_n|^2 \Big( \frac{N}{Mq} + 1 \Big) (3M + q \log 8q) $$
Burada @lem:anex-sum-minima (a) kullanıldı. Çarpımı açın ve $\log 8q \ge 1$'i kullanın.
:::

Lemma, $a_m$ ve $b_n$'nin yalnız kareler ortalamalarına gerek duyar. Ama $M$, 1'e ya da $N$'ye yakınsa sınır aşikârdır. $m > U$ ve $n > V$'ye bu yüzden ihtiyacımız vardır.

::: pitfall pit:anex-hyperbola-condition
Bir II. tip toplam iki toplamın çarpımı değildir, çünkü $mn \le N$ değişkenleri birbirine bağlar. @lem:anex-type-two içinde bu, yalnızca bir aralığı kısaltır. Ama koşul atılamaz; bloktaki bütün $m$'ler için $n \le \frac NM$ koşuluyla da değiştirilemez.
:::

Dört toplamın toplamı $\sum_{n \le N} \Lambda(n) e(n\alpha)$ olmalıdır ve bu, bir program için iyi bir testtir.

::: algorithm alg:anex-vaughan-split (Asallar üzerinden bir toplamın dört parçası)
**Girdi:** $N, U, V \ge 1$ tam sayıları ve bir $\alpha$ gerçek sayısı.

1. $n \le N$ için $\Lambda(n)$ ve $\mu(n)$'yi bir elekle hesaplayın.
2. $d \le V$ için, bütün $m \le \frac Nd$ değerlerinde, ikinci parçaya $n = dm$'de $\mu(d) \log m$'yi ekleyin.
3. $m \le U$ ve $d \le V$ için $c(r) = \sum_{md = r} \Lambda(m) \mu(d)$'yi toplayın. $r$'nin bütün katlarında üçüncü parçadan $c(r)$'yi çıkarın.
4. $k > V$ için $g(k) = \sum_{d \mid k, \, d > V} \mu(d)$ olsun. $m > U$ için dördüncü parçaya $n = mk$'de $\Lambda(m) g(k)$'yi ekleyin.
5. Birinci parça $n \le U$ için $\Lambda(n)$'dir. Her parçayı $e(n\alpha)$ ile çarpın ve $n$ üzerinden toplayın.

**Çıktı:** toplamı $\sum_{n \le N} \Lambda(n) e(n\alpha)$ olan dört karmaşık sayı.
:::

::: check chk:anex-vaughan
1. $n = 6$ ve $U = V = 2$ için @eq:anex-vaughan içindeki dört terimi bulun.
2. Sınırlı katsayılar için @lem:anex-type-two içindeki en iyi sınırı hangi $M$ verir?
:::
