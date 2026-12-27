---
title: "İki uygulama"
source: content/T3-analytic-number-theory/08-siegel-walfisz/08-ansg-applications.md
source_hash: "fc44bf5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir asal artı bir karesiz sayı

Her sayı, bir asal artı hiçbir $d^2 > 1$ karesinin bölmediği bir sayı mıdır? $n = 20$ alın ve asalları çıkarın. Bu $18, 17, 15, 13, 9, 7, 3, 1$ verir ve yalnızca $18$ ve $9$ böyle bir kareye bölünür. Demek ki $6$ yol vardır. Büyük bir $n$ için kaç yol beklemeliyiz?

$\ell$ bir asal olsun. $p \equiv n \pmod{\ell^2}$ ise $n - p$ sayısı $\ell^2$'ye bölünür. $\ell$, $n$'yi bölmüyorsa bu, sonsuz sayıda asal içeren $\ell(\ell - 1)$ sınıftan biridir. Demek ki asalların $\frac{1}{\ell(\ell - 1)}$'lik bir kısmı kaybolur. $\ell$, $n$'yi bölüyorsa $\ell^2 \mid n - p$ yalnızca $p = \ell$ için olanaklıdır ve hiçbir şey kaybolmaz.

::: theorem thm:ansg-prime-squarefree (Bir asal artı bir karesiz sayı)
$R(n)$, $n - p$'nin karesiz olduğu $p < n$ asallarının sayısı olsun. Her $A > 0$ ve bütün $n \ge 3$ için şu geçerlidir:
$$ R(n) = S(n) \operatorname{li}(n) + O_A\Big( \frac{n}{(\log n)^A} \Big) , \qquad S(n) = \prod_{p \nmid n} \Big( 1 - \frac{1}{p(p - 1)} \Big) \ge 0.3739 . $$ {#eq:ansg-prime-squarefree}
Demek ki yeterince büyük her $n$, bir asal ile bir karesiz sayının toplamıdır.
:::

::: proof
$A \ge 1$ olduğunu ve $n$'nin büyük olduğunu varsayabiliriz. @cor:ands-squarefree ispatındaki gibi, $\mu(m)^2$ sayısı, $d^2 \mid m$ olan bütün $d$'ler üzerinden $\mu(d)$'nin toplamıdır. Buradan şu çıkar:
$$ R(n) = \sum_{p < n} \mu(n - p)^2 = \sum_{d < \sqrt n} \mu(d) \; \# \{ p < n : p \equiv n \; (\operatorname{mod} d^2) \} . $$

*$n$'yi bölen asallar.* Bunların sayısı en çok $\frac{\log n}{\log 2}$'dir. Onları sol tarafta $O(\log n)$ hatasıyla dışarıda bırakırız. Öteki $p$'ler için, $d$ ile $n$'nin ortak bir asal çarpanı $p$'yi bölerdi ve bu olanaklı değildir. Demek ki geriye yalnızca $\gcd(d, n) = 1$ olan $d$'ler kalır. $N(d)$, $p \nmid n$ ve $p \equiv n \pmod{d^2}$ olan $p < n$'lerin sayısı olsun.

*Büyük $d$.* $y = (\log n)^{2A}$ olsun. $d^2 \mid m$ olan en çok $\frac{n}{d^2}$ tane $m < n$ sayısı vardır, dolayısıyla $N(d) \le \frac{n}{d^2}$'dir. Bu $d$'ler en çok $n \sum_{d > y} d^{-2} \le \frac{2n}{y}$ ekler.

*Küçük $d$.* $d \le y$ için $d^2$ modülü en çok $(\log n)^{4A}$'dır. Demek ki @thm:ansg-siegel-walfisz, $4A$ üssüyle uygulanır ve $N(d) = \frac{\operatorname{li}(n)}{\varphi(d^2)} + O_A\big( n e^{-\kappa \sqrt{\log n}} + \log n \big)$'dir. Bu $y$ tane hatanın toplamı $O_A\big( \frac{n}{(\log n)^A} \big)$'dır. Ana terimler $\operatorname{li}(n)$ çarpı, $\gcd(d, n) = 1$ olan $d \le y$'ler üzerinden $\frac{\mu(d)}{\varphi(d^2)}$'nin toplamını verir.

*Tam toplam.* $\varphi(d^2) = d \varphi(d)$'dir. Karesiz $d$ için üstelik $\varphi(d) \ge \sqrt{d/2}$'dir, çünkü $p \ge 3$ için $p - 1 \ge \sqrt p$'dir. Demek ki $d > y$ olan terimler en çok $\sqrt 2 \sum_{d > y} d^{-3/2} = O(y^{-1/2}) = O\big( (\log n)^{-A} \big)$ ekler. @thm:ands-euler-product gereğince tam toplam $S(n)$ çarpımıdır. Bu, formülü ispatlar.

*Çarpan.* $S(n)$ çarpımı en az, bütün asallar üzerinden çarpımdır ve o $0.373956\dots$'dır. Şimdi $\operatorname{li}(n) \sim \frac{n}{\log n}$'dir ve $A = 2$ ile büyük $n$ için ana terim kazanır.
:::

$p = 2$'nin çarpanı $\frac12$'dir. Demek ki, öteki asallar hesaba katılmadan önce, çift sayılar için yolların sayısı tek sayılar için olanın yaklaşık iki katıdır. $10$'un bütün kuvvetlerinin çarpanı $S(10) = 0.787275$'tir. $10^6 + 3$ sayısı bir asaldır ve çarpanı $0.373956$'dır. @fig:ansg-prime-squarefree bütün $n \le 1200$'leri gösterir.

| $n$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ | $10^6 + 3$ |
|---|---|---|---|---|---|
| yolların sayısı $R(n)$ | $138$ | $973$ | $7580$ | $61842$ | $29304$ |
| $S(n) \operatorname{li}(n)$ | $139.0$ | $980.2$ | $7580.5$ | $61900.7$ | $29402.9$ |

::: figure fig:ansg-prime-squarefree {fig=t3-ansg-prime-squarefree width=0.95}
$n \le 1200$'ü bir asal artı bir karesiz sayı olarak yazmanın yollarının sayısı (noktalar) ve $S(n) \operatorname{li}(n)$ ana terimi (çarpılar, her 17. $n$ için). İki büyük bant çift sayılar ve tek sayılardır. $3$'ün ve $5$'in çarpanları onları daha da böler.
:::

İspat, kendisinden itibaren $R(n) > 0$ olan bir $n_0$ vermez, çünkü @thm:ansg-siegel-walfisz teoremini $4A$ üssüyle kullanır. Bilgisayar $3$'ten $2000$'e kadar bütün $n$'ler için $R(n) > 0$ bulur.

İspat için $d^2$ modülündeki sınıflar yalnızca, $\log n$'nin bir kuvvetine kadar olan $d$'ler için gerekir. Daha büyük $d$ için asalları içermeyen bir sınır yetti. Teoremin birçok uygulaması bu biçimdedir (@exr:ansg-totient-mean, @exr:ansg-shifted-squarefree).

## Bir sınıftaki en küçük asal

Dirichlet teoremi gereğince $\gcd(a, q) = 1$ olan her $a$ sınıfı bir asal içerir. İlkini ne kadar beklemek gerekir?

::: corollary cor:ansg-least-prime (Bir sınıftaki en küçük asal)
Her $\varepsilon > 0$ için öyle bir $K(\varepsilon)$ sayısı vardır ki bütün $q \ge 1$ ve $\gcd(a, q) = 1$ için en küçük $p \equiv a \pmod q$ asalı şunu sağlar:
$$ p \le K(\varepsilon) \, \exp(q^\varepsilon) . $$ {#eq:ansg-least-prime}
$\varepsilon \le \frac12$ için bu ispat $K(\varepsilon)$'u hesaplamanın hiçbir yolunu vermez.
:::

::: proof
$A = \frac1\varepsilon$ ve $x = \exp(q^\varepsilon)$ olsun, dolayısıyla $q = (\log x)^A$'dır. $q$, $x \ge 3$ olacak kadar büyükse @thm:ansg-siegel-walfisz, yalnızca $\varepsilon$'a bağlı bir $K_1$ sabiti verir ve bununla şu geçerlidir:
$$ \theta(x; q, a) \ge \frac{x}{\varphi(q)} - K_1 x e^{-\kappa \sqrt{\log x}} \ge \frac xq \Big( 1 - K_1 q \, e^{-\kappa q^{\varepsilon/2}} \Big) . $$
Son parantez $q \to \infty$ için $1$'e yakınsar. Demek ki öyle bir $q_0(\varepsilon)$ vardır ki bütün $q \ge q_0(\varepsilon)$ için $\theta(x; q, a) > 0$'dır ve sınıf bir $p \le x$ asalı içerir. $q < q_0(\varepsilon)$ olan sonlu sayıda sınıf için @thm:anpr-dirichlet teoremini kullanırız ve $K(\varepsilon)$'u yeterince büyük alırız.
:::

Bu, gerçek durumdan uzaktır. $q = 100$ için $40$ sınıf vardır ve bunların en küçük asallarının en büyüğü $487$'dir. $q = 163$ için ise bu $4451$'dir, yani $q \log^2 q = 4229.2$'den biraz büyüktür. @fig:ansg-least-prime bunu bütün $q \le 300$ için gösterir.

::: figure fig:ansg-least-prime {fig=t3-ansg-least-prime width=0.95}
$3$'ten $300$'e kadar her $q$ için: $q$ ile aralarında asal sınıflardaki en küçük asalların en büyüğü (noktalar) ve $q \log^2 q$ fonksiyonu (kesikli). $298$ noktanın $18$'i eğrinin üstündedir.
:::

Genelleştirilmiş Riemann hipotezi, $q \ge 2$ için, hesaplanabilir bir sabitle $O(q^2 \log^4 q)$ sınırını verir (@cor:anxf-grh-progressions). Yu. V. Linnik en küçük asalın en çok bir sabit çarpı $q$'nun sabit tutulan bir kuvveti olduğunu hiçbir hipotez olmadan ispatladı [@linnik1944].

::: check chk:ansg-applications
1. $n = 30$'u bütün yollarla bir asal artı bir karesiz sayı olarak yazın. $S(30) = 0.944731$ ve $\operatorname{li}(30) = 11.98$ olmak üzere $S(30) \operatorname{li}(30)$ ile karşılaştırın.
2. İlk ispatta @thm:ansg-siegel-walfisz teoremini neden bütün $d < \sqrt n$ için kullanamazdık?
3. $\varepsilon > \frac12$ ise @cor:ansg-least-prime için bir $K(\varepsilon)$ sabiti neden hesaplanabilir? Kısım 8.6'nın bir açıklamasını kullanın.
:::
