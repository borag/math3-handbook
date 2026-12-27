---
title: İrrasyonellik üssü
source: content/T8-diophantine-approximation/02-continued-fractions-revisited/06-dcfr-exponent.md
source_hash: "3c36dfb4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\xi = e$ için en iyi kesirlerin hatası $1/q^2$'den biraz küçüktür. Liouville sayıları için hata, $1/q$'nun her kuvvetinden küçüktür (@def:aclo-liouville). Şimdi yaklaşımı $q$'nun kuvvetleri ölçeğinde ölçüyoruz. Bu ölçekte sabitler ve logaritmalar kaybolur.

::: definition def:dcfr-irrationality-exponent (İrrasyonellik üssü)
Bir $\xi$ gerçek sayısının **irrasyonellik üssü** (irrationality exponent) $\mu(\xi)$, $0 < \lvert\xi - p/q\rvert < q^{-\nu}$ eşitsizliğinin en sade biçimde ve $q \geq 1$ olan sonsuz çoklukta $p/q$ çözümünün bulunduğu $\nu$ gerçek sayılarının $[0, \infty]$ içindeki en küçük üst sınırıdır.
:::

Demek ki $\nu < \mu(\xi)$ için sonsuz çoklukta, $\nu > \mu(\xi)$ için sonlu sayıda çözüm vardır. $\nu = \mu(\xi)$ için her iki durum da olabilir.

Bir rasyonel sayı için $\mu(\xi) = 1$ olur. $\xi = a/b$ en sade biçimde ve $b \geq 1$ olsun. O zaman $\lvert\xi - p/q\rvert$ sayısı $0$ değilse $\lvert\xi - p/q\rvert \geq \frac{1}{bq}$ olur. $\nu > 1$ için bu, geriye sonlu sayıda $q$ bırakır. $\nu < 1$ için Bézout özdeşliği, $aq - bp = 1$ olan en sade biçimde sonsuz çoklukta $p/q$ verir ve büyük $q$ için bunların hatası $\frac{1}{bq} < \frac{1}{q^{\nu}}$ olur. Bir irrasyonel sayı için Dirichlet teoremi gereğince $\mu(\xi) \geq 2$ olur (@prop:cfr-dirichlet).

::: pitfall pit:dcfr-exponent
$\lVert q\xi\rVert < q^{-\nu}$ eşitsizliğinin tanımdaki anlamda üssü $\nu + 1$'dir, çünkü $\lvert\xi - p/q\rvert = \lVert q\xi\rVert/q$. Bazı kitaplar üssü $\lVert q\xi\rVert$ ile tanımlar. O zaman tipik değer $2$ yerine $1$ olur.
:::

## Kısmi bölümlerden üs

::: theorem thm:dcfr-exponent (Kısmi bölümlerden üs) {lean="none: Mathlib has LiouvilleWith, but no irrationality exponent"}
$\xi$ irrasyonel, kısmi bölümleri $a_n$ ve yakınsayanları $p_n/q_n$ olsun. O zaman
$$ \mu(\xi) = 2 + \limsup_{n\to\infty}\frac{\log a_{n+1}}{\log q_n} = 1 + \limsup_{n\to\infty}\frac{\log q_{n+1}}{\log q_n} . $$
:::

İspatın planı şudur: her yakınsayana kendi $\mu_n$ üssünü verin, bu üssü kesin hatayla hesaplayın ve başka hiçbir kesrin önemli olmadığını görmek için Legendre ölçütünü kullanın.

