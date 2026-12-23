---
title: "Alıştırmalar"
source: content/T3-analytic-number-theory/05-primes-in-progressions/exercises.md
source_hash: "63070441"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:anpr-six-k-five {level=1}
Öklid'in akıl yürütmesiyle, sonsuz sayıda $p \equiv 5 \pmod 6$ asalı olduğunu gösterin. İspatınız $5, 11$ listesi için hangi yeni asalı verir?
:::

::: exercise exr:anpr-three-square {level=1}
Hangi $p$ asalları için 3, $p$ modülünde karedir? Bunların bütün asallardaki payının limitini bulun. Bunu, 12 modülündeki sınıfların $10^6$'ya kadar olan sayılarıyla karşılaştırın.
:::

::: exercise exr:anpr-last-digits {level=1}
1. $m$, 1, 3, 7 veya 9 ile biten, $k$ basamaklı bir sayı olsun. Son $k$ basamağı $m$'nin basamakları olan sonsuz sayıda asal olduğunu gösterin. $m = 1111$ için en küçüğünü bulun.
2. Asalların hangi payı $m$'nin basamaklarıyla biter?
:::

::: exercise exr:anpr-detector-eight {level=1}
$n \equiv 1 \pmod 8$ için 1, öbür $n$'ler için 0 olan fonksiyonu 8 modülündeki dört karakterle yazın. Aynısını 3 sınıfı için yapın. Sonra $\sum_{p \equiv 1 \, (8)} p^{-s}$'yi $\log L(s, \chi)$ fonksiyonlarıyla yazın.
:::

::: exercise exr:anpr-cyclotomic {level=2}
$q \ge 2$ olsun ve $\Phi_q$, T1'deki siklotomik polinom olsun (@def:cheb-cyclotomic). Karakter kullanmayın.

1. $p \nmid q$, bir $m$ tam sayısı için $\Phi_q(m)$'yi bölen bir asal olsun. $m$'nin $p$ modülündeki mertebesinin $q$ olduğunu gösterin ve $p \equiv 1 \pmod q$ sonucunu çıkarın.
2. Sonsuz sayıda asalın $\equiv 1 \pmod q$ olduğunu çıkarın.
:::

::: exercise exr:anpr-s-version {level=2}
$\gcd(a, q) = 1$, $x \ge e$ ve $s = 1 + \frac{1}{\log x}$ olsun.

1. $\sum_{p \equiv a \, (q)} \frac{\log p}{p^s} = \frac{\log x}{\varphi(q)} + O_q(1)$ olduğunu gösterin; burada toplamda sınıfın bütün asalları vardır.
2. $\frac{\log p}{p}$'nin, sınıftaki $p \le x$'ler üzerinden toplamı için bir üst sınır çıkarın. Bu sınır, @thm:anpr-dirichlet teoreminden hangi çarpanla daha kötüdür?
:::

::: exercise exr:anpr-grouping {level=2}
3 modülündeki $\chi \ne \chi_0$ karakteri için, 4 modülündeki böyle karakter için ve $\chi_5$ için $L(1, \chi) > 0$ olduğunu teori kullanmadan gösterin. Serinin terimlerini gruplayın.
:::

::: exercise exr:anpr-landau-quotient {level=2}
$\chi \ne \chi_0$ gerçek bir karakter olsun. $L(1, \chi) \ne 0$ olduğunu $F(s) = \frac{\zeta(s) L(s, \chi)}{\zeta(2s)}$ fonksiyonuyla ve Landau lemmasıyla ispatlayın. @lem:anpr-positive lemmasını kullanmayın. İpucu: $s = \frac12$'de $F$'ye ne olur?
:::

::: exercise exr:anpr-neighbours {level=2}
$k \ge 1$ olsun. $p - 1$ ve $p + 1$'in her birinin farklı asal çarpanlarının sayısı $k$'den büyük olacak biçimde sonsuz sayıda $p$ asalı olduğunu gösterin. $k = 2$ için böyle bir asal bulun.
:::

::: exercise exr:anpr-chi-sum {level=2}
$\chi \ne \chi_0$, $q$ modülünde bir karakter olsun.

1. $\sum_p \frac{\chi(p)}{p}$'nin yakınsadığını ve $p > x$ olan parçanın $O_q\big( \frac{1}{\log x} \big)$ olduğunu gösterin.
2. $x \to \infty$ için $\prod_{p \le x} \big( 1 - \frac{\chi(p)}{p} \big)^{-1} \to L(1, \chi)$ olduğunu çıkarın.
:::

::: exercise exr:anpr-gaps {level=2}
$\gcd(a, q) = 1$ olsun ve $p_1 < p_2 < \cdots$, $q$ modülündeki $a$ sınıfının asalları olsun.

1. $p_{n + 1} - p_n$ aralıklarının sınırlı olmadığını gösterin.
2. Her $c < \varphi(q)$ için, sonsuz sayıda $n$ için $\frac{p_{n + 1} - p_n}{\log p_n} > c$ olduğunu gösterin.
:::

