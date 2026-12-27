---
title: "Tam toplamlar"
source: content/T3-analytic-number-theory/09-exponential-sums/08-anex-complete.md
source_hash: "4431acf7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$q$ modülündeki bütün sınıflar üzerinden bir toplama *tam* denir. Bölüm 4'teki Gauss toplamları tam toplamlardır ve büyüklüklerini kesin olarak biliriz. Sonraki örnek için yalnızca sınırlarımız vardır.

::: definition def:anex-kloosterman (Kloosterman toplamı)
$q \ge 1$, $a$ ve $b$ tam sayılar olsun. Şu toplama **Kloosterman toplamı** (Kloosterman sum) denir:
$$ S(a, b; q) = \sum_{\substack{x \bmod q \\ \gcd(x, q) = 1}} e\Big( \frac{ax + b\bar x}{q} \Big) , \qquad x \bar x \equiv 1 \pmod q . $$ {#eq:anex-kloosterman-sum}
:::

$q = 7$ için $1, \dots, 6$'nın tersleri $1, 4, 5, 2, 3, 6$'dır ve $S(1, 1; 7) = 2 \cos \frac{4\pi}{7} + 4 \cos \frac{2\pi}{7} = 2.0489$'dur.

## Dördüncü momentle bir sınır

Kloosterman'ın düşüncesi, modülü $p$ olan bütün toplamların dördüncü kuvvetlerini toplamaktır. Bunun için yalnızca iki denklemin çözümlerinin sayısı gerekir.

::: theorem thm:anex-kloosterman (Kloosterman)
$p$ bir asal, $a$ ve $b$ tam sayılar olsun; $p$ bunların en az birini bölmesin. O zaman
$$ |S(a, b; p)| < 2^{1/4} \, p^{3/4} . $$ {#eq:anex-kloosterman}
:::

::: proof
$p$, $a$ ile $b$'den birini bölüyorsa $S(a, b; p)$, $e(\frac xp)$'nin $x \not\equiv 0$ üzerinden toplamıdır ve bu $-1$'dir. $p = 2$ için yalnız bir terim vardır. $p$ tek sayı olsun ve $p \nmid ab$ olsun. $x$ yerine $ux$ koymak, $p \nmid u$ için $S(a, b; p) = S(ua, \bar u b; p)$ verir. Demek ki $S(a, b; p) = S(1, ab; p)$'dir ve her $S(1, c; p)$ değeri $p - 1$ tane $(a, b)$ ikilisinden gelir.

*Adım 1: sayım.* $|S|^4 = S S \bar S \bar S$'yi açın ve $p$ modülünde bütün $a$ ve $b$'ler üzerinden toplayın. $a$ üzerinden toplam $p$ ya da 0'dır, $b$ üzerinden toplam da öyledir. Sonuç $p^2 A$'dır; burada $A$, bütün $x_i \not\equiv 0$, $x_1 + x_2 \equiv x_3 + x_4$ ve $\bar x_1 + \bar x_2 \equiv \bar x_3 + \bar x_4$ olan $(x_1, x_2, x_3, x_4)$ dörtlülerinin sayısıdır. $s \equiv x_1 + x_2$ olsun. $s \equiv 0$ ise $x_2 \equiv -x_1$ ve $x_4 \equiv -x_3$'tür ve iki denklem de sağlanır. Bunlar $(p - 1)^2$ çözümdür. $s \not\equiv 0$ ise ikinci denklem $\frac{s}{x_1 x_2} \equiv \frac{s}{x_3 x_4}$, dolayısıyla $x_1 x_2 \equiv x_3 x_4$ olduğunu söyler. O zaman $x_3, x_4$, $x_1, x_2$ ile aynı ikinci dereceden polinomun sıfırlarıdır, dolayısıyla iki sıradan birinde $x_1, x_2$'dir. $x_1 = x_2$ olan $p - 1$ ikili vardır ve her birinin bir çözümü vardır; öbür $(p - 1)(p - 3)$ ikilinin her birinin iki çözümü vardır. Hepsi birlikte $A = 3 (p - 1)(p - 2)$ olur.

*Adım 2: tek bir toplam.* $a$ ve $b$ üzerinden toplamda $a = b = 0$ ikilisi $(p - 1)^4$ verir. Yalnız biri sıfır olan $2(p - 1)$ ikilinin her biri 1 verir. Öbür ikililer $(p - 1) \sum_c S(1, c; p)^4$ verir. Demek ki
$$ \sum_{c = 1}^{p - 1} |S(1, c; p)|^4 = 3p^2 (p - 2) - (p - 1)^3 - 2 = 2p^3 - 3p^2 - 3p - 1 < 2p^3 . $$ {#eq:anex-fourth-moment}
Her terim $2p^3$'ten küçüktür.
:::

Weil, $p \nmid ab$ için $|S(a, b; p)| \le 2\sqrt p$'yi ispatladı [@weil1948]. Bunu ispatsız ifade ediyoruz. Dördüncü moment, $\frac12$ üssünün olabilecek en iyi üs olduğunu gösterir. $p = 7$ için sınır $2 \sqrt 7 = 5.2915$'tir. $p = 1009$ için en büyük değer $62.92$'dir ve $2 \sqrt p = 63.53$'tür (@fig:anex-kloosterman).

::: figure fig:anex-kloosterman {fig=t3-anex-kloosterman width=0.8}
$p = 1009$ ve $b = 1, \dots, 1008$ için $\frac{S(1, b; p)}{2 \sqrt p}$ sayılarının histogramı. Sayılar $-1$ ile 1 arasındadır ve histogram bir yarım elipse (kesikli) yakındır.
:::

## Tam bir toplamdan kısa bir toplama

::: lemma lem:anex-completion (Tamamlama)
$q \ge 2$ olsun, $g \colon \mathbb{Z} \to \mathbb{C}$'nin periyodu $q$ olsun ve $\hat g(h) = \sum_{n \bmod q} g(n) e(\frac{hn}{q})$ olsun. En çok $N$ tam sayı içeren bir $I$ aralığı için
$$ \Big|\sum_{n \in I} g(n) \Big| \le \frac Nq \, |\hat g(0)| + (1 + \log q) \max_{h \not\equiv 0} |\hat g(h)| . $$ {#eq:anex-completion}
:::

::: proof
$g(n) = \frac1q \sum_{h \bmod q} \hat g(h) e(-\frac{hn}{q})$'dir. $n \in I$ üzerinden toplayın. $h = 0$ sınıfı ilk terimi verir. $1 \le |h| \le \frac q2$ için $e(-\frac{hn}{q})$'nun $n \in I$ üzerinden toplamı, @lem:anex-geometric gereğince mutlak değerce en çok $\frac{q}{2|h|}$'dir. Demek ki öbür sınıflar en çok $\max |\hat g(h)| \cdot \sum_{1 \le h \le q/2} \frac1h$ verir ve bu toplam en çok $1 + \log q$'dur.
:::

::: example ex:anex-inverses (Küçük sayıların tersleri)
$p \nmid b$ olsun; $p \nmid n$ için $g(n) = e(\frac{b \bar n}{p})$ ve $p \mid n$ için $g(n) = 0$ olsun. O zaman $\hat g(h) = S(h, b; p)$ ve $\hat g(0) = -1$'dir. $N \le p$ için $\sum_{n \in I, \, p \nmid n} e(\frac{b \bar n}{p}) = O(p^{3/4} \log p)$ elde ederiz. Weil'in sınırıyla üs $\frac12$'dir.
:::

Bir $g = \chi$ karakteri için lemma, Pólya ve Vinogradov eşitsizliğini (@thm:anch-polya-vinogradov) yeniden verir. Burgess daha kısa toplamlar için sınırlar buldu [@burgess1962]. Bir $p$ asalı, $p$ modülünde bir $\chi \neq \chi_0$ karakteri, bir $r \ge 1$ tam sayısı ve $\varepsilon > 0$ için $\chi(n)$'nin ardışık $N$ tane $n$ tam sayısı üzerinden toplamı $O_{\varepsilon, r}(N^{1 - \frac1r} \, p^{\frac{r + 1}{4r^2} + \varepsilon})$'dur. Bunu ispatsız ifade ediyoruz. $N = p^{1/4 + \delta}$ ve büyük $r$ için bu, aşikâr sınırdan daha iyidir.

::: check chk:anex-complete
1. $S(1, 1; 5)$'i tanımdan hesaplayın.
2. $g(n) = e(\frac{n^2}{q})$ için @lem:anex-completion içinde hangi $\hat g(h)$ toplamı ortaya çıkar ve tek sayı olan bir $q$ asalı için büyüklüğü nedir?
:::