::: proof
$n$, $q_n \geq 2$ olacak kadar büyük olsun. $\mu_n$'yi $\lvert\xi - p_n/q_n\rvert = q_n^{-\mu_n}$ ile tanımlayalım. @thm:cfr-error gereğince hata $\frac{1}{q_n^2S_n}$'dir; burada $S_n = x_{n+1} + q_{n-1}/q_n$ ve $a_{n+1} < S_n < a_{n+1} + 2$ olur. Böylece
$$ \mu_n = 2 + \frac{\log S_n}{\log q_n}, \qquad 0 < \log S_n - \log a_{n+1} < \log\frac{a_{n+1}+2}{a_{n+1}} \leq \log3 . $$ {#eq:dcfr-local-exponent}
$\log q_n \to \infty$ olduğundan $\limsup\mu_n = 2 + \limsup\frac{\log a_{n+1}}{\log q_n}$ olur. Bu sayıya $\theta \in [2, \infty]$ diyelim. $\mu(\xi) = \theta$ olduğunu gösterelim.

$\nu < \theta$ olsun. O zaman sonsuz çoklukta $n$ için $\mu_n > \nu$ olur ve böyle her yakınsayan $0 < \lvert\xi - p_n/q_n\rvert < q_n^{-\nu}$ eşitsizliğini sağlar. Demek ki $\mu(\xi) \geq \nu$ ve dolayısıyla $\mu(\xi) \geq \theta$ olur.

Şimdi $\nu > 2$, tanımdaki gibi sonsuz çoklukta $p/q$'nun bulunduğu bir sayı olsun. Her $q$ için sonlu sayıda $p$ vardır, bu yüzden bunların arasında $q$ sınırsızdır. $q^{\nu-2} \geq 2$ için hata $\frac{1}{2q^2}$'den küçüktür ve @thm:cfr-legendre-criterion gereğince $q = q_n$ olmak üzere $p/q = p_n/q_n$ olur. Bu sonsuz çokluktaki $n$ için $\mu_n > \nu$ olur, öyleyse $\theta \geq \nu$. Buradan $\mu(\xi) \leq \theta$ elde edilir.

İkinci biçim için $n \geq 0$ iken geçerli olan $a_{n+1}q_n \leq q_{n+1} \leq (a_{n+1}+1)q_n$ eşitsizliğini kullanalım. Demek ki $\frac{\log q_{n+1}}{\log q_n}$ ile $1 + \frac{\log a_{n+1}}{\log q_n}$ arasındaki fark en çok $\frac{\log2}{\log q_n}$ olur.
:::

Böylece büyük bir kısmi bölüm, yalnızca kendinden önceki paydayla karşılaştırıldığında önem taşır.

::: example ex:dcfr-exponent-e ($e$'nin üssü)
@thm:dcfr-e gereğince $n \geq 0$ için $a_{n+1} \leq n + 2$ olur. Paydalar en az Fibonacci sayıları gibi büyür, $q_n \geq F_{n+1}$; bu yüzden bir $c > 0$ sabitiyle büyük $n$ için $\log q_n \geq cn$ olur. Buradan $\log a_{n+1}/\log q_n \to 0$ ve $\mu(e) = 2$ elde edilir. Ama kısmi bölümler sınırsızdır, bu yüzden $k(e) = 0$ olur. Tek tek yakınsayanların $\mu_n$ üsleri yavaşça aşağı iner (@fig:dcfr-exponents). Bunlar $\frac{19}{7}$, $\frac{193}{71}$ ve $\frac{2721}{1001}$ için sırasıyla $2.838$, $2.459$ ve $2.319$'dur.
:::

::: figure fig:dcfr-exponents {fig=t8-dcfr-exponents width=0.95}
$e$'nin (solda) ve $\pi$'nin (sağda) yakınsayanlarının $\mu_n$ üsleri, $\log_{10}q_n$'ye göre. $e$ için bunlar $2$'ye yakınsar. $\pi$ için Bölüm 3 üst limite bir sınır verir ve 2026 tarihli bir ön baskı limitin $2$ olduğunu iddia eder [@openai2026h]. Bu ön baskı hakem denetiminden geçmemiştir. İki yüksek nokta $\frac{22}{7}$ ve $\frac{355}{113}$'tür.
:::

## Her üs ortaya çıkar

::: corollary cor:dcfr-every-exponent (2'den başlayarak her üs) {lean="none: Mathlib has LiouvilleWith, but no irrationality exponent"}
Her $\mu \in [2, \infty]$ için $\mu(\xi) = \mu$ olan bir $\xi$ irrasyonel sayısı vardır.
:::

::: proof
$\mu = 2$ için altın oranı ya da $e$'yi alalım. $2 < \mu < \infty$ için $a_0 = 0$, $a_1 = 2$ ve sonra $n \geq 1$ için $a_{n+1} = \lfloor q_n^{\mu-2}\rfloor$ seçelim. Bu mümkündür, çünkü $q_n$ yalnızca $a_0, \dots, a_n$ sayılarına bağlıdır. $q_n \geq 2$ olduğundan $a_{n+1} \geq 1$ ve $\frac12q_n^{\mu-2} < a_{n+1} \leq q_n^{\mu-2}$ olur. Demek ki $\log a_{n+1}/\log q_n \to \mu - 2$ ve @thm:dcfr-exponent gereğince $\mu(\xi) = \mu$ olur. $\mu = \infty$ için $a_{n+1} = q_n^n$ alalım. O zaman logaritmaların oranı $n$'dir.
:::

$\mu = 3$ için kural $a_{n+1} = q_n$'dir ve kesir $[0; 2, 2, 5, 27, 734, 538783, \dots]$ olur. Paydalar $1, 2, 5, 27, 734, 538783, \dots$ sayılarıdır ve her biri bir öncekinin karesinden biraz fazladır.

Verilen bir sayının üssü nedir? Derecesi $d$ olan bir cebirsel sayı için Liouville teoremi, $d \geq 2$ ise $\mu(\xi) \leq d$ verir (@thm:aclo-liouville). Sonraki bölümler bu sınırı düşürür ve Bölüm 8'deki Roth teoremi $\mu(\xi) = 2$ verir.

::: check chk:dcfr-exponent
1. $n \geq 1$ için $a_n = n^2$ olsun. $\mu(\xi)$ ve $k(\xi)$ değerlerini bulun.
2. $\pi$'nin $\frac{355}{113}$ yakınsayanı için $\mu_n$'yi hesaplayın. Hata $2.668\cdot10^{-7}$'dir.
3. $a_{n+1} = 2^{q_n}$ için $\mu(\xi)$ değerini bulun.
:::
