---
title: "Gerçek karakterler"
source: content/T3-analytic-number-theory/05-primes-in-progressions/04-anpr-real.md
source_hash: "711571b1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek bir karakter yalnızca $1$, $-1$ ve 0 değerlerini alır. Yeni fikir, $L(s, \chi)$'ye değil $\zeta(s) L(s, \chi)$'ye bakmaktır. Bunun katsayıları şu sayılardır:
$$ r(n) = \sum_{d \mid n} \chi(d) . $$ {#eq:anpr-r}
$\chi_{-4}$ için ilk değerler $1, 1, 0, 1, 2, 0, 0, 1, 1$'dir. Hiçbir değer negatif değildir ve 1, 4 ve 9 kareleri için $r(n) = 1$'dir. @prop:sqs-r2 gereğince $a^2 + b^2 = n$ olan $(a, b)$ tam sayı çiftlerinin sayısı $4 r(n)$'dir, dolayısıyla burada iki olgu da açıktır. Bunlar her gerçek karakter için geçerlidir (@fig:anpr-positivity).

::: figure fig:anpr-positivity {fig=t3-anpr-positivity width=0.95}
$n \le 60$ için $\chi_{-4}$'ün $r(n)$ sayıları. Üzerinde nokta olan dolu çubuklar karelerdir ve orada $r(n) \ge 1$'dir.
:::

::: lemma lem:anpr-positive (Katsayılar negatif değildir)
$\chi$, ilkel olan veya olmayan, $q$ modülünde gerçek bir karakter olsun. O zaman bütün $n \ge 1$ için $r(n) \ge 0$ ve bütün $m \ge 1$ için $r(m^2) \ge 1$'dir.
:::

::: proof
$\chi$ çarpımsal olduğundan $r$ de çarpımsaldır (@thm:arf-multiplicative-sum). Bir asal kuvveti için $r(p^k) = 1 + \chi(p) + \cdots + \chi(p)^k$ olur. $\chi(p) = 1$ ise bu, $k + 1$'dir. $\chi(p) = 0$ ise 1'dir; bu, $p \mid q$ asallarının durumudur. $\chi(p) = -1$ ise $k$ çift sayı olduğunda 1, tek sayı olduğunda 0'dır. Demek ki her zaman $r(p^k) \ge 0$ ve $k$ çift sayı ise $r(p^k) \ge 1$'dir. Bir karenin bütün üsleri çift sayıdır.
:::

## Alt sınır

$L(1, \chi)$ 0 olsaydı veya 0'a yakın olsaydı, $r(n)$ sayıları ortalamada küçük olurdu, çünkü $r(n)$'nin ortalama değeri $L(1, \chi)$'dir. Ama kareler, başka hiçbir terimin götüremeyeceği pozitif bir katkı verir. İkisini karşılaştırmak için, toplamı $n = x$ yakınında pürüzsüz biçimde kesen $e^{-n/x}$ ağırlıklarını kullanıyoruz.

| $\chi_{-163}$ | $x = 10$ | $x = 100$ | $x = 1000$ |
| --- | --- | --- | --- |
| $\sum r(n) e^{-n/x}$ | $2.398$ | $24.107$ | $245.568$ |
| $x L(1, \chi)$ | $2.461$ | $24.607$ | $246.069$ |

İki satır arasındaki fark yaklaşık $\frac12$ veya daha azdır. @fig:anpr-lower-bound ile gösterildiği gibi, kareler toplamı en az $\sqrt x$ büyüklüğünde olmaya zorlar.

::: theorem thm:anpr-lower-bound (1 noktasında bir alt sınır)
$\chi \ne \chi_0$, ilkel olan veya olmayan, $q$ modülünde gerçek bir karakter olsun. O zaman
$$ L(1, \chi) \ge \frac{c}{\sqrt q \, \log q} \qquad \text{burada } c = \frac{1}{16 e^2} > \frac{1}{119} . $$ {#eq:anpr-lower-bound}
:::

::: proof
$x > 0$ ve $S(x) = \sum_{n \ge 1} r(n) e^{-n/x}$ olsun. $|r(n)| \le n$ olduğundan seri yakınsar.

*Adım 1: alttan bir sınır.* @lem:anpr-positive gereğince kare olmayan bütün $n$'leri ve $x$'ten büyük bütün kareleri atabiliriz. $x \ge 1$ için
$$ S(x) \ge \sum_{m \le \sqrt x} e^{-m^2/x} \ge \frac{\lfloor \sqrt x \rfloor}{e} \ge \frac{\sqrt x}{2e} . $$ {#eq:anpr-squares-below}

*Adım 2: bir formül.* $n = dm$ yazın. $\sum_d \sum_m \chi(d) e^{-dm/x}$ çift katlı serisi mutlak yakınsar, dolayısıyla önce $m$ üzerinden toplayabiliriz. Bu bir geometrik seridir ve
$$ S(x) = \sum_{d = 1}^\infty \frac{\chi(d)}{e^{d/x} - 1} = \sum_{d = 1}^\infty \chi(d) \Big( \frac xd + h\Big( \frac dx \Big) \Big) , \qquad h(u) = \frac{1}{e^u - 1} - \frac1u . $$
$\sum \frac{\chi(d)}{d}$ serisi $L(1, \chi)$'ye yakınsar. Demek ki
$$ S(x) = x L(1, \chi) + E(x) , \qquad E(x) = \sum_{d = 1}^\infty \chi(d) \, h\Big( \frac dx \Big) . $$ {#eq:anpr-smooth}

*Adım 3: $h$ fonksiyonu artandır.* $h'(u) = \frac{1}{u^2} - \frac{e^u}{(e^u - 1)^2} = \frac{1}{u^2} - \frac{1}{4 \sinh^2(u/2)} > 0$ olur, çünkü $v > 0$ için $\sinh v > v$'dir. $e^u = 1 + u + \frac{u^2}{2} + \cdots$ eşitliğinden, $u \to 0$ için $h(u) \to -\frac12$ ve $u \to \infty$ için $h(u) \to 0$ buluruz. Demek ki $-\frac12 < h(u) < 0$'dır.

*Adım 4: hata.* $A(d) = \sum_{j \le d} \chi(j)$ ve $M = 2 \sqrt q \log q$ olsun. @thm:anch-polya-vinogradov gereğince $|A(d)| \le M$'dir. $h_d = h(d/x)$ yazın. Kısmi toplama şunu verir:
$$ \sum_{d \le D} \chi(d) h_d = A(D) h_D - \sum_{d < D} A(d) (h_{d + 1} - h_d) . $$
Bütün $h_{d + 1} - h_d$ farkları pozitiftir ve $h_D < 0$'dır. Demek ki mutlak değer en çok $M |h_D| + M (h_D - h_1) = -M h_1 \le \frac M2$'dir. $D \to \infty$ için bu, her $x > 0$ için $|E(x)| \le \sqrt q \log q$ verir.

*Adım 5: $x$'in seçimi.* 1, 2 ve 4. adımlar, $x \ge 1$ için $x L(1, \chi) \ge \frac{\sqrt x}{2e} - \sqrt q \log q$ verir. $\sqrt x = 4e \sqrt q \log q$ seçin. Gerçek bir $\chi \ne \chi_0$ karakteri yalnızca $q \ge 3$ için vardır, dolayısıyla $x > 1$'dir. O zaman sağ taraf $2 \sqrt q \log q - \sqrt q \log q = \sqrt q \log q$ olur. $x = 16 e^2 q \log^2 q$'ya böleriz ve @eq:anpr-lower-bound sınırını elde ederiz.
:::

$c$ sabiti bildiğimiz bir sayıdır. Böyle bir sabite etkin denir. $\chi_{-163}$ için sınır $0.000130$, gerçek değer ise $0.246069$'dur. $|D| \le 3000$ olan bütün temel diskriminantlar için $L(1, \chi_D)$'nin en küçük değeri $D = -163$'te alınan $0.246069\ldots$'dur. Her $\varepsilon > 0$ için bir $L(1, \chi) \ge c_\varepsilon q^{-\varepsilon}$ sınırı geçerlidir. Bölüm 8 bunu ispatlar, ama $\varepsilon < \frac12$ olduğunda o ispattaki $c_\varepsilon$ sabitini kimse hesaplayamaz.

::: figure fig:anpr-lower-bound {fig=t3-anpr-lower-bound width=0.9}
$\chi_{-163}$ için $S(x)$ toplamı (noktalar) ve $x L(1, \chi)$ doğrusu (düz çizgi). Kesikli eğri, $e^{-m^2/x}$'in kareler üzerinden toplamıdır; bu toplam $S(x)$'ten küçüktür ve büyüklüğü $\sqrt x$ kadardır. Daha küçük bir $L(1, \chi)$, uzun bir $x$ aralığında doğruyu kesikli eğrinin altına iterdi.
:::

::: theorem thm:anpr-nonvanishing (1 noktasında sıfır yoktur)
$q \ge 1$ olsun ve $\chi \ne \chi_0$, $q$ modülünde bir karakter olsun. O zaman $L(1, \chi) \ne 0$'dır.
:::

::: proof
$\chi$ karmaşık ise bu, @prop:anpr-complex önermesidir. $\chi$ gerçek ise @thm:anpr-lower-bound gereğince $L(1, \chi) > 0$'dır.
:::

## Landau lemmasıyla ikinci bir ispat

Yalnızca $L(1, \chi) \ne 0$ olduğunu istiyorsak ve bir sınır istemiyorsak daha kısa bir yol vardır. $\sigma > 1$ için, $r(n) \ge 0$ olmak üzere, $F(s) = \zeta(s) L(s, \chi) = \sum r(n) n^{-s}$ olsun. $L(1, \chi) = 0$ olduğunu varsayalım. Bu sıfır, $\zeta(s)$'nin $s = 1$'deki kutbunu götürür, dolayısıyla $F$, $\sigma > 0$ için holomorftur. Şimdi Landau lemması (@thm:ands-landau, @rem:ands-landau-use) katsayıları $r(n) \ge 0$ olan bir seriye uygulanır. Lemma, serinin bütün $s > 0$ için yakınsadığını söyler. $s = \frac12$ alın. @lem:anpr-positive gereğince $\sum \frac{r(n)}{\sqrt n} \ge \sum \frac{r(m^2)}{m} \ge \sum \frac1m = \infty$ olur. Bu bir çelişkidir, dolayısıyla $L(1, \chi) \ne 0$'dır. Bunun nedeni yine karelerdir, ama lemma bir sayı vermez.

::: check chk:anpr-real
1. $\chi_{-4}$ için $r(45)$ ve $r(50)$'yi asal çarpanlardan hesaplayın ve iki kare toplamlarıyla kontrol edin.
2. İlkel bir karakter için @thm:anch-polya-vinogradov içindeki sabit 2 yerine 1'dir. O zaman ispat hangi $c$'yi verir?
3. @thm:anpr-lower-bound teoreminin ispatı, $\chi$'nin gerçek olduğunu nerede kullanır?
:::