::: exercise exr:anpr-local-root {level=3}
1. $f(X) = (X^2 + 1)(X^2 - 2)(X^2 + 2)$'nin her asalın modülünde bir kökü olduğunu, rasyonel kökü olmadığını ve 8 modülünde kökü olmadığını gösterin.
2. $g(X) = (X^2 - 13)(X^2 - 17)(X^2 - 221)$'in her $m \ge 1$ tam sayısının modülünde bir kökü olduğunu ve rasyonel kökü olmadığını gösterin.
3. Bir tam sayı kökü olmadıkça, hiçbir $X^2 - n$ polinomu ve böyle iki polinomun hiçbir çarpımı için, her asalın modülünde bir kök bulunmasının mümkün olmadığını gösterin.
:::

::: exercise exr:anpr-error-constant {level=3}
@thm:anpr-dirichlet içindeki hata $q$'ya nasıl bağlıdır? $q \ge 3$ ve $T_\chi(x) = \sum_{d \le x} \frac{\chi(d) \Lambda(d)}{d}$ olsun. Buradaki bütün sabitler mutlaktır.

1. $\chi \ne \chi_0$ için $L(1, \chi)\, T_\chi(x) = O(\log^2 q)$ olduğunu gösterin. $m > \sqrt q \log q$ üzerinden iç toplamlar için @thm:anch-polya-vinogradov teoremini, öbürleri için aşikâr bir sınırı kullanın.
2. Gerçek $\chi$ için $T_\chi(x) = O(\sqrt q \, \log^3 q)$ olduğunu çıkarın.
3. Karmaşık $\chi$ için $|L(1, \chi)| \ge \frac{c}{\log^7 q}$ olduğunu gösterin. $t = 0$ ile @eq:anpr-three-four-one eşitsizliğini ve @prop:anch-near-one önermesini kullanın.
4. @eq:anpr-dirichlet içindeki hatanın $O(\log^9 q)$ olduğunu gösterin. $\sqrt q$ çarpanı neden kaybolur?
:::

::: exercise exr:anpr-first-digits {level=3}
$D$, ilk ondalık basamağı $d$ olan asalların kümesi, $D(x)$ de $D$'deki $p \le x$'lerin sayısı olsun.

1. $d = 1$ için $\frac{D(x)}{\pi(x)}$'in $x = 2 \cdot 10^k$ boyunca $\frac59$'a, $x = 10^k$ boyunca $\frac19$'a yakınsadığını gösterin.
2. $\frac{1}{\log\log x} \sum_{p \le x,\, p \in D} \frac1p \to \log_{10} \big( 1 + \frac1d \big)$ olduğunu gösterin.
:::

::: exercise exr:anpr-mobius-classes {level=3}
$M(x; q, a)$, $\mu(n)$'nin $n \equiv a \pmod q$ olan $n \le x$'ler üzerinden toplamı olsun. Her $q \ge 1$ ve her $a$ tam sayısı için, $x \to \infty$ iken $M(x; q, a) = o(x)$ olduğunu gösterin. $\gcd(a, q) = 1$ ile ve $1 + \mu(n) \ge 0$ sayılarıyla başlayın.
:::

::: exercise exr:anpr-dirichlet-memoir {level=4 source=dirichlet1837}
1837 tarihli incelemeyi okuyun. İngilizce bir çevirisi arXiv'de 0808.1408 numarasıyla vardır.

1. Dirichlet önce asal bir modül alır. $p$ modülündeki gerçek karakter için $L(1, \chi) \ne 0$ olduğunu $p = 4k + 3$ ise ve $p = 4k + 1$ ise nasıl gösterir? Her iki ispatı da bizim gösterimimizle yazın.
2. Karmaşık karakterleri nasıl ele alır?
3. Asal olmayan bir modül için gerçek karakterler hakkında ne söyler?
:::

::: exercise exr:anpr-races {level=2 compute=true}
@alg:anpr-race algoritmasını bir program olarak yazın. $q = 3, 4, 5, 8$ için $q$ ile aralarında asal olan bütün sınıfların yarışlarını $10^8$'e kadar çalıştırın.

1. Her $q$ için değişimlerin sayısını ve her sınıfın önde olduğu asalların sayısını bulun.
2. 4 modülünde, 1 sınıfının $10^6$'dan sonra önde olduğu aralıkları bulun.
3. 8 modülündeki 1 sınıfı hiç öne geçer mi?
:::

::: exercise exr:anpr-lean {level=2 lean=true}
Mathlib'de Dirichlet teoremi `Nat.infinite_setOfPred_prime_and_eq_mod` adıyla vardır. Lean'de ispatlayın:

1. $\gcd(a, q) = 1$ ve her $n$ için $p \equiv a \pmod q$ olan bir $p > n$ asalı vardır;
2. her $n$ için iki karenin toplamı olan bir $p > n$ asalı vardır.
:::

## Konuşalım

- Karmaşık karakterlerin neden kolay durum olduğunu bir arkadaşınıza açıklayın.
- Bir gazete şöyle yazıyor: “Asallar 3 ve 7 son basamaklarını yeğler.” Bu cümlede ne doğrudur, ne yanlıştır?
- Proje: 1'in birçok karekökünün olduğu bir $q$ modülü seçin, örneğin 24. Bütün sınıfların yarışını çalıştırın ve ölçeklenmiş farkları @prop:anpr-squares ile karşılaştırın.
