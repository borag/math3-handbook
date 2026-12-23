---
title: "Bir Dirichlet serisi nerede yakınsar"
source: content/T3-analytic-number-theory/01-dirichlet-series/03-ands-convergence.md
source_hash: "09980bb2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:ands-dirichlet-series (Dirichlet serisi)
$a_1, a_2, \dots$ karmaşık sayılar olsun. Katsayıları bunlar olan Dirichlet serisi, $s = \sigma + it$ karmaşık değişkenli $F(s) = \sum_{n = 1}^{\infty} a_n n^{-s}$ serisidir. $\sum_{n \le N} a_n n^{-s}$ kısmi toplamlarının bir limiti varsa seri $s$'de yakınsar.
:::

Bir kuvvet serisi bir diskte yakınsar ve içerideki her noktada mutlak yakınsar. Dirichlet serileri için bu tablonun iki parçası da değişir. Şu alterne seriye bakın:
$$ \sum_{n = 1}^{\infty} \frac{(-1)^{n + 1}}{n^s} = 1 - \frac{1}{2^s} + \frac{1}{3^s} - \frac{1}{4^s} + \cdots . $$ {#eq:ands-alternating}
Gerçek $s > 0$ için terimler, alterne işaretlerle, azalarak 0'a yakınsar, dolayısıyla seri yakınsar. $\sigma \le 0$ için terimler 0'a yakınsamaz ve seri ıraksar. Ama mutlak değerlerin serisi $\zeta(\sigma)$'dır ve bu $\sigma > 1$ gerektirir. $0 < \sigma \le 1$ şeridinde seri yalnızca işaretler sayesinde yaşar. $s = \frac12$'de $S_{1000} = 0.5891$ ve $S_{1001} = 0.6207$ kısmi toplamları $0.6049$ limitinin iki yanındadır. $s = -\frac15$'te $-1.5371$ ve $2.4448$'dirler. @fig:ands-half-planes aynısını üç karmaşık noktada gösterir.

::: figure fig:ands-half-planes {fig=t3-ands-half-planes width=1}
(a) Alterne seri $\sigma > 0$ için yakınsar (açık renkli) ve $\sigma > 1$ için mutlak yakınsar (koyu renkli). İşaretli üç noktada $t = 5$'tir. (b)-(d) Serinin bu noktalardaki, karmaşık düzlemde, sıralarına göre birleştirilmiş $S_1, \dots, S_{40}$ kısmi toplamları. (b) ve (c)'deki içi boş çember limittir.
:::

## Yarı düzlem ve açı

::: theorem thm:ands-convergence (Bir yarı düzlemde yakınsaklık)
$F(s) = \sum a_n n^{-s}$ Dirichlet serisi $s_0 = \sigma_0 + it_0$'da yakınsasın. Bu, koşullu yakınsaklık olabilir.

(a) Seri $\sigma > \sigma_0$ olan her $s$'de yakınsar. Her $0 < \alpha < \frac\pi2$ açısı için, $s_0$ ile $\lvert \arg(s - s_0) \rvert \le \alpha$ olan bütün $s$'lerden oluşan küme üzerinde düzgün yakınsar.

(b) $F$ fonksiyonu $\sigma > \sigma_0$ için holomorftur ve orada her $k \ge 1$ için $F^{(k)}(s) = \sum_{n = 1}^{\infty} \frac{(-\log n)^k a_n}{n^s}$'dir.
:::

::: proof
(a) $\varepsilon > 0$ olsun. $R(u) = \sum_{N < n \le u} a_n n^{-s_0}$ bütün $u > N$ için $\lvert R(u) \rvert \le \varepsilon$ koşulunu sağlayacak biçimde $N$ seçin. $w = s - s_0$'ın gerçek kısmı $\delta > 0$ olsun. $M > N$ için, $a_n n^{-s_0}$ katsayılarıyla, $f(u) = u^{-w}$ ile ve $m = N + 1$ ile kısmi toplama şunu verir:
$$ \sum_{N < n \le M} \frac{a_n}{n^s} = R(M) M^{-w} + w \int_{N + 1}^{M} R(u)\, u^{-w - 1}\, du . $$ {#eq:ands-tail}
Burada $\lvert u^{-w - 1} \rvert = u^{-\delta - 1}$ ve $\int_1^\infty u^{-\delta - 1}\, du = \frac1\delta$'dır. Demek ki $\lvert \arg w \rvert \le \alpha$ olduğunda
$$ \Big\lvert \sum_{N < n \le M} \frac{a_n}{n^s} \Big\rvert \le \varepsilon + \varepsilon\, \frac{\lvert w \rvert}{\delta} = \varepsilon \Big( 1 + \frac{1}{\cos \arg w} \Big) \le \varepsilon \Big( 1 + \frac{1}{\cos \alpha} \Big) , $$
olur. $N$ sayısı $s$'ye bağlı değildir. $s = s_0$'da toplam en çok $\varepsilon$'dur. Cauchy ölçütü gereğince seri küme üzerinde düzgün yakınsar. $\sigma > \sigma_0$ olan her $s$ böyle bir kümededir.

(b) $\sigma > \sigma_0$ yarı düzlemindeki bir kapalı disk üzerinde sürekli $\lvert \arg(s - s_0) \rvert$ fonksiyonunun bir en büyük değeri vardır ve bu değer $\frac\pi2$'den küçüktür. Demek ki (a) gereğince kısmi toplamlar her kapalı disk üzerinde düzgün yakınsar. @thm:cif-weierstrass gereğince limit holomorftur ve terim terim türev alabiliriz.
:::

$\frac{\lvert w \rvert}{\delta} = \frac{1}{\cos \arg w}$ çarpanı, bütün kaybettiğimizdir (@fig:ands-sector). $s$, $s_0$'dan uzakta $\sigma = \sigma_0$ doğrusuna yaklaştığında bu çarpan sınırsızdır. Daha iyi bir ispat bütün yarı düzlem üzerinde düzgün yakınsaklık verebilir mi? Sonraki örnek hayır der.

::: figure fig:ands-sector {fig=t3-ands-sector width=0.9}
(a) Köşesi $s_0$ olan, içinde yakınsaklığın düzgün olduğu açı. $w = s - s_0$ için $\lvert w \rvert$'nin $\delta$ gerçek kısmına oranı $1/\cos \arg w$'dir. (b) Açının bir fonksiyonu olarak bu oran.
:::

::: example ex:ands-not-uniform (Yarı düzlemde düzgün değil)
$F(s) = \sum_{n \ge 2} \frac{1}{n^s \log n}$ ve $s_0 = 1 + i$ olsun.

Seri $s_0$'da yakınsar. Bunu görmek için $n^{-1 - i}$'yi bir integralle karşılaştırın. $n \le u \le n + 1$ için $\lvert n^{-1 - i} - u^{-1 - i} \rvert \le \frac{2}{n^2}$'dir, çünkü $u^{-1 - i}$'nin türevinin mutlak değeri $\sqrt2\, u^{-2}$'dir. Ayrıca $\int_1^x u^{-1 - i}\, du = i(x^{-i} - 1)$ sınırlıdır. Demek ki $S(x) = \sum_{2 \le n \le x} n^{-1 - i}$ toplamları sınırlıdır. Kısmi toplama gereğince $\frac{1}{n^{1 + i} \log n}$'nin $x$'e kadar toplamı $\frac{S(x)}{\log x} + \int_2^x \frac{S(u)}{u \log^2 u}\, du$'dur ve bunun bir limiti vardır.

$s = 1$'de $\sum \frac{1}{n \log n}$ serisi integral testi gereğince ıraksar. Terimler pozitiftir, dolayısıyla $\sigma \to 1$ sağdan iken $F(\sigma)$ sınırsızdır. Yakınsaklık $\sigma > 1$ için düzgün olsaydı, $F$'nin kısmi toplamlarından biri, bütün bu $s$'lerde $F$'den en çok 1 kadar farklı olurdu. Ama bir kısmi toplam $s = 1$ yakınında sınırlıdır, $F$ ise değildir. Demek ki yakınsaklık $\sigma > 1$ için düzgün değildir. $1 + i$'deki bir açı 1 noktasından kaçınır.
:::

## İki apsis

$\sigma_c$, serinin yakınsadığı noktaların gerçek kısımlarının infimumu olsun. @thm:ands-convergence gereğince seri $\sigma > \sigma_c$ için yakınsar, $\sigma < \sigma_c$ için ise ıraksar. $\sigma_c$ sayısına serinin **yakınsaklık apsisi** (abscissa of convergence) denir. Seri her yerde yakınsıyorsa $\sigma_c = -\infty$, hiçbir yerde yakınsamıyorsa $\sigma_c = \infty$ koyarız. $\sigma = \sigma_c$ doğrusu üzerinde her ikisi de olabilir.

Mutlak yakınsaklık yalnızca $\sigma$'ya bağlıdır ve daha büyük bir $\sigma$ için daha iyidir. Demek ki, seri $\sigma > \sigma_a$ için mutlak yakınsayacak ve $\sigma < \sigma_a$ için mutlak yakınsamayacak biçimde bir $\sigma_a$ sayısı da vardır. Buna **mutlak yakınsaklık apsisi** (abscissa of absolute convergence) denir.

::: proposition prop:ands-abscissas (Apsislerin uzaklığı)
Her Dirichlet serisi için $\sigma_c \le \sigma_a \le \sigma_c + 1$'dir.
:::

::: proof
Mutlak yakınsaklık yakınsaklık verir, dolayısıyla $\sigma_c \le \sigma_a$'dır. İkinci eşitsizlik için seri $s_0$'da yakınsasın ve $\sigma > \sigma_0 + 1$ olsun. $a_n n^{-s_0}$ terimleri 0'a yakınsar, dolayısıyla bir $C$ sabiti için $\lvert a_n \rvert \le C n^{\sigma_0}$ olur. O zaman $\lvert a_n n^{-s} \rvert \le C n^{-(\sigma - \sigma_0)}$ olur ve $\sum n^{-(\sigma - \sigma_0)}$ yakınsar.
:::

Alterne seri için $\sigma_c = 0$ ve $\sigma_a = 1$'dir, dolayısıyla 1 uzaklığı ortaya çıkar. Katsayılar $\ge 0$ olduğunda iki sayı eşittir. @exr:ands-gap alıştırmasında 0 ile 1 arasındaki her uzaklık için bir seri kurarsınız.

## Bir integral olarak fonksiyon

::: proposition prop:ands-integral-formula (İntegral formülü)
$A(x) = \sum_{n \le x} a_n$ olsun ve $\sigma_c$, $F(s) = \sum a_n n^{-s}$'nin yakınsaklık apsisi olsun. Her $\theta > \max(0, \sigma_c)$ için, $x \ge 1$ olmak üzere $A(x) = O(x^\theta)$'dır. Sabit $\theta$'ya ve diziye bağlıdır. $\sigma > \max(0, \sigma_c)$ için
$$ F(s) = s \int_1^\infty \frac{A(x)}{x^{s + 1}}\, dx , $$ {#eq:ands-integral-formula}
ve integral mutlak yakınsar.
:::

::: proof
Seri $\theta$'da yakınsar, dolayısıyla $B(x) = \sum_{n \le x} a_n n^{-\theta}$ toplamları sınırlıdır: $\lvert B(x) \rvert \le C$. $a_n n^{-\theta}$ katsayılarıyla ve $f(u) = u^\theta$ ile kısmi toplama şunu verir:
$$ \lvert A(x) \rvert = \Big\lvert B(x) x^\theta - \theta \int_1^x B(u) u^{\theta - 1}\, du \Big\rvert \le C x^\theta + C (x^\theta - 1) \le 2C x^\theta . $$
Şimdi $\sigma > \max(0, \sigma_c)$ olsun ve $\theta$'yı bu iki sayının arasında seçin. $a_n$ ile ve $f(u) = u^{-s}$ ile kısmi toplama şunu verir:
$$ \sum_{n \le x} \frac{a_n}{n^s} = \frac{A(x)}{x^s} + s \int_1^x \frac{A(u)}{u^{s + 1}}\, du . $$
Birinci terim en çok $2C x^{\theta - \sigma}$'dır ve 0'a yakınsar. İntegrand en çok $2C u^{\theta - \sigma - 1}$'dir, dolayısıyla integral mutlak yakınsar.
:::

Alterne seri için $A(x)$ yalnızca 1 ya da 0'dır ve integral $\sigma > 0$ için mutlak yakınsar; seri ise $\sigma \le 1$ için mutlak yakınsamaz.

::: pitfall pit:ands-zero
$\sigma > 0$ koşulu gereklidir. $a_1 = 1$ ve $n \ge 2$ için $a_n = 0$ olsun. O zaman bütün $s$'ler için $F(s) = 1$'dir. Ama $x \ge 1$ için $A(x) = 1$'dir ve $\int_1^\infty x^{-s - 1}\, dx$ integrali $\sigma \le 0$ için ıraksar.
:::

Seri $0$'da yakınsadığında ne değişir? O zaman $A(x)$'in limiti $F(0)$'dır ve genel olarak bu limit 0 değildir. $A(x)$'in yerine $R(x) = F(0) - A(x) = \sum_{n > x} a_n$ kuyruğunu alırız. Her $\sigma > \sigma_c$ için, negatif olanlar için de, şunu elde ederiz:
$$ F(s) = F(0) - s \int_1^\infty \frac{R(x)}{x^{s + 1}}\, dx . $$ {#eq:ands-tail-formula}
İspatın son eşitliğinde $A = F(0) - R$ koyun. $F(0)$'lı terimlerin toplamı $F(0)$'dır, ötekiler ise $-\frac{R(x)}{x^s} - s \int_1^x \frac{R(u)}{u^{s + 1}}\, du$'dur. $\sigma_c < 0$ olduğunu varsayın ve $\sigma_c < \theta < \min(0, \sigma)$ olan bir $\theta$ alın. İspatın birinci akıl yürütmesi, $n > x$ üzerinden bir toplam için, $R(x) = O(x^\theta)$ verir. Demek ki sınır terimi 0'a yakınsar ve integral yakınsar. $\sigma_c = 0$ ise $\sigma > 0$'dır ve $R(x)$'in sınırlı olması yeter.

::: check chk:ands-convergence
1. Bir seri $2 + 3i$'de yakınsar ve $1 - i$'de ıraksar. $\sigma_c$ ve $\sigma_a$ hakkında ne biliyorsunuz?
2. Katsayılar $\lvert a_n \rvert \le 5 \sqrt n$ koşulunu sağlar. Hangi $s$ için serinin yakınsadığından emin olabilirsiniz?
3. $\sigma > 0$ için $\big\lvert \sum (-1)^{n + 1} n^{-s} \big\rvert \le \frac{\lvert s \rvert}{\sigma}$ olduğunu göstermek için @eq:ands-integral-formula eşitliğini kullanın.
:::
