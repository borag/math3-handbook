---
title: Her seri bir açılımdır
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/04-asxp-borel-ritt.md
source_hash: "c1464b6f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teorem

$S$'nin $(-1)^n n!$ katsayıları hızlı büyür. Katsayılar $n^{n^2}$ gibi büyüyebilir mi? $\sum a_n z^n$'nin bir fonksiyonun asimptotik açılımı olması için $a_n$ sayılarının sağlaması gereken herhangi bir koşul var mıdır? Holomorf fonksiyonlar için bile böyle bir koşul yoktur.

::: theorem thm:asxp-borel-ritt (Borel-Ritt teoremi) {lean="none: Mathlib has no asymptotic expansions"}
$a_0, a_1, a_2, \dots$ herhangi karmaşık sayılar olsun. O zaman $0 < |z| < 1$ ve $|\arg z| < \pi$ için holomorf olan öyle bir $F$ fonksiyonu vardır ki
$$ F(z) \sim \sum_{n=0}^{\infty} a_n z^n \qquad (z \to 0) , $$
Bu açılım $|\arg z| < \pi$ için düzgün olarak geçerlidir. Böyle bir fonksiyon, esas kuvvetle, şudur:
$$ F(z) = \sum_{n=0}^{\infty} a_n z^n \big( 1 - e^{-b_n z^{-1/3}} \big) , \qquad b_n = \frac{1}{1 + |a_n|} . $$ {#eq:asxp-ritt}
:::

Bu, **Borel-Ritt teoremi**dir (Borel-Ritt theorem). Düşünce, her terimi iki iş yapan bir çarpanla çarpmaktır. Sabit $n$ ve $z \to 0$ için çarpan 1'e o kadar yakındır ki farkı $z$'nin hiçbir kuvveti görmez. Sabit $z$ ve $n \to \infty$ için ise çarpan o kadar küçüktür ki seri yakınsar, çünkü $a_n$ büyük olduğunda $b_n$ küçüktür. @fig:asxp-ritt üç çarpanı gösteriyor.

::: figure fig:asxp-ritt {fig=n23-asxp-ritt width=0.75}
$0 < x < 1$ için $1 - e^{-b x^{-1/3}}$ çarpanları; yukarıdan aşağıya $b = \frac12$, $\frac17$ ve $\frac1{121}$. $a_n = (-1)^n n!$ için bunlar $n = 1$, 3 ve 5'e karşılık gelen $b_n$ sayılarıdır. Her çarpan $x \to 0$ iken 1'e yakınsar ve $b$ ne kadar küçükse bu, 0'a o kadar yakında gerçekleşir.
:::

::: proof
$z$ tanım bölgesinde olsun ve $u = z^{-1/3}$ olsun. O zaman $|\operatorname{Arg} u| < \frac\pi3$'tür, dolayısıyla $\operatorname{Re} u \ge \frac12 |u| = \frac12 |z|^{-1/3} > 0$'dır. $\operatorname{Re} w \ge 0$ olan $w \in \mathbb{C}$ için iki sınır kullanırız:
$$ |1 - e^{-w}| \le |w| , \qquad |1 - e^{-w}| \le 2 . $$ {#eq:asxp-ritt-factor}
Birincisi $1 - e^{-w} = w \int_0^1 e^{-sw} \, ds$ eşitliğinden çıkar.

*$F$ fonksiyonu holomorftur.* Birinci sınır gereğince $n$ numaralı terim en çok $|a_n| |z|^n \, b_n |z|^{-1/3} \le |z|^{n - 1/3}$'tür. Bölgenin kompakt bir alt kümesi üzerinde $0 < r_1 \le |z| \le r_2 < 1$'dir, dolayısıyla seri orada düzgün yakınsar. @thm:cif-weierstrass gereğince toplam holomorftur.

*Açılım.* $N \ge 0$ sabit olsun ve $|z| \le \frac12$ olsun. O zaman
$$ F(z) - \sum_{n=0}^{N-1} a_n z^n = - \sum_{n=0}^{N-1} a_n z^n e^{-b_n u} + a_N z^N \big( 1 - e^{-b_N u} \big) + \sum_{n=N+1}^{\infty} a_n z^n \big( 1 - e^{-b_n u} \big) . $$
Üç parçayı sınırlarız. Birinci toplamda $b$, $b_0, \dots, b_{N-1}$ sayılarının en küçüğü olsun. Toplam en çok $e^{-b |u| / 2} \sum_{n<N} |a_n|$'dir. $|z| = |u|^{-3}$ olduğundan, $|z|^N$'ye oranı en çok bir sabit çarpı $|u|^{3N} e^{-b |u|/2}$'dir ve bu, $|u| > 0$'ın sınırlı bir fonksiyonudur. Demek ki birinci parça $O(z^N)$'dir. İkinci parça en çok $2 |a_N| |z|^N$'dir. Üçüncü parça en çok şudur:
$$ \sum_{n=N+1}^{\infty} |z|^{n - 1/3} = \frac{|z|^{N + 2/3}}{1 - |z|} \le 2 |z|^{N} . $$
Hiçbir sabit $\arg z$'ye bağlı değildir, dolayısıyla açılım $|\arg z| < \pi$ için düzgün olarak geçerlidir.
:::

$\frac13$ kuvvetinin bir nedeni vardır. Bütün sektörde bir $c > 0$ ile $\operatorname{Re} z^{-\kappa} \ge c |z|^{-\kappa}$ olması gerekir, dolayısıyla $\kappa \pi$, $\frac\pi2$'den küçük olmalıdır. Her $\kappa < \frac12$ uygundur. Açıklığı ne olursa olsun bir $|\arg z| < \theta$ sektörü için, logaritmanın yüzeyi üzerinde de, aynı ispat $0 < \kappa \le 1$ ve $\kappa < \frac{\pi}{2\theta}$ ile işler. @prop:asxp-convergent gereğince, $\sum a_n z^n$ orada yakınsamadıkça, böyle hiçbir fonksiyon 0'ın, 0 çıkarılmış tam bir komşuluğunda holomorf değildir.

## Teoremin vermediği

$F$ fonksiyonu birçok fonksiyondan biridir. Ona $e^{-z^{-1/3}}$'ü ya da onun herhangi bir katını ekleyebiliriz ve açılım aynı kalır. Seri bildiğimiz bir fonksiyondan geliyorsa, $F$ genel olarak başka bir fonksiyondur.

::: example ex:asxp-ritt (Açılımı aynı olan iki fonksiyon)
$a_n = (-1)^n n!$ olsun, dolayısıyla $b_n = \frac{1}{1 + n!}$'dir. @eq:asxp-ritt içindeki $F$ fonksiyonunun ve $S$ integralinin $x \to 0+$ iken açılımı aynıdır.

| $x$ | $F(x)$ | $S(x)$ |
| --- | --- | --- |
| $10^{-1}$ | $0.602348659$ | $0.915633339$ |
| $10^{-2}$ | $0.892940972$ | $0.990194229$ |
| $10^{-3}$ | $0.992270715$ | $0.999001994$ |
| $10^{-4}$ | $0.999879047$ | $0.999900020$ |
| $10^{-6}$ | $0.999999000$ | $0.999999000$ |

$x = 10^{-6}$ noktasında iki fonksiyonun farkı yalnızca $1.9 \cdot 10^{-22}$'dir. $x = 0.1$ noktasında ise ortak yanları azdır. $e^{-b_n x^{-1/3}}$ üstel fonksiyonu bütün mertebelerin ötesindedir, ama bu $x$'ler için küçük değildir.
:::

::: pitfall pit:asxp-constants (Bir açılım tek bir nokta hakkında bir şey söylemez)
$O(z^N)$ içindeki sabitler bilginin bir parçasıdır. Yalnızca katsayıları biliyorsanız, fonksiyonun $x = 0.1$ noktasındaki değeri hakkında hiçbir şey bilmezsiniz. Yararlı her açılım, @eq:asxp-euler-remainder içindeki gibi, hatası için bir sınır ya da sonucu test etmek için ikinci bir yol gerektirir.
:::

Demek ki katsayılar fonksiyonu belirlemez. Hataların büyüklüğü üzerine, fonksiyonu belirleyen bir koşul var mıdır? $S$ için, yarı doğru üzerinde $N$ terimden sonraki hata en çok $N! \, |x|^N$'dir. $C A^N N! \, |z|^N$ biçiminde bir sınır, yarı düzlemden büyük bir sektörde geçerliyse fonksiyon tektir. Bu, Watson'ın bir teoremidir. @exr:asxp-watson-unique bunu ispatlar.

Gerçek fonksiyonlar için teoremin klasik bir biçimi vardır: her sayı dizisi, $\mathbb{R}$ üzerinde pürüzsüz bir fonksiyonun 0'daki türevlerinin dizisidir. Bu, Borel teoremidir ve @exr:asxp-borel onu @thm:asxp-borel-ritt teoreminden çıkarır.

::: check chk:asxp-borel-ritt
1. Bütün $a_n = 0$ olsun. @eq:asxp-ritt içindeki $F$ nedir? $|\arg z| < \pi$ için düzgün olarak aynı açılımı olan bir $G \ne 0$ fonksiyonu söyleyin.
2. Bütün $n$'ler için $a_n = 1$ olsun, dolayısıyla $|z| < 1$ için $\sum a_n z^n = \frac{1}{1 - z}$'dir. $F$'yi hesaplayın. $\frac{1}{1 - z}$'den hangi çarpanla ayrılır?
3. İspat $z^{-1/3}$ yerine $z^{-1/2}$ ile neden işlemez?
:::
